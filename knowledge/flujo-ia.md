# Flujo de trabajo con IA

Origen: `nightingale/docs/09-flujo-ia.md`.

## Contexto por capas
- `CLAUDE.md` raíz breve, apunta a `docs/` (fuente de verdad). Si el código contradice `docs/`, gana `docs/` o se actualiza en el mismo cambio.
- `CLAUDE.md` por módulo (≤ 30 líneas) con reglas y decisiones locales.
- `docs/adr/` para el porqué de cada decisión; `docs/pendientes.md` para decisiones abiertas.
- `.claude/skills/` para procedimientos repetibles del proyecto.
- Riesgo visto en wedding: un `CLAUDE.md` raíz que crece sin control (67 KB). Mantenerlo corto y mover el detalle a docs por módulo.

## Ciclo por tarea
1. Entender (requerimiento, glosario, CLAUDE.md del módulo); si falta información, preguntar.
2. Planear si toca más de un archivo; aprobación del autor.
3. Prueba primero (dominio / caso de uso).
4. Implementar de adentro hacia afuera: dominio → aplicación → infraestructura → interfaz.
5. Verificar con el `check` del proyecto; UI a 320 px y escritorio.
6. `/code-review` y `/simplify` sobre el diff.
7. Documentar (docs, CLAUDE.md del módulo, ADR).
8. Commit convencional.

## Reglas
- **Cada decisión del autor se registra en la documentación del proyecto en el mismo momento**, no al final ni solo en el acta: el doc que corresponda (o `pendientes.md` si abre una pregunta). El acta de la reunión enlaza; no reemplaza a los docs.
- Cambios mínimos y enfocados.
- Ante dos opciones razonables: recomendar una, explicar en una línea y preguntar.
- Escrituras al exterior solo con confirmación.

## Git (preferencia del autor, 2026-12-12)
- El autor no hace PRs ni merges. Ramas solo si el agente hace el merge y las mantiene; si no, directo en `main`.
- Al cerrar trabajo en rama: commit, merge a `main` (fast-forward) y borrar la rama. Push solo si lo pide.

## Revisores de UX (lección Nightingale, 2026-12-12)
- Al lanzar un revisor de UX, **pegarle las reglas de tono y de interacción del proyecto** (no solo "contra docs/07"): en 2.8–2.9 el revisor propuso preguntas, párrafos y confirmaciones que el doc prohíbe, y se aplicaron. Antes de aplicar una sugerencia, contrastarla con las reglas del proyecto: los docs ganan.
- Ediciones con script después de Prettier: **verificar cuántas veces se reemplazó** (o `assert`). Un reemplazo que no encontró nada dejó una prueba pasando sin comprobar nada.


## Al mover carpetas (Nightingale, 2026-12-12)
- `git mv` de un directorio arrastra también los archivos ignorados (config local con secretos, sesiones guardadas de E2E). Antes de `git add -A`, actualizar las rutas del `.gitignore` y revisar `git status` buscando `config`, `.env` y sesiones.
- Una reestructura no termina en el código: también skills y sus scripts, CI, comentarios con rutas y el flujo de trabajo. Buscar las rutas viejas con grep en todo el repo y probar cada skill una vez.

## Validar antes de hacer commit en cadena
- No encadenar `pnpm check | grep …; git commit`: el `grep` se come el código de salida y el commit entra aunque falle. Correr el check, revisar el código de salida y solo entonces hacer commit.
- Si una prueba falla de forma intermitente (un archivo distinto en cada corrida), no darla por buena ni reintentar a ciegas: buscar la causa (p. ej. arranques simultáneos de bases de prueba) y arreglarla; después correr varias veces seguidas.
- En catálogos de textos compartidos (i18n de errores), nunca usar `update` en bloque: solo agregar claves nuevas y comparar contra `HEAD` para no pisar textos de otros módulos.

## Editar código ya formateado (Nightingale, 2026-12-13)
- Tras un formateador (Prettier), los reemplazos exactos de texto multilínea fallan en silencio o a medias. Usar un reemplazo tolerante a espacios (regex con `\s+` entre tokens) que **falle en voz alta** si no encuentra el texto, y aplicar todos los cambios de un archivo de una vez (si uno falla, no se escribe nada).
- Archivos nuevos grandes: escribirlos con la herramienta de escritura, no con heredocs en la terminal (los chequeos de seguridad pueden bloquear un comando largo que no pueden leer con certeza).
- Ante una prueba que espera un número distinto, primero recalcular a mano qué es lo correcto: a veces la que está mal es la expectativa (p. ej. el pago del mes actual ya baja el restante).

## Antes de nombrar una clase CSS, buscarla (Nightingale, 2026-12-13)
- Una clase nueva con nombre genérico (`.transfer`, `.split`) puede existir ya para otra pantalla y heredar su layout sin aviso (en Nightingale, `.transfer` era flex y desacomodó la tarjeta). Antes de crearla: `grep -n "\.nombre\b"` en los CSS; si existe, reusarla a propósito o prefijar (`.split-transfer`).
- Revisar en captura de celular y escritorio antes del commit: estos choques no los ven las pruebas.

## Accesibilidad e i18n como chequeos, no como auditoría (Nightingale, 2026-12-13)
- Un barrido de axe con la lista de **todas** las pantallas (claro/oscuro × escritorio/celular) cuesta ~25 s y atrapa regresiones que las pruebas por flujo no visitan. Una pantalla nueva se agrega a la lista.
- "Ningún texto fuera de i18n" se vuelve un script en el `check`: busca texto y `aria-label`/`placeholder`/`title`/`alt` literales en plantillas y claves usadas que no existen en el catálogo. Para que no dé falsos positivos: parsear etiquetas respetando comillas (un `>` dentro de un atributo) y quitar los bloques de control con paréntesis balanceados (condiciones de varias líneas). Probarlo con un archivo trampa antes de confiar en un "0 problemas".
- Los textos que arma TypeScript se escapan del script: buscar literales con acentos.

## Angular: `tsc` no revisa las plantillas (Nightingale, 2026-12-13)
- Al ampliar una unión discriminada (p. ej. un nuevo `kind` en el estado de edición), `tsc --noEmit` pasa pero `ng build` falla en una rama `@else` de la plantilla que asumía los tipos anteriores. Después de tocar tipos usados en plantillas, correr `ng build` (o el `pnpm check` completo) antes del E2E: el servidor de E2E solo muestra "timed out" si el build falla.
