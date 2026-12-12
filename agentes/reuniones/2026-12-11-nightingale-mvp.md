# MVP de Nightingale a partir de /hogar · 2026-12-11

**Proyecto:** nightingale (+ wedding `/hogar`) · **Asistentes:** Estratega · Escepticismo, Genio visionario · Ambición, COO (Operaciones) · Costo bajo · **Convoca:** CEO

## Agenda
1. Análisis lo antes posible de Nightingale y de wedding `/hogar` (de donde sale casi todo lo que se quiere integrar).
2. Primero: el MVP.

## Hechos sobre la mesa
- Nightingale: solo `docs/` (~1,000 líneas, 13 ADR), sin código. Fase 0 sin iniciar. Sin pendientes abiertos.
- MVP actual: registro público + multi-hogar + invitaciones + legal + 3 módulos (cada uno con tema propio) + PWA offline + CSV.
- `/hogar`: ~40,000 líneas TS, en uso, último cambio 2026-12-01. Ya separa `domain/application/infrastructure/ui`. El dominio asume actores fijos (`PEOPLE`, `CASA`): un solo hogar.
- Panel previo (2026-12-11): "importador de /hogar o sale peor desde el día 1"; "un solo módulo en el MVP".

## Intervenciones
- **Estratega · Escepticismo:** la estrategia dice "1. uso propio", pero el MVP trae registro público, legal y multi-hogar por usuario: es la fase 2 comercial disfrazada de MVP.
- **Estratega · Escepticismo:** Nightingale solo gana a /hogar en una cosa: que varios miembros compartan el hogar. Esa es la jugada; lo demás se sacrifica.
- **Genio · Ambición:** no reescribir desde cero: /hogar ya tiene capas; portar el dominio a `packages/core` y cambiar solo la infraestructura (localStorage → API).
- **Genio · Ambición:** el problema del producto es "nadie ve quién hace qué": eso es Actividades + Solicitudes, no Finanzas.
- **COO · Costo bajo:** la Fase 0 tiene 9 puntos (Turborepo, CI, Sentry, Docker, RLS, ADRs) antes de la primera función. Un solo desarrollador.
- **COO · Costo bajo:** /hogar sigue vivo; sin importador, se mantienen dos sistemas en paralelo.

### Ronda 2 — respuestas del CEO
- **CEO:** MVP para uso propio primero, escalable a otros hogares. No perder la integridad de la información: hogares separados desde el inicio.
- **CEO:** /hogar se hizo con vibecoding; no se porta código. Requiere diseño formal. "Funcional" ≠ código reutilizable.
- **CEO:** en el MVP entran Finanzas, Actividades y Solicitudes.
- **Estratega:** se aplaza lo comercial (registro público, legal), no el aislamiento: `household_id` + RLS es barato al inicio y carísimo después.
- **Genio:** /hogar es especificación viva: separar lo validado con uso de lo accidental del vibecoding.
- **COO:** Turborepo = orquestador con caché de tareas del monorepo. Con 2 apps y 4 paquetes, `pnpm -r` basta; agregarlo después es barato.

### Ronda 3 — /hogar contra docs de Nightingale (solo lo que falta en docs)
- **CEO:** Proyectos entra al MVP. Sin Turborepo: monorepo con web y api como procesos independientes.
- **Actividades:** compras críticas con aviso anticipado (semáforo); repetición "semanas que se alternan"; repetición por lista de fechas; vía de la solicitud (WhatsApp/web).
- **Finanzas:** posponer un cargo n meses; vigencia de inicio de un pago periódico; "Actualizado" (revisado el); cuenta: últimos 4, para qué, saldo del banco, día de corte, límite de crédito; deuda tipo préstamo con mensualidad fija; fecha meta para terminar una deuda; origen de la deuda (% por categoría); próxima compra y apartado por beneficiario; repartos extra con nombre; gasto del mes por categoría.
- **Proyectos:** enlace a commit en una tarea.

### Ronda 4 — decisiones del CEO sobre los faltantes
- **Entran:** compras críticas con aviso por **correo** (único canal saliente hoy); inicio de vigencia de pago periódico (diseñar con UX para no saturar el formulario); "Actualizado" con revisión cada 30 días desde la última actualización del elemento; gasto del mes por categoría (ubicación por definir).
- **Confirmado ("lo demás sí"):** fecha y apartado por beneficiario; enlace a commit en tarea.
- **No entran:** semanas alternadas; fechas sueltas (lo cubre la agenda progresiva); vía de solicitud (solo web); posponer cargo (solo Omitir); datos extra de cuenta; préstamo, fecha meta y origen de deuda.
- **Pregunta abierta del CEO:** qué son los repartos extra. Respuesta: cascadas de reparto con nombre (en blanco o copia de Q1) para simular otra distribución sin tocar el plan real.

### Ronda 5 — OpenSpec
- Faltantes para OpenSpec: requisitos de Proyectos (ninguno) y de Finanzas (solo RF-40–43), RF-21 sin agenda progresiva, cero escenarios, herramienta sin instalar.
- **Hecho:** OpenSpec 2.4.0 instalado e inicializado en nightingale (`openspec/`, skills de Claude, idioma es).
- **CEO:** definir Proyectos primero, muy similar a /hogar; demo de interfaz: métrica de progreso, tareas, dependencias, conexiones, líneas.

- **Corrección:** el `commit` de las tareas de /hogar es la *fecha compromiso*, no un commit de git. Se quitó `commit_ref`; doc 14 aclara que las fechas son las de la actividad (Ejecución = compromiso, Límite).

### Ronda 6 — Proyectos
- **CEO:** aplazar registro público y legal (aplicado en docs 01, 03, 10, 15; pendiente: alta de cuentas sin registro). Estados de tarea: Pendiente · En curso · Hecha · Cancelada. Todo lo que dice se registra en docs al momento (regla en knowledge/flujo-ia.md).
- **Hecho:** cambio OpenSpec `nightingale/openspec/changes/add-projects` (proposal, spec con 12 requisitos y escenarios, design, tasks; válido) + demo `demo/index.html`, publicada como página privada.
- **Propuesta por aprobar:** el proyecto elige qué mide su avance (Metas propias · Tareas · Líneas) y vista Mapa.
- **En revisión:** Diseñador UX · Confusión (demo) y Gerente de Producto · Escepticismo (spec).

- **UX · Confusión:** panel de tarea >7 campos (plegar "Espera a… (n)"); la medida elegida debe dominar el resumen; "línea" con doble sentido y sin definir; números = columna, no orden; se perdió el historial de registros de meta con ✕; "Espera" con tres nombres; vacíos sin botón; "Nueva tarea" duplica "+ Paso"; se perdió de /hogar: "Sigue:", "Completo", límite vencido en rojo, "hecha el…", nota, borrar proyecto.
- **Producto · Escepticismo:** metas: spec promedia (75 %), /hogar suma topada ÷ suma de totales (53 %); tres reglas distintas de terminado (/hogar, docs/14, spec); Tareas y Líneas = mismo objetivo al 100 % (regla 1); canceladas tratadas distinto; archivado: /hogar oculta sus tareas del tablero; perdidos: padre hecho cuenta sus hojas, "En curso" derivado de subtareas, dependencia de subtarea entre pasos crea línea; Mapa no está en docs/14 ni /hogar; requisitos largos a partir.

- **CEO (decisiones):** el avance es la métrica que define el usuario, con su unidad en la configuración (sin selector); sin vista Mapa (solo Proceso y Pasos y tareas); la primera fecha se llama **Fecha planeada** en toda la app (docs 02, 12, 14). Hay que dar contexto de la demo existente (`styles/`): agregado a `openspec/config.yaml`.
- **CEO (decisiones, ronda 7):** el "mapa" se reemplaza por un **panel de estatus** compacto por defecto que al ampliarse muestra gráficos; interfaz sin tono de chat (07-ux); **avance ponderado**: pesos por línea (suman 100 % del proyecto) y por tarea dentro de cada línea (suman 100 %), con barras enlazadas para asignarlos; **plantillas o clonar proyecto** entran al MVP. Registrado en docs 14, 07 y pendientes. Pide panel.

### Ronda 7 — Panel: avance ponderado, panel de estatus, plantillas
- **Diseñador UX · Neutral:** un solo % principal; compacto en una línea; ampliado = barra apilada (ancho = peso, relleno = avance) + fila por línea con "aporta x %"; pesos en hoja aparte con barras enlazadas, candado, `Parejo`, redistribución proporcional; paso compartido con etiqueta "también en…"; sin peso en subtareas.
- **Científico de datos · Escepticismo:** peso por línea se rompe: un paso en 4 líneas infla a 50 % o topa el proyecto en 62,5 %; las líneas se recalculan al cambiar dependencias y se cortan en 40. Propone peso por paso (`task.weight`), avance = Σw·a/Σw; avance de tarea por hojas o por meta colgada del paso (`goal.task_id`); canceladas fuera; mayor residuo para sumar 100.
- **Gerente de Producto · Costo bajo:** "Duplicar proyecto", no plantilla (un caso de uso; un archivado sirve de plantilla); pesos solo por línea, tareas parejas; métrica = cuándo termina, ponderado = informa; sin gráficos.
- **Aprendiz de cocina · Confusión:** un solo botón "Nuevo desde este proyecto": copia pasos, líneas, pesos y metas; estado, fechas, avance y responsable vacíos; texto que lo diga; `Repartir parejo` y "% de la línea" en cada barra.

## Síntesis
**Sintetizador:** cómo pesar y medir el avance, cómo verlo y cómo reutilizar un proyecto.

**Coinciden:** solo los pasos llevan peso, las subtareas no (UX, Datos, Producto). Un solo mecanismo para reutilizar, que copia la estructura y deja vacía la ejecución (Producto, Aprendiz, UX). Un solo % principal (UX, Datos).

**Chocan:**
- Datos vs decisión del CEO: el peso por línea infla o desinfla con los pasos compartidos y se rompe al cambiar las dependencias.
- Producto vs Datos: la métrica decide el fin y los pesos informan, contra la meta colgada de un paso como fuente de su avance.
- Producto vs UX: sin gráficos, contra la barra apilada.

**Idea que sale del choque:** el peso se guarda en el paso y la hoja de pesos se agrupa por línea. Ver una línea muestra la suma de sus pasos, y un paso compartido aparece con su "aporta x %" real. La meta en unidades se cuelga de un paso: ese es su avance parcial ("va a la mitad").

**Recomendación:** peso por paso, avance = Σw·a/Σw, "Nuevo desde este proyecto" y la barra apilada como único gráfico. Así queda un % sin trampas, que no se rompe al editar dependencias.

**Riesgos que quedan:** que el CEO quiera fijar el peso de una línea independiente de sus pasos; si el responsable se copia o no.

**Decide el autor:** ¿peso por paso (la línea muestra su suma) o por línea (con el problema de los pasos compartidos)?

### Ronda 8 — decisión del CEO (2026-12-12)
- **Sin pesos configurables** (demasiado complejo): cada línea = 100 % ÷ líneas; cada paso = % de la línea ÷ pasos de la línea; avance del paso según lo que el usuario configuró (subtareas o meta en unidades). Doc 14 actualizado; se descartan barras enlazadas.

- **CEO:** el botón se llama **Copiar proyecto** (menú ⋯ del proyecto + "Copiar de" en Nuevo proyecto). Doc 14 y contrato (`goal.task_id`) coherentes; spec reescrita (20 requisitos, válida); demo republicada con avance parejo, panel de estatus, Copiar proyecto, Fecha planeada y correcciones de las revisiones.

- **CEO (2026-12-12):** Crear cuenta con código por correo entra al MVP (como en la base visual) y se crea un usuario administrador por defecto. Revierte el aplazamiento del registro; legal (18+, términos, aviso) sigue aplazado.

## Acuerdos y pendientes
- **Acuerdo:** MVP = Actividades (con Solicitudes), Finanzas y Proyectos.
- **Acuerdo:** hogares aislados desde el día 1 (`household_id` + RLS).
- **Acuerdo:** se aplazan el registro público y lo legal (RF-01 en lo público, RF-11c, doc 15). Falta reflejarlo en docs.
- **Acuerdo:** sin Turborepo. Monorepo pnpm; web y api como procesos independientes con comandos propios.
- **Acuerdo:** /hogar es referencia de conceptos, no de código.
- **Hecho:** el CEO decidió qué faltantes entran (ronda 4).
- **Acuerdo:** los repartos extra (simulaciones) no entran.
- **Pendiente:** con UX, cómo agregar inicio de vigencia y la revisión de 30 días sin saturar formularios.
- **Pendiente:** resumen Validado / Accidental / Faltante de /hogar para los tres módulos del MVP.
- **Hecho:** docs de Nightingale actualizados (03 RF-40–43, 04, 06, 10, 13, 14): sin Turborepo, crítico + correo diario, inicio de vigencia, Actualizado/Por revisar (30 días), gasto por categoría, fecha y apartado por beneficiario, commit en tarea. Sin commit.
- **Hecho:** `contract.sql` con `concept.starts_on/critical/notice_days/reviewed_at`, `concept_bolsa.purchase_on/apartado_id`, tabla `finance.critical_notice` (con RLS) y `task.commit_ref`. No validado contra Postgres. Sin commit.
- **Acuerdo:** crítico = no puede fallar en su fecha; aplica a los tres tipos: una sola vez (compra próxima), cada cierto tiempo (pago periódico), largo plazo (fondo de reserva).
- **Hecho:** pestaña propia `Críticas` en Finanzas (solo lo crítico, por urgencia); correo con días que faltan y cuánto **debería tener** el apartado (sin pedir actualizarlo). Doc 13 y RF-40/41.
