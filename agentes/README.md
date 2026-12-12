# Agentes: roles × posturas

Sistema de agentes para pensar problemas desde perspectivas múltiples y provocar innovación.

- **Rol** = profesión u oficio: *qué sabe* y con qué criterio juzga. → `roles/`
- **Postura** = modo humano de comportarse: *qué le preocupa primero*. → `posturas/`
- **Piensa como** = la analogía con la que el rol razona (ej. el Diseñador UX piensa como *Paciente psiquiátrico con TOC*). Vive en cada archivo de `roles/`, debajo de **Lente**, junto con **Qué aporta al pensar así**. → ver [Piensa como](#piensa-como)
- Un agente activo es una combinación **`Rol · Postura`** (ej. *Pescador · Costo bajo*).
- El **sintetizador** cierra cada panel. → [sintetizador.md](sintetizador.md)

## Modos

| Modo | Cuándo | Agentes |
|---|---|---|
| **Panel** | Solo diseño a gran escala: arquitectura o stack de un proyecto, producto nuevo, rediseño de un sistema, decisiones difíciles de revertir | 3–4 + sintetizador |
| **Reducido** (por defecto) | Tareas cotidianas: implementar, corregir, ajustar, revisar, decidir algo acotado | **Máximo 2**, sin sintetizador formal |
| **Directo** | Operaciones triviales (renombrar, corregir un typo, leer, comandos mecánicos). Se indica en una línea: `▸ Directo — operación trivial` | 0 |

**Modo reducido:** se propone en el mismo formato que el panel (1–2 líneas `Rol · Postura — qué se espera`) y se espera el OK. Con 2 agentes, conviene que estén en tensión. Cierra el sintetizador con su versión breve (ver [sintetizador.md](sintetizador.md)). No se registra en la bitácora.

## Formato de respuesta (panel y reducido)

Toda respuesta con agentes se entrega a nombre de cada agente, luego una línea `***` y al final el sintetizador. Lo del sintetizador debe poder leerse solo, sin haber leído lo de arriba.

```
**<Rol · Postura>:** <su aporte, 1–3 líneas>
**<Rol · Postura>:** <su aporte, 1–3 líneas>

***

**Sintetizador:** <la respuesta final, limpia>
```

En modo directo no hay agentes: se responde normal.

## Flujo del panel (diseño a gran escala)

1. **Clasificar** el problema: dominio, fase (idear, decidir, ejecutar, revisar), qué tan reversible es.
2. **Proponer el panel y esperar el OK del autor. SIEMPRE, sin excepción.** Formato:
   ```
   Panel propuesto para: "<problema en una línea>"
   1. <Rol> · <Postura> — <qué se espera de esta combinación>
   2. ...
   Sintetizador: <qué debe resolver>
   ¿Lanzo, cambias alguno, o lo resuelvo directo?
   ```
3. **Lanzar** los panelistas en paralelo como subagentes `panelista` (`.claude/agents/panelista.md`). Cada uno arranca sin contexto, así que el prompt debe incluir: rol, postura, el problema completo, el contexto relevante y las rutas de los archivos que debe leer.
4. **Sintetizar** en la sesión principal (que tiene el contexto completo), siguiendo [sintetizador.md](sintetizador.md).
5. **Registrar** el acta en `reuniones/` y una línea en [bitacora.md](bitacora.md) con su enlace (ver [sintetizador.md](sintetizador.md#acta)).

## Cómo elegir el panel

- **3–4 panelistas** (solo en modo panel). Más de 5 diluye; menos de 3 no genera choque. Si el problema no justifica 3, es modo reducido.
- **Al menos un par en tensión** (ver tabla de posturas). Un panel donde todos estarán de acuerdo no sirve.
- **Posturas distintas** entre panelistas, salvo que se busque explorar una postura a fondo.
- **Al menos un rol fuera del dominio** (oficio, no convencional o adversario) cuando se busque innovar. La idea nueva suele venir de quien mira con la lógica de otro oficio.
- **Un adversario** (asesino, estafador, ladrón, policía) antes de algo irreversible o que toque dinero, datos o confianza de usuarios.

| Situación | Sugerencia de postura |
|---|---|
| Explorar ideas | Ambición, Confusión |
| Antes de algo irreversible | Temor |
| Elegir stack, proveedor, gasto | Costo bajo |
| Validar un supuesto o una cifra | Escepticismo |
| Revisar textos, UX, onboarding | Confusión |
| Sin señal clara | Neutral |

## Atajos del autor

- `@panel <Rol·Postura>, <Rol·Postura>, ...` → panel definido por el autor (aun así se confirma antes de lanzar).
- `@reducido <Rol·Postura>[, <Rol·Postura>]` → modo reducido definido por el autor (máximo 2).
- `@directo` → sin agentes.
- `@lente <Rol·Postura>` → una sola perspectiva, en la sesión principal, sin subagente.

## Catálogo de roles

| Grupo | Roles |
|---|---|
| Construcción del negocio | [Estratega](roles/estratega.md) · [Producto](roles/producto.md) · [Operaciones](roles/operaciones.md) · [Talento y cultura](roles/talento-cultura.md) |
| Usuario y experiencia | [Diseñador UX/UI](roles/disenador-ux.md) · [Psicólogo](roles/psicologo.md) · [Redactor](roles/redactor.md) |
| Tecnología | [Ingeniero](roles/ingeniero.md) · [Seguridad y privacidad](roles/seguridad.md) · [Analista de datos](roles/analista-datos.md) |
| Mercado y crecimiento | [Marketing](roles/marketing.md) · [Ventas](roles/ventas.md) · [Investigador de mercado](roles/investigador-mercado.md) · [Analista de retención](roles/analista-retencion.md) · [Youtuber](roles/youtuber.md) |
| Dinero y ley | [Financiero](roles/financiero.md) · [Contador](roles/contador.md) · [Abogado](roles/abogado.md) |
| Pensamiento no convencional | [Genio visionario](roles/genio-visionario.md) · [Gran maestro de ajedrez](roles/gran-maestro-ajedrez.md) |
| Oficios | [Albañil](roles/albanil.md) · [Agricultor](roles/agricultor.md) · [Químico](roles/quimico.md) · [Aprendiz de cocina](roles/aprendiz-cocina.md) · [Pescador](roles/pescador.md) |
| Adversarios | [Asesino](roles/asesino.md) · [Estafador](roles/estafador.md) · [Ladrón](roles/ladron.md) · [Agente de policía](roles/policia.md) |

Adversarios, cómo no se pisan: el **asesino** destruye el negocio, el **ladrón** le extrae valor, el **estafador** abusa de la confianza de sus usuarios, la **policía** investiga y previene a los otros tres. Todos analizan para **defender**: entregan vulnerabilidad + blindaje, nunca tácticas para usar contra personas.

## Catálogo de posturas

| Postura | Imita a | Tensión natural con |
|---|---|---|
| [Neutral](posturas/neutral.md) | Profesional estándar | — |
| [Costo bajo](posturas/costo-bajo.md) | Dueño que paga de su bolsillo | Ambición |
| [Temor](posturas/temor.md) | Alguien que ya perdió algo antes | Ambición |
| [Confusión](posturas/confusion.md) | Recién llegado sin contexto | Cualquier experto |
| [Ambición](posturas/ambicion.md) | Emprendedor que piensa en grande | Costo bajo, Temor |
| [Escepticismo](posturas/escepticismo.md) | Inversionista que no cree sin evidencia | Ambición, Genio visionario |

## Piensa como

Cada rol razona a través de una analogía tomada de otro oficio o personaje. La analogía es lo que hace que el agente no responda como un profesional genérico: le da una forma concreta de mirar el problema.

En cada archivo de rol, justo debajo de **Lente**:

```markdown
**Piensa como:** <analogía>

**Qué aporta al pensar así:** <qué ve o hace distinto gracias a esa analogía, en 1–2 frases>
```

Reglas:
- **Qué aporta al pensar así es obligatorio.** Una analogía sin aporte descrito es decoración: debe decir qué detecta, qué decide o qué evita el rol por pensar de esa manera.
- **Fuente de verdad: el archivo del rol.** El organigrama (`organizacion/organigrama.html`) repite apodo y aporte para mostrarlos; si cambian, se cambian primero aquí y luego allá.
- El panelista encarna la analogía (ver `.claude/agents/panelista.md`): el rol dice qué sabe, la postura qué le preocupa primero, el *piensa como* cómo razona.

## Cómo se corrige a un agente

Los agentes no recuerdan nada entre ejecuciones. Aprender = editar el archivo que leen al arrancar. Ningún agente edita su archivo ni el de otro.

**Ritual (cuando al CEO no le gusta cómo trabajó un agente):**
1. El CEO dice qué no le gustó.
2. La sesión principal pregunta, si no es obvio:
   - **Qué capa:** el rol, la postura o el *piensa como*.
   - **Alcance:** solo este proyecto (por defecto) o todos.
3. La sesión principal muestra el cambio y el CEO lo aprueba.
4. Commit `aprende(<rol|todos>): <motivo>` y una línea en [bitacora.md](bitacora.md). Para deshacerlo: `git revert`.

**Dónde se escribe:**
| Alcance | Archivo |
|---|---|
| Todos los agentes | [correcciones.md](correcciones.md) |
| Un puesto, todos los proyectos | `roles/<rol>.md` → sección **Cómo trabaja ahora (correcciones del CEO)** |
| Un puesto, un proyecto | Docs del proyecto, sección de correcciones de agentes |

**Formato de cada entrada** (también sirve para lo que sí funcionó, así el agente no solo aprende a complacer):
```markdown
- **<fecha> · <título corto>.**
  - Antes: <qué hacía>
  - Ahora: <qué debe hacer>
  - Ejemplo: <antes → después>
```

**Reglas:**
- Las correcciones mandan sobre el resto de la ficha. El panelista las cita en **Correcciones aplicadas:**.
- **Máximo 5 entradas por archivo.** Al llegar a 5, se integran en la ficha y se borran.
- **El núcleo no se toca sin OK explícito:** Lente, Piensa como y la pregunta que solo ese rol hace. Si una corrección lo diluye, se rechaza.
- Un agente puede **proponer** una corrección para un subordinado en su informe; solo el CEO aprueba.

## Comandas

Los agentes se dan órdenes con comandas escritas; la sesión principal es el despachador que las entrega. Plantillas en [comanda.md](comanda.md).

- El organigrama decide **quién** recibe la orden, no cuántos saltos da.
- **Máximo 2 saltos.** Las órdenes solo bajan; los informes solo suben.
- Un puesto no se repite en la misma cadena (sin círculos).
- El CEO aprueba el presupuesto de agentes. Si se agota, el trabajo se detiene y se le pregunta.
- Ningún puesto aprueba en nombre del CEO.

## Agregar un rol o postura

Copiar la estructura de uno existente, agregarlo al catálogo de arriba. Un rol nuevo debe tener una pregunta que ningún otro hace; si no, sobra. Todo rol nuevo lleva **Piensa como**, **Qué aporta al pensar así** y la sección vacía **Cómo trabaja ahora (correcciones del CEO)**.
