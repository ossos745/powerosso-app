# CLAUDE.md — Powerosso App

Guía para que Claude Code entienda este proyecto desde cero. Léela completa antes de tocar código.

## Quién y para qué

- **Dueño:** Benjamín Osses (GitHub `BenjaminOsses`; el repo vive en la cuenta `ossos745`). Powerlifter de élite y coach, con estudios de personal trainer e Ingeniería Civil.
- **Idioma:** Benjamín escribe en español. **Responder siempre en español**, en frases simples. Los textos de la app, los comentarios del código y los mensajes de commit también van en español.
- **Negocio:** *Team Powerosso*. Asesoría de powerlifting a US$50/mes: planificación mensual en Excel con seguimiento semanal.
- **La app:** *Powerosso App*, una app web privada para sus alumnos. El alumno sigue su planificación día a día y registra lo que hizo (kg, reps, RPE, observaciones). El coach ve todo, compara plan contra realidad y responde observaciones.
- **Identidad visual:** logo de oso en escudo negro y dorado, con "POWER" en rojo. Paleta negro, dorado, rojo carmesí, café y crema. Los temas de color cambian el dorado por otro acento.

## Enlaces

| Qué | Dónde |
|---|---|
| Repo (público, rama `main`) | https://github.com/ossos745/powerosso-app |
| App publicada (GitHub Pages, sirve `main` desde la raíz) | https://ossos745.github.io/powerosso-app/ |
| Backend Supabase | https://cijsqkefjocieytliojb.supabase.co |
| Prototipo original (artifact de claude.ai) | https://claude.ai/artifact/4MaRbmVh4f9RWDxb79btCP |

## Arquitectura

Una sola página HTML sin servidor propio ni framework ni bundler. JavaScript plano, renderizado con template strings sobre `innerHTML`.

```
powerosso-app/
├── index.html                  ← GENERADO. No editar a mano.
├── src/
│   ├── app.src.html            ← fuente real de la app (HTML + CSS + JS, ~1500 líneas)
│   ├── parser.js               ← lector de la planilla Excel (parsePlan, LIFT)
│   └── build.py                ← arma index.html
├── herramientas/
│   └── actualizar-powerosso.bat← plantilla del actualizador (CMD + PowerShell)
├── analizador/index.html       ← COPIA del Analizador IPF (no se genera ni se edita aquí)
├── config.js                   ← URL y anon key de Supabase (públicas)
├── sw.js                       ← service worker (PWA, caché, avisos push)
├── manifest.json               ← PWA instalable
├── assets/                     ← logo.webp, logo.png, íconos 192/512/maskable
└── supabase/
    ├── schema.sql              ← tablas + funciones pw_*
    ├── push.sql                ← avisos push (sin claves)
    └── functions/pw-push/index.ts ← Edge Function que manda los avisos
```

### Build

Después de editar `src/app.src.html`, `src/parser.js`, `assets/logo.webp` o el `.bat`:

```
python3 src/build.py
```

`build.py` reemplaza en `app.src.html`:
- `LOGO_SRC` → el logo en base64 (data URI de `assets/logo.webp`);
- `/*PARSER*/` → el contenido de `parser.js` (sin la línea `module.exports`);
- `/*BAT*/` → el texto del `.bat`, escapado para ir dentro de un template literal (`` const BAT=`/*BAT*/` ``).

**Siempre commitear `index.html` regenerado junto con el cambio en `src/`.** GitHub Pages sirve `index.html` tal cual.

**Excepción: `analizador/index.html`.** Es el Analizador IPF, copiado tal cual desde el `index.html` del repo https://github.com/ossos745/analizador-ipf (su fuente vive allá; ahí está también `PUENTE-TEAM-POWEROSSO.md`, que documenta el puente). No pasa por `build.py` y no se edita aquí: para actualizarlo, copiar de nuevo el archivo del otro repo y subir `IPF_V` en `app.src.html` a la versión nueva. Se publica en https://ossos745.github.io/powerosso-app/analizador/.

La única dependencia externa es SheetJS: `https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js`.

### Modos de almacenamiento (`Store` en app.src.html)

La app decide al arrancar (`Store.init`) dónde guarda:

1. **`supa`** (versión principal): si `config.js` define `window.POWEROSSO_SUPABASE` con `url` y `anonKey`. Todo pasa por funciones RPC `pw_*` (`rpc(fn,args)` hace `POST /rest/v1/rpc/<fn>`).
2. **`db`**: dentro de un artifact de claude.ai (`window.claude.use('db')`). El dueño del artifact es el coach.
3. **`local`**: cualquier otro lugar; todo en `localStorage` (`powerosso.v3`) y quien la abre es coach.

En modo `supa`, `Store.pull()` corre al inicio, cada 20 s y al volver a la pestaña. Trae solo lo cambiado desde `since` (cada 15 tiradas trae todo). `Store.put()` actualiza `DATA` al tiro y encola la escritura por clave para no pisarse.

**Planillas en el teléfono:** cada planilla se baja y se lee una sola vez por teléfono y queda en IndexedDB `powerosso.planes` (`PlanCache`, clave = nombre, con `mtime`). Al abrir solo se espera la planilla propia la primera vez; las demás se leen con la app abierta (`readFiles`/`readOne`, aviso "Leyendo la planilla…"). Una planilla que falla no se reintenta hasta volver a abrir (`failed`). Antes (hasta 2026-12-22) se leían todas (~16 MB) en cada apertura y el Android del coach se quedaba en "Cargando…".

**Sin señal (gimnasio):** cada `Store.put()` queda primero en `localStorage` `powerosso.outbox` y se borra solo cuando el servidor confirma (`send`, `flush`). Se reintenta al volver la conexión (`online`), cada 20 s y al abrir; mientras tanto `pull` no la pisa (la clave sigue en `pending` y el outbox se superpone a lo que llega). Solo se descarta con 400/401/403/404/422. Cada pull con cambios guarda una copia (`powerosso.snap`: DATA, sin planillas) para abrir la app sin señal (`fromSnap`). La lista de días avisa "N registros sin subir". Antes de esto (hasta 2026-11-08) un `pw_put` fallido se perdía y el siguiente pull borraba lo anotado.

### Acceso por link (`?k=<token>`)

- No hay correo ni contraseña. Cada persona (coach y alumnos) tiene un link `https://ossos745.github.io/powerosso-app/?k=<token>`. El token está en `athletes.token`.
- La app comparte origen (`https://ossos745.github.io`) y por lo tanto `localStorage` con el Analizador IPF (que usa `ipf.pref`): **toda clave nueva lleva prefijo `powerosso.`**.
- El token se recuerda en `localStorage` (`powerosso.k`, `powerosso.kc`) para que la PWA instalada abra sin `?k=`. Si el teléfono ya tiene el link del coach, abrir el de un alumno no lo reemplaza.
- El coach puede ver la app "como alumno" con `#<aid>` en la URL (banner "Estás viendo la app como…").
- `?ver=obs` abre el panel del coach directo en Observaciones (lo usa el aviso push).

### Supabase

Tablas (todas con RLS y cerradas a `anon`; la app entra solo por funciones `security definer` que revisan el token):

| Tabla | Contenido |
|---|---|
| `athletes` | `id`, `token`, `coach` (bool), `data` jsonb (`name`, `file` = nombre de su Excel, `meso` = mesociclo activo) |
| `files` | planillas Excel crudas en base64 (`name`, `mtime`, `b64`). Cada cliente las parsea. |
| `logs` | registros de entrenamiento, id `<aid>~<MESO>~<semana>-<día>` |
| `notes` | observaciones de los alumnos y respuestas del coach |
| `pw_config` | claves de los avisos push (no visible desde la app) |
| `push_subs` | suscripciones push del coach |

Funciones: `pw_me`, `pw_load(token, since)`, `pw_file`, `pw_put(token, coll, id, data)`, `pw_del` (solo coach), `pw_norm`, `pw_upload` (la usa el .bat), `pw_export`, `pw_import`, `pw_push_sub`.

**Límite de 3 s:** el rol `anon` tiene `statement_timeout = 3s`. Nada que junte todas las planillas (`files.b64`, ~16 MB) en una sola llamada: `pw_export` devuelve `files` solo con `mtime` (la app pide cada planilla con `pw_file` al exportar y las restaura de a una con `pw_import`). El respaldo del .bat no trae las planillas porque los Excel ya están en la carpeta. Antes (hasta 2026-12-07) `pw_export` daba error 500 por esto. Trigger `notes_push` (con `pg_net`) llama a la Edge Function `pw-push` cuando un alumno deja una observación.

Reglas de permisos importantes:
- Un alumno solo puede escribir `logs` y `notes` cuyo `data.aid` sea el suyo **y** cuyo id empiece con `<su aid>~`.
- Un alumno **no puede** escribir en `athletes` ni borrar nada (`pw_del` es solo para el coach).
- `config.js` lleva la *anon key*, que es pública por diseño. La *service_role key* nunca va en la app ni en el repo.

## Modelo de datos (jsonb)

- **Log de un día** (`logs`, id `<aid>~<MESO>~<w>-<d>`): `{aid, meso, w, d, sets:{<índice ejercicio>:[{kg, reps, rpe, eva?, t, pr?}]}, exk:{<índice>: <exKey>#<n>}, aprox, adj?, adjNo?, bonus?, orph?, done, startedAt, date, trainedAt, finishedAt, updatedAt, rpe (del día), resetAt?}`.
- **Anclaje por nombre**: `sets`, `aprox`, `adj`, `adjNo` y `bonus` van por índice del ejercicio, pero `Store.put` anota en `exk` el nombre de cada índice (`stampLog`). Al dibujar, `alignAll`/`alignLog` reacomoda los registros si el coach agregó, quitó o movió ejercicios en la planilla (lo que ya no existe queda en `orph`). Los registros antiguos sin `exk` se corrigen una vez con las observaciones del día como guía (`fixLegacy`, lo dispara `stampLegacy` al abrir). Las observaciones se ubican por `exName` (`noteIdx`). El video IPF guarda su clave en `ipf.vk`.
- **Escala EVA** (dolor 0–10): config del coach en `athletes.data.eva = {on, zonas:[hombro|codo|muneca|lumbar|cadera|rodilla|tobillo|m:<grupo>], ex:{<exKey>: true|false}}` (`evaOn`, `evaAuto`, `EVA_ZONAS`). El EVA va en cada serie (`s.eva`) y es obligatorio en esos ejercicios (`evaMissing` bloquea seguir). Regla `EVA_REGLA` (criterio de Benjamín, 2026-11-10): 0–2 seguir, 3–4 bajar 10 %, 5 bajar 20 %, 6–10 terminar el ejercicio. Si el alumno acepta: `adj[i] = {kg, from, pct, eva, set, t, file, sheet, row, ex, meso, w, d}` o `{stop:true, eva, set, t}`; "Seguir igual" guarda `adjNo[i] = índice de la serie`.
- **Serie extra por EVA** (criterio de Benjamín, 2026-11-24): cuando el alumno termina un ejercicio por EVA ≥ 6, se suma 1 serie al **siguiente ejercicio del mismo día** que sea del mismo grupo muscular principal (`mainGrp` = el grupo de mayor peso en `musclesOf`), que no lleve EVA y que no esté completo (`bonusTarget`). Ej.: para la sentadilla → +1 serie de búlgara. Se guarda en `bonus[<índice del que recibe>] = [{ex (nombre del que paró), eva, set, t}]`; las series a hacer son `setsOf(x,L,i)` = plan + extras. Si no hay ejercicio así en el día, no se agrega nada (no pasa a la sesión siguiente).
- **Serie PR**: `pr = {t, file, sheet, row (fila del Excel), kg, reps, rm1, meso, w, d, ex}`.
- **Preferencias del alumno**: registro especial en `logs` con id **`<aid>~PREFS`** y `{aid, prefs:true, warm, aprox, gif (animaciones, por defecto sí), ipf (analizador de video, por defecto no), updatedAt}`. Va en `logs` porque el alumno no puede escribir en `athletes`. Al recorrer logs hay que ignorar los que tengan `prefs:true`.
- **Última conexión del alumno** (criterio de Benjamín, 2026-11-23): solo cuenta cuando el alumno **inicia una rutina**, no al abrir la app. Se calcula sin registro propio (`lastSeen`): el `startedAt` más reciente de sus logs (si falta, la hora de su primera serie); un día reiniciado sin series no cuenta. Se ve en Alumnos (`lastStart`/`seenHtml`) junto con "Último entrenamiento: día D, semana W" de ese mismo log (más el mesociclo si no es el activo, y terminado / sin terminar). Hubo por unos minutos un registro `<aid>~SEEN` al abrir la app; si aparece alguno en `logs`, ignorarlo (lleva `prefs:true`).
- **Pagos** (pedido de Benjamín, 2026-11-30): `athletes.data.pay = {day (día del mes; null = por confirmar), due ('AAAA-MM-DD', próximo pago), block (bool), paidAt}`. `payInfo(a)` calcula días que faltan y si está vencido (hoy > `due`). Al vencer, la app **solo avisa** al coach (tarjeta roja en Alumnos, pastilla "No ha pagado", número en la pestaña Alumnos); **no bloquea sola**. "Marcar pagado" / "Pagó por adelantado" (`payRegister`) pasa `due` al mes siguiente; día 31 en mes corto = último día. Con `block:true` el alumno ve una pantalla de "acceso en pausa" en vez de su rutina (`vBloqueado`) y `pw_file` le niega la planilla (desde `supabase-pagos.sql`).
- **Evaluación IPF de una serie**: `ipf = {v (versión del analizador), at, ver (VALIDO | NO_VALIDO | NO_CONCLUYENTE, nunca booleano), mot, mov, vista, reps, serieS, vSub, vSubB (banda en %), vBaj, dSub, dBaj, rom, romB, perd, perdMP, par:{vSub,vSubP,vBaj,vBajP,dSub,dBaj,rom → [media,máx,mín]}, rp:[[n, vSub, banda, pico, vBaj, picoBaj, rom, banda, tSub, tBaj]], med:[[nombre,valor,banda,unidad]], cri:[[código,criterio,tipo,estado]], ang:{b, f:[[momento,rodilla,cadera,torso,codo,tobillo]]}, fas:[[nombre,s]], tr:{u, p:[[t,x,y]] (≤80 puntos)}, prof:{v,b,u}, cal (calibrado: si es false, rom va en px), vid (si el video quedó en el aparato)}` (unos 2–3 kB). `ang`, `fas` y `tr` llegan desde la v25 del analizador. Solo el resumen va en el set; el video y el paquete completo van a IndexedDB (`powerosso.ipf`, almacén `ipf`, clave `<id del log>:<índice ejercicio>:<n° serie desde 1>`), nunca a Supabase.
- **Observación** (`notes`): `{aid, meso, w, d, dayLabel, ex, exName, tag, text, at, reviewed, reply, seen}`. Las observaciones del calentamiento usan `ex = -1 - i` (i = índice del ejercicio de movilidad) y `exName = "Calentamiento · …"`.
- **Día reiniciado**: el log se reemplaza por `{sets:{}, done:false, resetAt}`. Un log sin series y sin `done` cuenta como Pendiente. Las observaciones se mantienen.

## La planilla Excel (parser.js)

- Formato del coach (hoja tipo "HIPERTROFIA"): filas `SEMANA n – …`, `DÍA n – LUNES: FOCO`, y cabecera `EJERCICIO | PESO(kg) | SERIES | REPETICIONES | RPE | DESCANSO RECOMENDADO | %RM | RM ESTIMADO | SERIES X REPES REALIZADAS | RPE REAL | RANGO DE PESO`. Título del macrobloque arriba (B2) y detalles (B3).
- La columna del título es donde más se repite "EJERCICIO" (así no la confunde una tabla al lado).
- Acepta texto en las celdas: peso "BANDA"/"LIVIANO", reps "AMRAP" (se cuenta como 10), "8-10", "10 c/pierna", RPE "9-10", descanso "3-4 min", "90 s".
- RPE de la planilla mayor que 10: de 10,5 a 11 se muestra como 9; desde 11,5, como 10.
- Avisa de datos faltantes y de pesos que no cuadran con el nombre del ejercicio.
- **Mesociclos**: solo cuentan las hojas cuyo nombre contiene Hipertrofia, Fuerza Base, Volumen, Peaking o Tapering (sin importar mayúsculas, tildes ni espacios). Con número ("Volumen 2") es un mesociclo aparte. Orden fijo: Hipertrofia → Fuerza base → Volumen → Peaking → Tapering. El coach elige el mesociclo activo de cada alumno (`athletes.data.meso`).

## Funciones implementadas

### Alumno
- **Entrenar**: elige semana y día, o "Vista semana" tipo Excel.
- **Vista semana editable** (pedido de Benjamín, 2026-12-23; `vSemana`, `wsModal`, `wsSave`): el alumno puede registrar todo sin pasar por Entrenar. Columna *Real ✎* (y *EVA*) abre una ventana con una fila por serie (kg, reps, RPE, EVA si `evaOn`; agregar/quitar series; sin series anotadas se rellena con el plan). Guarda en el mismo log del día (`S.wedit`, conserva `t`, `pr`, `ipf` de cada serie; marca `editedAt`; recalcula Bilbo y PR; el EVA es obligatorio igual que en Entrenar, pero aquí no dispara la recomendación ni la serie extra). Lo último guardado (aquí o en Entrenar) es lo que leen dashboards y coach. Columna *Obs.* muestra cuántas hay + la primera, y abre una ventana con las observaciones (y respuestas) del ejercicio y el formulario para dejar una (`S.wobs`). "✓ Marcar hecho" deja el día `done`. "⛶ Pantalla completa" (`S.wfull`: capa fija + `requestFullscreen`) y "⟳ Ver en horizontal" (`S.wrot`: `screen.orientation.lock('landscape')` en Android; si no se puede, como en iPhone, gira la capa con CSS `rotate:90deg` solo en vertical). La semana por defecto (`currentWeek`) es la del último entrenamiento registrado por fecha en el mesociclo activo; sin registros, la primera.
- Sesión ejercicio por ejercicio: kg, reps y RPE por serie; temporizador de descanso según la planilla con aviso (sonido y notificación) al terminar; paso automático a la siguiente serie/ejercicio; RPE real por serie y por día con ✓ "RPE registrado".
- **Calentamiento recomendado** al abrir un día: 4 ejercicios de movilidad con animación SVG (`FIG`, `figSvg`). Pierna y lumbar si ≥60% de los ejercicios son de tren inferior; brazos y tronco si ≤40%; si no, mixto 2+2. 1 min de descanso. Se puede dejar observación por ejercicio.
- **Aproximaciones** antes de básicos con barra (`LIFT` ≠ Accesorio, sin mancuernas ni máquina; no se repiten si el ejercicio anterior es el mismo levantamiento): barra 20 kg 8–10 reps 1 min, 40% ×5 1:30, 60% ×4 2:00, 75% ×3 2:00, 90% ×2 3:00. Redondeo a 2,5 kg. El peso de trabajo es editable.
- Interruptores en "Antes de entrenar" al final de la lista de días: calentamiento, aproximaciones, animaciones de ejercicios y analizador de video (se guardan en `<aid>~PREFS`).
- **Animaciones de ejercicios**: figura SVG animada bajo el nombre del ejercicio (`FIGX`, elegida por nombre con `FIGMAP`/`exFig`; 23 movimientos que cubren los ejercicios de las planillas, entre ellos prensa unilateral `prensa1` y sentadilla hack `hack`). Ejercicio sin patrón conocido: sin animación.
- **Escala EVA**: si el coach la activó, chips 0–10 en la serie y en el temporizador; con EVA alto, tarjeta de recomendación ("Bajar a X kg" / "Terminar este ejercicio" / "Seguir igual"). El peso bajado se muestra en la sesión y el .bat lo escribe en la planilla. Si para un ejercicio por EVA ≥ 6, el siguiente del mismo grupo sin EVA recibe +1 serie (aviso dorado en la sesión, "Series 4 (3+1)").
- **Mantener presionado un día** → "Reiniciar día" con confirmación. Tocar un día hecho abre su resumen.
- **Serie Bilbo**: 1RM estimado = peso × reps × 0,03 + peso (`rm1`).
- **Serie PR**: ejercicio cuyo nombre empieza con "PR". Si el alumno anota kg ≥ plan y reps ≥ plan, la serie guarda `pr` (ver modelo de datos) y el .bat lo escribe en el Excel.
- Observaciones por ejercicio (etiquetas `OBS`: Intensidad perfecta, Podría hacer más, Muy pesado, Molestia / dolor, Duda técnica) y pestaña "Mis notas" con las respuestas del coach.
- **Dashboard semanal**, en este orden: foto de la semana, KPIs, torta por grupo muscular, "Kg totales movidos por semana", avance de topsets, RPE por semana, y el resto.
  - Métricas: tonelaje (kg × reps), carga (tonelaje × RPE/10), series efectivas (RPE ≥ 7, `EFF`), RPE medio, peso más alto por levantamiento.
  - **Torta muscular**: usa la tabla `PONDER` (reparto % de cada variante de básico en 8 grupos `PGRP`) vía `basicOf`/`musclesOf`; lo que no es básico va 100% a su grupo (`MUSC`, regex por nombre). En `MUSC` Espalda va antes que Pecho (por "jalón al pecho").
  - **Avance de topsets**: línea por semana del 1RM estimado de la mejor serie de Sentadilla, Banca y Peso muerto, más la variante punteada (`TSVAR` = pausa, búfalo, block, etc.). Filtro por levantamiento y tabla de la semana con Δ.
  - **RPE por semana** (`rpeCards`): promedio semanal y por básico, plan punteado contra real.
- **Foto del entrenamiento** (día en Resumen, semana en Dashboard): cámara o galería, contenido movible y escalable (dedos en celular, barras en PC). Título = nombre del alumno + fecha, subtítulo "TEAM POWEROSSO" en dorado, luego mesociclo/semana/día. Formatos en `PHOTO_FMTS`: diarios `clasico`, `grupos`, `mixto`, `minimal`; semanales `semana` (kg + torta de kg por día + torta de grupos) y `progreso` (kg por semana real/plan + topsets). Muestra "Máx. intensidad / Máx. volumen", RPE promedio y top set @RPE. No muestra el tiempo de entrenamiento. La foto queda solo en el teléfono (no se sube).
- **Evaluar en video (Analizador IPF)**: tarjeta en la sesión (solo si el alumno activó "Analizador de video"; viene apagado), solo en sentadilla, banca y peso muerto de competencia (`liftDe(x)` sobre `tsCat`: fuera variantes `TSVAR`, mancuernas y máquinas; sí cuentan las variantes con pausa y el peso muerto sumo). Un chip por serie hecha abre `analizador/` en otra pestaña con el contexto en el fragmento (`origen=powerosso`, `sesion` = id del log, `token` de un solo uso guardado en `localStorage` `powerosso.ipf`; nunca se pasa el `?k=`). La vuelta llega por `postMessage` (valida origen, `app`, `formato ≤ 2`, token y que la serie coincida; trae el `File` del video en `videoArchivo`) o por `#powerosso=<base64url>` (`ipfLeerHash`, corre antes del ruteo y limpia el fragmento, sin video). Guarda `ipf` en el set con `Store.put` y el video en IndexedDB (pide `navigator.storage.persist()`). Desde la v26 el video que llega es el **analizado** (WebM con las marcas, solo el rango; `video.anotado`, `rangoArchivo`), y `ipf.vidA` lo indica. "Ver video" reproduce solo el rango analizado, muestra el espacio usado y permite borrar el video (las métricas se quedan). El coach ve el veredicto y las métricas en Plan vs real. Si la versión guardada no es `IPF_V` (hoy `v26`), se muestra un aviso.
  - **Dashboard → "Resultados de análisis · App validador IPF"** (`ipfDashCard`, al final de `vDash`): gráfico carga–velocidad del mesociclo con la banda (`ipfLoadVel`, no concluyente = punto hueco), velocidad media por semana (`ipfWeekVel`) y, para cada serie evaluada de la semana, una tarjeta (`ipfDetail`) con veredicto, reps analizadas, pérdida, duración, tabla de parámetros (media/máx/mín de velocidad concéntrica y excéntrica, picos, tiempos, recorrido), barras por repetición, tabla por repetición, trayectoria de la barra, ángulos por frame clave, fases, medidas y criterios. "Ocultar detalle" en `S.ipfHide`.
  - **Falta**: limpieza automática de videos viejos.
- **Contador de pago**: arriba de la lista de días, "Próximo pago · N días" (si el coach puso su día de pago). Si venció y no está bloqueado, un aviso suave; si está bloqueado, no ve la rutina.
- **Tema**: acentos y tonalidades guardados en el teléfono. **Ayuda**. Banner para instalar como app (PWA).

### Coach (panel)
- **Alumnos**: "Última conexión" de cada alumno = última rutina iniciada (verde < 2 días, gris < 7, ámbar < 14, rojo después; con fecha y hora) y "Último entrenamiento: día D, semana W" (terminado / sin terminar); crear y eliminar, asignar planilla, elegir mesociclo activo, copiar link personal, ver la app como el alumno.
- **Pagos** (en cada alumno de Alumnos, lista desplegable `fold` bajo los botones Ver rutina / Vista alumno, con resumen "Pago · al día · quedan N días" / "vencido hace N días" / "bloqueado" / "por confirmar" (`payShort`); el link del alumno va en otra lista desplegable igual. `S.folds` recuerda cuáles están abiertas al redibujar; `payCard`): día de pago ("Por confirmar" o día 1–31), fecha del próximo pago editable, botón doble "✓ Al día" ("Marcar pagado" si venció) / "Vencido · bloquear", y "Pagó por adelantado". Aviso de alumnos que no han pagado arriba de la lista (`payAlertHtml`).
- **Observaciones**: responder (borrador en `S.replyDraft`), marcar revisadas, borrar.
- **Escala EVA** (pestaña en la ficha del alumno, `vEvaCoach`): activar, elegir zona(s) de la lesión, forzar o quitar EVA por ejercicio, historial de EVA. El EVA que anotan los alumnos se ve junto a cada ejercicio (`evaCell`): en Ver rutina y en el resumen del día (`dayTable`) van en su propia columna EVA, una pastilla de color por serie ("S2·3") más el ajuste (bajó a X kg, paró, siguió igual); en Plan vs real va en el chip de cada serie y el ajuste bajo el ejercicio. La serie extra por EVA se ve como "+1 EVA" en la columna Plan y "+1 serie por EVA en …" bajo el ejercicio; Series cuenta hechas/(plan + extra).
- **Ver rutina / resumen del día** (`dayTable`): columnas Ejercicio · Plan · Real · Series · EVA. *Real* muestra lo hecho agrupado en bloques seguidos de igual peso y reps (`realScheme`: "4×6" + kg; si cambia el peso, "1×8 · 145", "2×6 · 130" y kg abajo) más el rango de RPE. *Series* = hechas/plan (verde completo, ámbar incompleto). La columna *EVA* aparece si el alumno tiene la escala activada (o el día ya trae EVA): una pastilla por serie "S2·3" y el ajuste (`evaCol2`); sin EVA, la tabla queda en 4 columnas.
- **Plan vs real**: series, kg y RPE planificados contra reales; el coach puede poner el RPE y borrar el registro de un día.
- **Estadísticas**: general y por alumno (Bilbo, filtros, chips de mesociclo con registros `S.statMeso`, gráficos de RPE por semana).
- Exportar Excel, exportar/importar respaldo `.json`, descargar el actualizador `.bat`.
- **Avisos push de observaciones**: botón "Activar avisos de observaciones" (usa `VAPID_PUB` en la app, `pw_push_sub`, el trigger y la Edge Function).

## El actualizador `.bat` y el flujo con Excel

- Benjamín lo descarga desde el panel del coach; la app rellena `__URL__`, `__KEY__`, `__TOKEN__` (el del coach) y `__APP__` en la plantilla `herramientas/actualizar-powerosso.bat`. Es un archivo CMD que se relanza como PowerShell.
- Carpeta por defecto: `C:\Users\benja\OneDrive\Desktop\Alumnos`.
- Pasos al hacer doble clic:
  1. Llama a `pw_load` y junta las series con `pr` y los ajustes EVA (`adj` con `kg`).
  2. Salta lo que ya anotó antes: lleva la lista en `Respaldos Powerosso\anotado-en-excel.txt` (clave `tipo|archivo|hoja|t`). Si no hay nada nuevo, no abre ningún Excel.
  3. Abre cada Excel por COM (usa el que esté abierto o abre uno oculto), busca hacia arriba desde la fila del ejercicio la cabecera ("SERIES X REPES REALIZADAS" para el 1RM del PR, "PESO(kg)" para el peso bajado por EVA, con un comentario en la celda). Si en esa fila ya no está el ejercicio (cambió la planilla), usa la fila más cercana con el mismo nombre. Avisa si otras celdas dependen del peso cambiado.
  4. Sube todas las `.xlsx`/`.xlsm` de la carpeta con `pw_upload`; asigna cada una al alumno cuyo nombre aparece en el nombre del archivo, o crea uno nuevo.
  5. Guarda un respaldo JSON en `Respaldos Powerosso` dentro de la carpeta.
- Cada vez que cambia la plantilla, Benjamín tiene que **volver a descargar el .bat** desde el panel.
- La parte de PR **no se ha probado en Windows**. Al editar el `.bat`, mantener ASCII sin tildes en los textos de PowerShell y no usar backticks sin escapar (build.py los escapa).

## Convenciones

- **Los datos de alumnos no van al repo** (es público): nada de tokens, nombres con planillas, Excel (`*.xlsx` está en `.gitignore`), respaldos ni la seed.
- **Secretos fuera del repo**: claves VAPID privadas, la clave `hook` de pw_config y la service_role key. `VAPID_PUB` y la anon key sí pueden ir en el código.
- Editar `src/` y regenerar `index.html`; nunca editar `index.html` a mano.
- Todo el código vive en `src/app.src.html` (no hay módulos). Funciones de vista con prefijo `v` (`vDias`, `vSesion`, `vDash`, `vAlumnos`…). Estado global en `S`, datos en `DATA = {athletes, logs, notes}`. Acciones por `data-act`, `data-tab`, `data-ctab`, etc., con delegación de eventos.
- `softRender()` no redibuja si alguien está escribiendo en un input (marca `S.dirty`); al perder el foco se espera a soltar el puntero antes de redibujar, para no comerse el clic de un botón. Respetar esto al agregar campos.
- Formato de números chileno (`es-CL`, coma decimal) con `fmt()`. Escapar todo texto del usuario con `esc()`.
- El service worker es *network first* (`CACHE = 'powerosso-v3'`): no hace falta cambiar la versión en cada cambio de la app.
- Commits en español, descriptivos, directo a `main` (así se ha trabajado hasta ahora). Revisar los cambios visuales en el navegador (por ejemplo con Playwright y un `config.js` vacío, que deja la app en modo local) antes de subir.

## Archivos que viven fuera del repo

En la carpeta compartida del proyecto de claude.ai (`/mnt/project-files/`), no en GitHub:

| Archivo | Para qué |
|---|---|
| `powerosso-app/supabase-schema.sql` | copia de `supabase/schema.sql` para pegar en el SQL Editor |
| `powerosso-app/supabase-seed.sql` | carga inicial con los alumnos y **sus tokens** (privado) |
| `powerosso-app/supabase-avisos.sql` | `push.sql` + las claves de los avisos (privado) |
| `powerosso-app/supabase-avisos-claves.sql` | solo el `insert` de las claves en `pw_config` (privado) |
| `powerosso-app/pw-push-index.ts` | copia de la Edge Function `pw-push` (se despliega con *Verify JWT* apagado) |
| `powerosso-app/ejemplos/*.png` | capturas de referencia de cada función |
| `ponderaciones/ponderacion-muscular-basicos.xlsx` | tabla de ponderación muscular (30 variantes de básicos). La hoja **"Grupos app"** es la que se copió a `PONDER`. Si Benjamín cambia la tabla, regenerar `PONDER` desde esa hoja. |
| `uploads/hearth/…` | Excel originales subidos por Benjamín (datos de alumnos) |

Si Benjamín necesita alguno de estos en local, pídeselo; no los subas al repo.

## Pendiente de Benjamín

- Correr `/mnt/project-files/powerosso-app/supabase-respaldo.sql` (arregla el error 500 "No se pudo guardar el respaldo" del .bat).

- Correr `/mnt/project-files/powerosso-app/supabase-pagos.sql` (pone a Lucas Vergara con pago el día 1 y hace que `pw_file` niegue la planilla a un alumno bloqueado).

- Correr `supabase-avisos-claves.sql` en el SQL Editor de Supabase (las tablas, el trigger y la función `pw-push` ya están; faltan las claves para que lleguen los avisos).
- Volver a descargar el `.bat` desde el panel y probar en Windows la anotación de PR en los Excel.
- Confirmar que el resto de la puesta en marcha quedó hecha (schema, seed, GitHub Pages activado).

## Notas de trabajo

- Los cambios en Supabase (SQL, Edge Functions) los aplica Benjamín: entrégale el SQL listo para pegar en *Supabase → SQL Editor → Run*.
- Los alumnos usan la app en el celular: todo tiene que funcionar bien en pantallas angostas y con dedos (y también en PC).
- Antes de proponer algo grande, explica en una o dos frases qué vas a cambiar.
