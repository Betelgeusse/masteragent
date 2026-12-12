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
