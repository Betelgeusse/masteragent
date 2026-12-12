# CLAUDE.md — masteragent

Cerebro central de todos los proyectos del autor. Objetivo: no empezar de cero en ningún proyecto; todo lo que se aprende se guarda aquí.

Todas las sesiones de trabajo se abren desde esta carpeta. Los proyectos viven en carpetas hermanas (`../<proyecto>`) y se registran en `projects/`.

## Estructura
- `projects/README.md` — registro de proyectos (ruta, estado, stack). Un archivo `projects/<nombre>.md` por proyecto: qué es, dónde está su fuente de verdad, decisiones y relación con otros proyectos.
- `knowledge/` — conocimiento reutilizable entre proyectos (flujo de trabajo, arquitectura, diseño, preferencias del autor). Cada archivo, un tema.

- `agentes/` — sistema de agentes Rol × Postura con modo panel. Reglas en `agentes/README.md`.

## Agentes (obligatorio)
- Antes de cada operación, aplicar `agentes/README.md`: **panel solo para diseño a gran escala**; tareas cotidianas en modo reducido (**máximo 2 agentes**); directo para lo trivial.
- **Siempre proponer los agentes (rol, postura y qué se espera de cada uno) y esperar el OK del autor antes de lanzarlos.**

## Reglas
- Idioma: conversación y documentos en español (el autor a veces escribe en inglés; responder en español).
- Antes de trabajar en un proyecto: leer `projects/<nombre>.md` y luego el `CLAUDE.md` del propio proyecto. La fuente de verdad del producto vive en el repo del proyecto, no aquí.
- Al terminar una tarea: si se aprendió algo útil para otros proyectos (una lección, una preferencia, un patrón, un error a evitar), agregarlo a `knowledge/`. Si es específico del proyecto, va a los docs del proyecto.
- No duplicar: aquí se enlaza a los docs del proyecto; solo se copia lo que es transversal.
- Proyecto nuevo: registrarlo en `projects/README.md` y revisar `knowledge/` antes de definir stack, arquitectura o diseño.
