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
