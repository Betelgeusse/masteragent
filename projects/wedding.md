# Wedding (+ /hogar)

Sitio estático de la boda que además aloja `/hogar`, el gestor personal del hogar del que nace Nightingale.

- **Ruta:** `../wedding`
- **Fuente de verdad:** `../wedding/CLAUDE.md` (detallado, en inglés).
- **Stack:** Astro 6 estático, React 19 islands, Tailwind v4, Vitest. `npm run check` = typecheck + tests + build.
- **Fronteras:** todo fuera de `src/hogar` y `src/pages/hogar.astro` es el sitio de la boda; no tocarlo desde trabajo de Hogar.
- **Rol actual:** laboratorio funcional. Lo que se valida aquí con uso real se lleva a Nightingale (ver [nightingale.md](nightingale.md)).
