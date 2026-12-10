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
