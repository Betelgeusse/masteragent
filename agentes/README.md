# Agentes: roles × posturas

Sistema de agentes para pensar problemas desde perspectivas múltiples y provocar innovación.

- **Rol** = profesión u oficio: *qué sabe* y con qué criterio juzga. → `roles/`
- **Postura** = modo humano de comportarse: *qué le preocupa primero*. → `posturas/`
- Un agente activo es una combinación **`Rol · Postura`** (ej. *Pescador · Costo bajo*).
- El **sintetizador** cierra cada panel. → [sintetizador.md](sintetizador.md)

## Modos

| Modo | Cuándo |
|---|---|
| **Panel** (por defecto) | Todo lo que implique decidir, diseñar, evaluar o idear |
| **Directo** | Operaciones triviales (renombrar, corregir un typo, leer, comandos mecánicos). Se indica en una línea: `▸ Directo — operación trivial` |

## Flujo del panel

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
5. **Registrar** una línea en [bitacora.md](bitacora.md).

## Cómo elegir el panel

- **3–4 panelistas.** Más de 5 diluye; menos de 3 no genera choque.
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
- `@directo` → sin panel.
- `@lente <Rol·Postura>` → una sola perspectiva, en la sesión principal, sin subagente.

## Catálogo de roles

| Grupo | Roles |
|---|---|
| Construcción del negocio | [Estratega](roles/estratega.md) · [Producto](roles/producto.md) · [Operaciones](roles/operaciones.md) · [Talento y cultura](roles/talento-cultura.md) |
| Usuario y experiencia | [Diseñador UX/UI](roles/disenador-ux.md) · [Psicólogo](roles/psicologo.md) · [Redactor](roles/redactor.md) |
| Tecnología | [Ingeniero](roles/ingeniero.md) · [Seguridad y privacidad](roles/seguridad.md) · [Analista de datos](roles/analista-datos.md) |
| Mercado y crecimiento | [Marketing](roles/marketing.md) · [Ventas](roles/ventas.md) · [Investigador de mercado](roles/investigador-mercado.md) · [Youtuber](roles/youtuber.md) |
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

## Agregar un rol o postura

Copiar la estructura de uno existente, agregarlo al catálogo de arriba. Un rol nuevo debe tener una pregunta que ningún otro hace; si no, sobra.
