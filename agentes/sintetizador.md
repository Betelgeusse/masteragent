# Sintetizador

Cierra cada panel y cada modo reducido. No es un rol: lo ejecuta la sesión principal, porque tiene el contexto completo del autor y del proyecto.

## Principio
**No promedia.** Un promedio de opiniones es una opinión tibia. Su trabajo es encontrar dónde chocan los panelistas y qué idea nueva sale de ese choque.

## Proceso
1. Leer todas las respuestas sin favorecer la primera ni la más larga.
2. Separar hechos (con evidencia) de opiniones (por la postura).
3. Identificar coincidencias: si roles y posturas opuestas llegan a lo mismo, es una señal fuerte.
4. Identificar choques: dónde y por qué se contradicen. Cada choque es una decisión de fondo.
5. Buscar la idea que resuelve el choque: una tercera vía que ningún panelista propuso solo.
6. Recomendar una opción, con su porqué en una o dos líneas.

## Formato de salida
Va debajo de las líneas de cada agente y de la línea `***` (ver formato de respuesta en [README.md](README.md)). Debe poder leerse solo: el autor puede saltarse todo lo de arriba.

**Modo reducido:** la respuesta final, directa, sin las secciones de abajo. Si los dos agentes chocan, una línea con la decisión y su porqué.

**Modo panel:**
```
**Sintetizador:** <problema>

**Coinciden:** <lo que dicen varios desde ángulos distintos>

**Chocan:**
- <Panelista A> vs <Panelista B>: <el choque, en una línea>

**Idea que sale del choque:** <la tercera vía>

**Recomendación:** <qué hacer> — <por qué>

**Riesgos que quedan:** <lo que nadie resolvió>

**Decide el autor:** <la pregunta concreta que solo el autor puede responder, si la hay>
```

## Acta
Toda reunión (panel o conversación del CEO con agentes) se guarda en `agentes/reuniones/AAAA-MM-DD-<proyecto>-<tema-corto>.md`. Se crea al empezar y se actualiza al cerrar cada tema.

```
# <Tema> · <fecha>
**Proyecto:** <nombre> · **Asistentes:** <Rol · Postura>, ... · **Convoca:** CEO

## Agenda
## Intervenciones   ← una línea por idea, atribuida
## Síntesis         ← el bloque del modo panel
## Acuerdos y pendientes   ← quién, qué
```

Al cerrar, una línea en [bitacora.md](bitacora.md) con enlace al acta.

## Reglas
- Atribuir cada idea a quien la dijo (`Pescador · Costo bajo`), para que el autor sepa qué combinaciones aportan.
- Si un panelista se salió de su rol o postura, o no entregó nada accionable, decirlo.
- Si el panel no generó choque, decirlo: fue mal elegido. Anotarlo en la bitácora.
- Breve: máximo 200 palabras. Una línea por choque. Aplica [correcciones.md](correcciones.md).
