# Nightingale

Asistente de hogar cliente-servidor (web/PWA + API), multi-hogar desde el día 1. Se define a partir de piezas de `/hogar` (app wedding).

- **Ruta:** `../nightingale`
- **Fuente de verdad:** `../nightingale/docs/` (empezar por `docs/README.md`). `CLAUDE.md` del repo apunta ahí.
- **Estado:** construcción. Plan paso a paso en `docs/17-plan.md`. Al 2026-12-12: Fase 1 completa salvo 1.4 (probar con Docker) y 1.10 (protección de `main`, depende de 0.2: repo público o privado). Fase 2: api completa (2.1–2.7: cuentas, sesiones, perfil, hogares, invitaciones, roles, personas, categorías); web 2.8–2.10 hechos: **Fase 2 completa** (pendiente: lista de dispositivos en Perfil, falta endpoint). Fase 3: 3.1 hecho (dominio de actividades, 7 decisiones nuevas en docs/02); 3.2 hecho (OpenAPI de todo el proyecto desde Zod, migración 0005 por día civil, 14 casos de uso de actividades con integración en Postgres, rutas REST y cliente tipado `ApiClient.call()`); después, reestructura a dos proyectos independientes `backend/` y `frontend/` (ADR 0014, pedida por el autor). 3.3 partido en 4 (decisiones del tablero en docs/07 y 12): 3.3 terminado (3.3.0 tope, 3.3a tablero y Hecha, 3.3b Se repite y Por agendar, 3.3c edición, pausar y reanudar). 3.4 partido en 3 (ADR 0015: rejilla propia, módulo `calendar` con `CalendarSource`; regla del autor: todo lo que tiene fecha sale en el calendario): 3.4a hecho (api y prueba de rendimiento); 3.4b hecho (web: mes, semana, barra del día, filtros); 3.4c hecho (acciones en la barra del día): **3.4 terminado**. 3.5 hecho (historial: migración 0007 con registro de movidas solo-agregar, elegido por el autor; filtros tipo/persona/búsqueda/actividad en la URL). 3.6 partido en 2 (ADR 0016, modo reducido Ingeniero · Costo bajo y QA · Escepticismo; 5 decisiones del autor: solo acciones sobre ocurrencias sin red, hora del dispositivo con ventana de 7 días (regla 3c), cerrar sesión avisa y borra, sin purga de claves, partir en 2): 3.6a hecho (Idempotency-Key con reserva, outbox en Dexie); 3.6b hecho (service worker solo del armazón, copia de lecturas con lo pendiente encima, chip, cerrar sesión con pendientes): **3.6 terminado**. Desde 2026-12-12 el autor pidió avanzar sin pedir autorización entre pasos. 3.7 hecho (fusión por campo, ADR 0017; decisiones tomadas por Claude siguiendo la regla 7a, a revisión del autor): **Fase 3 completa**. Fase 4 (Proyectos): 4.1 hecho (dominio: avance, líneas, ciclos, herencia) y 4.2 hecho (casos de uso con fakes, migración 0010); decisiones de Claude anotadas en docs/14 a revisión del autor. 4.3 hecho (tareas como actividades en la misma transacción, ADR 0018); 4.4 hecho (nombres de línea, Copiar proyecto); 4.5 hecho (rutas y web de proyectos); 4.6 (historial) y 4.7 (calendario) hechos: **Fase 4 terminada**. Fase 5 (Finanzas, tema tokyo): 5.1 hecho (bolsas, categorías y catálogos; ADR 0019: households avisa a `HouseholdListener` en la misma transacción y finance siembra; Finanzas › Ajustes en la web). 5.2 hecho (gastos: conceptos con tramos sobre el motor de fechas de actividades, Por confirmar, Por revisar, Movimientos; dinero en centavos). 5.3 hecho (compras críticas: job idempotente en la api cada hora, migración 0012). 5.4 hecho (cuentas básicas adelantadas, apartados con skin del banco y `Debe tener hoy`, deudas con tabla historial + proyección, cortes e impacto; decisiones en docs/13 · Decisiones de 5.4). 5.5 hecho (ingresos y cobros, reparto por quincena con transferencias calculadas, `Hecha` parcial e Imprimir, tarjetas de cuenta con Límite y billetera con retiro; decisiones y pendientes en docs/13 · Decisiones de 5.5). 5.6 hecho (estado Q1 · Q2 · Mes por bolsa, gasto por categoría, filtros del historial en la URL). Sigue 5.7.
- **MVP:** tres módulos — Actividades (`12`), Finanzas (`13`), Proyectos (`14`) — conectados por redirección con query params (ADR 0008).

## De dónde sale cada módulo (wedding `/hogar` → Nightingale)
| Nightingale | Piezas de `/hogar` (`../wedding/src/hogar/`) |
|---|---|
| Actividades (`12-activities.md`) | Actividades (periódicas, labores, únicas), Solicitudes, Calendario, Compras críticas |
| Finanzas (`13-finance.md`) | Dinero: bolsas, categorías, gastos, apartados, deudas (por categoría), cuentas, quincenas, reparto, pagos periódicos, fondo de reserva, compras próximas |
| Proyectos (`14-projects.md`) | Proyectos: tareas anidadas, etapas, líneas de actividades, bloqueos, metas de avance |
| Fuera del MVP | Mandado, Lectura, Idiomas, Nutrición, Entreno, Libertad financiera, Notas |

Regla del producto (de `01-producto.md`): un módulo de /hogar entra solo cuando su objetivo está definido y no se cruza con otro.

## Diferencias clave con /hogar
| /hogar | Nightingale |
|---|---|
| Estático, un usuario, localStorage, JSON único con merge por id | Cliente-servidor, multi-hogar, PostgreSQL con RLS |
| React islands en Astro | Angular 21 (signals, zoneless) |
| Sin backend | Fastify + OpenAPI desde Zod + TypeORM |
