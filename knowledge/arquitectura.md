# Arquitectura: patrones probados

## Hexagonal por módulo (wedding /hogar, Nightingale)
- `domain/` TypeScript puro; `application/` puertos + casos de uso puros `(data, …) → data`; `infrastructure/` adaptadores; `ui/` composición.
- Dependencias hacia adentro. El dominio no importa frameworks.
- Toda regla de negocio vive en un caso de uso; la interfaz (REST/UI) lo invoca, nunca la duplica.
- Compromiso a evitar: registros globales mutables en el dominio (`actors.ts` en /hogar); pasar los datos como parámetro.
- Tiempo e ids detrás de puertos (`Clock`, `Id`) para pruebas deterministas.

## Datos
- Ley de Postel en la carga: liberal al leer, estricto al escribir; normalizar y descartar campos muertos.
- Migrar formatos viejos al cargar, nunca escribirlos de nuevo; pruebas de migración.
- Sincronización sin servidor (/hogar): merge por id, gana `updatedAt` más reciente, lápidas en `deleted`.
- Respaldo = mismo formato que lo guardado.

## Rutas
- Estilo REST en la URL (`/deudas/:id/editar`, filtros como query).
- Nunca romper una dirección: agregar redirección y prueba.

## Base de datos y fronteras (Nightingale, 2026-12-12)
- **RLS de verdad:** la app se conecta con un rol que **no es dueño** de las tablas (el dueño ignora RLS); migraciones con el dueño. Dar `grant usage` + `select, insert, update` explícitos al rol de la app: sin ellos no ve ningún esquema. Fijar el tenant con `set_config('app.x', $1, true)` (local a la transacción) para que no se quede pegado en la conexión del pool.
- **Probar SQL sin Docker:** `embedded-postgres` (binarios oficiales de Postgres por npm) levanta un Postgres real para pruebas de integración; `libpg-query` valida solo la sintaxis con el parser de Postgres. Arnés: Testcontainers si hay Docker, embebido si no.
- **Fronteras hexagonales con lint:** una regla local de ESLint (~60 líneas) que resuelve la ruta importada y compara módulo y capa es más precisa y estable que plugins genéricos; probarla con `RuleTester`.
- **pnpm 10+** bloquea scripts de instalación: aprobar uno por uno (`pnpm approve-builds <pkg> '!<pkg>'`) y queda en `allowBuilds` de `pnpm-workspace.yaml`.

## Multi-tenant: lecciones de la revisión de seguridad (Nightingale, 2026-12-12)
- **Lecturas entre tenants** (mis hogares, mis invitaciones): función `SECURITY DEFINER` del dueño, con `search_path` fijo, `revoke ... from public` y `grant execute` solo al rol de la app. Nunca desactivar RLS.
- **Políticas con `with check` explícito** y una prueba que intente mover una fila a otro tenant.
- **No revelar qué existe:** no ser miembro = 404, igual que "no existe". Buscar algo entre tenants (p. ej. un usuario por código) solo después de revisar el permiso.
- **Carreras:** lo que "toma" un recurso compartido (vincular una persona, aceptar una invitación) es un `update ... where <sigue libre>` y se mira cuántas filas cambió; a quien se saca o se borra se le bloquea la fila (`for update`) antes de revisar si está libre. Las invariantes de "uno solo" (un owner por hogar) también van como índice único parcial, no solo en código.
- **Datos personales en nombres de respaldo:** nunca derivar un nombre visible del correo; usar un neutro ("Miembro <código>").
- **TypeORM:** `query()` con `UPDATE … RETURNING` devuelve `[filas, cuenta]`, no las filas: envolver en CTE + `select count(*)`. Un error de un índice único (`23505`) debe responder 409, no 500. No registrar `parameters` de los errores de consulta.
- **`execute` siempre `async`:** si valida antes de abrir la transacción y no es `async`, el error se lanza síncrono y escapa a quien espera una promesa rechazada.

## Web + E2E (Nightingale, 2026-12-12)
- E2E contra una **pila desechable real** (Postgres embebido/Docker + api de verdad en `env: dev`), no contra mocks. Los códigos por correo se leen del registro de envíos en la base: así no hacen falta rutas "solo para pruebas".
- Reglas de tiempo (60 s entre códigos) en E2E: correr los registros al pasado por SQL, no `sleep`.
- Angular: dos rutas `''` con hijos (layout de auth y shell) — va primero la que tiene hijo `''`; si no, el otro layout coincide vacío.
- Playwright carga su config como CommonJS: nada de `import.meta` en archivos que importe el config.
- Una regla de base (`check`) que parece obvia puede bloquear un caso de uso real: `valid_until > valid_from` impedía pausar algo el día en que empieza. Al diseñar rangos `[desde, hasta)`, decidir desde el inicio si el rango vacío significa algo (aquí: "pausada antes de empezar") y probar "crear y de inmediato deshacer/pausar" de punta a punta.
- Esperar un estado "cerrado" (aviso con Deshacer, panel) pasa al instante si todavía no abrió: esperar primero a que abra y luego a que cierre. Si una E2E falla a veces, abrir la traza (`trace: 'retain-on-failure'`) y leer las llamadas de red con sus tiempos antes de tocar el código: separa "la app no mandó" de "la prueba no esperó".
- Web y api en el mismo origen (`/api` + proxy en dev): sin CORS.
- CSS: las utilidades de Tailwind van en `@layer`; los estilos de componentes sin capa les ganan (`lg:hidden` no oculta un `.icon-btn`). Para mostrar u ocultar por tamaño, usar una clase propia con media query.
- CSS: una clase del sistema de diseño con nombre de utilidad de Tailwind (`row-2`, `grow`, `hidden`…) recibe **también** la utilidad, y aplica todo lo que no choque (`row-2` sumó `grid-row: 2` y movió un campo). Síntoma: el orden visual no es el del DOM. Excluirla con `@source not inline('row-2')`. Para diagnosticar, revisar con `getComputedStyle` en el navegador, no releyendo el CSS propio.

## Repetición y fechas (Nightingale, 2026-12-12)
- **Repetición = regla, no lista de fechas:** se expande al consultar con una sola función pura (rango → ocurrencias); solo se guarda lo que alguien tocó, identificado por la fecha que produjo la regla.
- **Esa identidad es el día civil en la zona del tenant, no un instante:** con un instante, cambiar la zona o el horario de verano mueve la identidad y una ocurrencia hecha vuelve a salir pendiente (pago doble).
- **Días que no existen** (31 en febrero, 5.º martes) caen en el último que sí existe; RFC 5545 se salta el mes, y una renta nunca debe desaparecer sin aviso.
- **RRULE:** subconjunto propio validado (solo lo que produce el formulario, lo demás se rechaza) en vez de una librería; la conversión día + hora ↔ instante con `Intl` basta (hora inexistente → primera válida del día; hora repetida → la primera).
- **Varios responsables:** una parte por persona; definir en un solo lugar el estatus derivado (incluido rechazado) y qué pasa con la parte de quien se quita, antes de guardar datos: corregirlo después reescribe historial.
- Antes de modelar fechas, un agente adversario (*Gran maestro · Temor*) que liste casos borde como Dado/Cuando/Entonces encontró 9 huecos de producto que el doc no resolvía.

## Contrato API desde Zod sin dependencias (Nightingale, 2026-12-12)
- Un **registro de rutas** en el paquete de contratos (`defineRoute({method, path, params, query, body, responses})`) es la única fuente: el servidor registra cada ruta desde su definición, OpenAPI 3.1 sale de `z.toJSONSchema` y el cliente toma sus tipos del mismo registro. Sin generadores ni librerías extra.
- Dos ganchos convierten las pruebas existentes en pruebas de contrato: la api **no arranca** con una ruta que no está en el registro (`onRoute`), y fuera de prod **valida cada respuesta 2xx** contra su esquema (`onSend`), así que las pruebas HTTP y los E2E también prueban el contrato. Las rutas de prueba se marcan como exentas.
- Los archivos generados (`openapi.json`, la tabla de rutas) se versionan, y una prueba los compara con lo que se regenera.
- El frontend no comparte código con el backend: genera sus tipos y una tabla método + ruta desde el `openapi.json` versionado (`openapi-typescript`), y su check falla si no están al día.
- En un repositorio, `UPDATE … WHERE version = $n` con TypeORM `query()` no devuelve las filas afectadas: hay que envolverlo en un CTE (`with u as (update … returning 1) select count(*) from u`).
- Con PostgreSQL, las columnas `date` se leen como `::text`: node-pg las convierte a medianoche local y puede mover el día.

## Estructura de repo: preferencia del autor (Nightingale, 2026-12-12)
- **Solo dos proyectos, `backend/` y `frontend/`, cada uno con su `package.json`, lockfile y `node_modules`.** Nada de paquetes compartidos (`packages/core`, `contracts`, `ui`, `config`) ni dependencias en la raíz. El autor lo pidió explícitamente al ver el monorepo con workspaces: no proponer esa estructura en proyectos nuevos.
- El contrato cruza por un archivo (`openapi.json`), no por un paquete. Lo que antes vigilaban los `exports` de un paquete (entrar a un módulo solo por su API pública) lo vigila una regla de lint.


## Vista que junta módulos y pruebas de rendimiento (Nightingale, 2026-12-12)
- **Una vista que junta datos de varios módulos (calendario, buscador, panel de inicio) vive en su propio módulo, dueño de un puerto de lectura** que cada fuente implementa; la composición conecta las fuentes. Una regla de lint con lista de lo que ese módulo puede importar asegura que nunca dependa de una fuente.
- **Una regla de lint de fronteras puede tener huecos silenciosos:** la de Nightingale no reconocía `import … from '../../activities'` (la carpeta del módulo) y dejaba pasar todo. Al agregar un caso inválido a sus pruebas, verificar que de verdad falla antes de confiar en él.
- **Aplazar una optimización con una prueba de rendimiento que la vigile, en vez de solo anotarla.** La prueba (volumen realista + umbral) encontró 2.5 s contra 300 ms. Al medir por fases, la causa no era la consulta ni el cálculo, sino un `rows.map(r => parts.filter(p => p.id === r.id))` en el mapeo del repositorio, cuadrático. Con un `Map` bajó a 167 ms. Medir por fases antes de rediseñar.
- Con volumen realista, la prueba también muestra límites de producto: 30 diarias en 6 semanas pasan del tope de 1,000 entradas.
- **Misma acción en dos pantallas (tablero y calendario): compartir solo las llamadas a la api** en un servicio. Cada pantalla conserva su vista inmediata y su Deshacer, porque sus listas son distintas. Compartir también el estado de la pantalla acopla dos vistas que cambian por razones distintas.
- **E2E: después de navegar, esperar una marca de la pantalla nueva antes de escribir.** Si la pantalla anterior tiene un campo con la misma etiqueta ("Correo" en login y en recuperar), `getByLabel` escribe en el viejo y la nueva carga vacía. Falla de forma intermitente según la carga de la máquina.

## Historial que junta varias fuentes
- Si algo se sobrescribe (la fecha de una ocurrencia al moverla), el historial no puede reconstruirlo después: hay que guardar cada cambio en una tabla que solo agrega (permiso `insert`/`select`, sin `update`/`delete`) desde el día en que se decide mostrarlo. Probarlo en integración intentando `update` y `delete` dentro de una transacción del hogar (esperar 42501).
- El historial es la unión de eventos de varias tablas; la paginación por cursor necesita un desempate que distinga el origen (`p:<persona>` / `m:<movida>`) además de la fecha y el id, o dos eventos del mismo instante se saltan o se repiten.
- La búsqueda sin acentos: la misma función de plegado en Postgres (`translate` + `lower`) y en memoria (NFD), para que el repositorio de prueba y el real respondan igual.

## Sin conexión: idempotencia y outbox
- "No se duplica" es una prueba débil si la acción ya es idempotente por sí sola (repetir un estatus). Buscar la acción que **crea** algo (p. ej. "hecha" que agenda la siguiente) y probar ahí la respuesta perdida: Playwright `route.fetch()` + `route.abort()` y afirmar la cabecera de repetición y el conteo en la base.
- La clave se **aparta al llegar** (`insert … on conflict do nothing`), por usuario y con huella del cuerpo; guardar solo al responder deja pasar dos pestañas a la vez. En curso → 409 con `Retry-After`; vencida (servidor caído) → se toma comparando `created_at`.
- En la cola del cliente, registrar quién espera la respuesta **antes** de dejar la entrada lista: si no, otra vuelta la manda primero y el que espera recibe "en cola" aunque ya salió. Toda entrada nace retenida y la acción la libera.
- Un bucle "vuelve a pasar si te avisaron" debe soltar su bandera de "corriendo" en el mismo paso síncrono que su última revisión (`finally` dentro de la función async), no en un `.finally()` encadenado: ese microtask de hueco pierde avisos.
- Tras un fallo sin red, la vuelta no debe reintentar en el acto (aunque haya llegado otro aviso): espera al timer o al evento `online`.
- Un archivo generado que reescribe una herramienta (`pnpm-lock.yaml`) va en `.prettierignore`, o cada `pnpm add` rompe el check.
- **Service worker de Angular (ngsw) y la api:** sin `dataGroups`, ngsw igual intercepta las llamadas y sin red contesta **504** en vez de fallar: el cliente cree que hubo respuesta. Mandar la cabecera `ngsw-bypass` en las llamadas a la api (y tratar 502–504 como "sin red").
- ngsw **no sirve sin red** si la huella de `index.html` no coincide con `ngsw.json`; `ng serve` (aun en producción) transforma el html. El E2E de abrir sin red va contra el build real servido por un servidor estático mínimo con proxy de `/api`.
- Copia de lecturas para abrir sin red: guardar el dueño (id de usuario) fuera de IndexedDB (`localStorage`) para saber qué base abrir antes de pedir `/me`; limpiarlo al entrar con otra cuenta para no guardar lecturas en la base ajena. Aplicar la cola pendiente **encima** de la copia al leerla: la pantalla se ve como quedará sin tocar la copia.
- En Playwright, `context.setOffline(true)` justo después de `goto` puede cortar la carga del chunk diferido de la ruta: esperar algo de la pantalla antes de cortar la red.

## Fusión por campo (cambios simultáneos u offline)
- Mandar por campo `{ from, to }` en vez de `version`: el servidor detecta el choque comparando `from` con el valor actual, aplica `to` (gana el último) y guarda **a quién le reemplazó el valor**; esa persona ve "Cambiado por". Una fila por campo que se reescribe basta (no un registro por cambio).
- Listas como "responsables" no se pisan: se fusionan como conjunto con las altas y bajas de cada cambio.
- Lo estructural (regla de repetición, pausa, borrar) sigue con `version` y 409: no hay un "valor de campo" que fusionar.
- El evento `online` del navegador llega antes de que la red esté lista: tras él, programar otra vuelta corta (segundos) además del intento inmediato, o el primer fallo dispara la espera larga.

## Llamar a otro módulo en la misma transacción
- Cuando un cambio de un módulo crea algo de otro (tareas de proyecto = actividades), hacerlo en **una** transacción: la puerta del hogar ofrece `within(tx)` para que el caso de uso del otro módulo reutilice la transacción abierta (revisando otra vez que sea el mismo hogar y la membresía).
- El que llama define un puerto con lo mínimo (crear, leer estatus, borrar) y un adaptador sobre los casos de uso **públicos** del otro; su dominio no lo importa y sus pruebas unitarias usan un fake. La prueba de integración verifica que un error del otro módulo no deja nada a medias.


## Web: título propio de una página y paneles en la URL
- Si los paneles viven en query params (`?nuevo`, `?editar`), un título de página puesto desde la pantalla (p. ej. el nombre del proyecto) debe **borrarse solo cuando cambia la ruta**, no en cada navegación: abrir un panel también dispara `NavigationEnd`.
- Una ruta con id (`proyectos/:id`) va **después** de las pestañas fijas del módulo (`proyectos/historial`), o el id se come a la pestaña.
- Revisar con captura de pantalla antes de cerrar: un `<a>` que sustituye a un `<button>` hereda el azul subrayado de los enlaces; las pruebas no lo ven.

## Historial que junta dos módulos
- Cuando un historial mezcla una bitácora propia con el historial de otro módulo, paginar con **un cursor por fuente** (codificados juntos): pedir `limit+1` a cada una desde su cursor, mezclar por fecha, tomar `limit` y avanzar solo el cursor de la fuente cuyos eventos entraron. No repite ni salta, y ninguna fuente conoce a la otra.
- La bitácora guarda **copia de los nombres** (proyecto, paso, unidad) como estaban: renombrar después no reescribe la historia. Tabla solo-insert (sin update ni delete para el rol de la api).

## Sembrar datos de otro módulo al crear algo (oyentes)
- Si al crear un hogar o una persona otro módulo debe sembrar lo suyo (bolsas, catálogos), el módulo dueño define un **puerto de oyentes** (`HouseholdListener.householdCreated/personAdded`) y lo llama dentro de su transacción; el otro módulo lo implementa y la composición lo conecta. El dueño no conoce a nadie; si un oyente falla, no queda nada a medias.
- La siembra debe ser **idempotente** y correr también al entrar al módulo (`ensure`): así los registros creados antes de que existiera el módulo se completan solos, sin migración de datos.
- Códigos de error: son un espacio **global** en la web (un solo catálogo i18n). Antes de crear un código, buscarlo: si otro módulo ya lo usa, reutilizar su texto, no cambiarlo (rompe las pruebas del otro módulo).

## Jobs que recorren todos los hogares (con RLS)
- El job no es un miembro: abre la transacción de cada hogar directo (`inHousehold`) y obtiene la lista de hogares por una función `SECURITY DEFINER` que solo devuelve ids (nunca desactivar RLS).
- Idempotente por diseño: una tabla solo-insert con llave por evento (p. ej. aviso por cargo) decide qué falta; así puede correr cada hora dentro de la api y también desde un cron sin repetir envíos.
- Decidir y registrar dentro de la transacción; enviar después, por la puerta de salida (`OutboundGate`), que bloquea en `dev`.
- Para avisos, considerar **cada** evento que entra en ventana, no solo "el próximo": si el anterior sigue pendiente, el nuevo también debe avisarse.

## Base de datos en pruebas de integración: una por corrida, una base por archivo (Nightingale, 2026-12-13)
- Arrancar un Postgres (embebido o contenedor) **por archivo** de prueba, en paralelo, se cuelga o falla a veces (puertos, `initdb` compitiendo por CPU) y los reintentos se comen el tiempo del hook: pruebas inestables que bloquean cada commit.
- Mejor: un `globalSetup` arranca **un** servidor por corrida y pasa su puerto por variable de entorno; cada archivo crea su propia base (`create database t_<azar>`) y la borra al terminar (`drop database … with (force)`). Roles de servidor (p. ej. el de la api) se crean una vez en el setup.
- El helper sigue funcionando fuera del runner (p. ej. la pila de E2E): sin la variable, arranca su propio servidor.
- En Nightingale la suite bajó de ~2 min a ~3 s y dejó de fallar.

## Rendimiento: medir con datos grandes, perfilar y optimizar con prueba de equivalencia (Nightingale, 2026-12-13)
- La prueba de carga vive en el repo (`pnpm perf`): base desechable, **dos instancias** de la api, semilla grande cargada por la misma api (más SQL directo solo para "historial del pasado") y p95 por endpoint con concurrencia. Comprueba de paso que no hay estado en memoria (sesión e idempotencia cruzando instancias).
- Antes de optimizar, `node --cpu-prof` y sumar tiempo propio por función: en Nightingale lo caro no era SQL sino JavaScript (filtrar todo el historial por cada actividad, `formatToParts` por instante).
- Cuando la lectura "trae todo y filtra en memoria", leer **por ventana** solo lo que puede afectar el resultado, y dejar el historial completo a los modos que de verdad lo usan. Toda optimización así lleva una prueba que compare la lectura nueva con la vieja (mismo repositorio, envuelto para leer todo) sobre casos borde: movidas, cerradas tarde, abiertas, sin fecha.
- Un `WeakMap` con el arreglo como llave agrupa una vez sin cambiar firmas, si nadie muta el arreglo.

## Seguridad: auditar el catálogo de Postgres como prueba (Nightingale, 2026-12-13)
- Las reglas de RLS se prueban sobre `pg_class`/`pg_policy`/`role_table_grants` después de migrar, no solo con "intentar leer otro hogar": toda tabla con hogar tiene RLS y política por la variable de sesión (también `with check`), las globales están en una lista explícita, el rol de la api no tiene `delete`/`truncate`, no es dueño ni `bypassrls`, y las funciones `security definer` fijan `search_path` y no las ejecuta `public`. Así una migración nueva que lo olvide falla en el check.
- `pnpm audit` separa `--prod` (lo que se despliega) de herramientas. Para vulnerabilidades de herramientas sin parche en la versión mayor actual: `overrides` en `pnpm-workspace.yaml` (pnpm ≥ 10 ya no lee `pnpm.overrides` de `package.json`), verificar build, pruebas y CLI, y anotar cuándo quitarlos.

## Producción: cabeceras, errores y CI verificables sin el servidor (Nightingale, 2026-12-13)
- **CSP en dos capas**: Angular `autoCsp` pone una meta con hashes + `strict-dynamic` (scripts); el servidor web pone la completa (`default-src 'self'`, `frame-ancestors 'none'`, `connect-src` con Sentry) con `script-src 'self' 'unsafe-inline'` para no chocar con el hash del cargador, que cambia en cada build. El navegador aplica ambas (intersección). Las cabeceras viven en **una fuente** (`deploy/headers.mjs`) que aplica el servidor de E2E del build de producción; un E2E recorre pantallas escuchando `securitypolicyviolation` y un script exige que el Caddyfile tenga las mismas. Probar que el E2E falla rompiendo la CSP a propósito.
- **Sentry sin datos personales**: cliente propio (`NodeClient`/`BrowserClient` + `Scope`), no `Sentry.init`; sin integraciones por omisión (breadcrumbs llevan texto de clics, URLs y consola). En SDK 11, `sendDefaultPii` ya no existe: `dataCollection` por categorías, incluido `stackFrameVariables: false`. Copiar el error a uno nuevo (ORMs adjuntan consulta y parámetros). Rutas como plantilla, nunca la URL. Se prueba con un transporte falso que guarda el sobre serializado y se buscan correos/consultas en él. En la web, `@sentry/angular` falla fuera del build (paquete parcialmente compilado): `@sentry/browser` con `ErrorHandler` propio y carga diferida solo con DSN.
- **CI**: acciones de terceros con acceso a imágenes/secretos (Trivy) fijadas por SHA, no por tag. Renovate sin merge automático cuando el autor trabaja sin PRs.
- **Sin Docker en la máquina**: verificar las imágenes simulando sus etapas (copiar con los `.dockerignore`, instalar con lockfile congelado, build, y arrancar `dist/` solo con dependencias de producción); `docker compose config` valida el compose sin daemon.
- **`Promise.all` sobre una transacción**: una conexión; `pg` encola con aviso de obsoleto (se quita en pg@9). Encadenar en el `QueryRunner` de la transacción, con prueba que escucha `process.on('warning')`.
