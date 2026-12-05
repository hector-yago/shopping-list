# shopping-list

- perfil: web-spa (excepción: sin build ni dependencias, JS plano) · estándares: v0.2.0
- Contexto: PWA personal de lista de la compra (una lista filtrada por súper, precios, historial y estadísticas). Proyecto **nuevo**, **personal**. Se instala en el iPhone desde GitHub Pages y se lanza en el PC desde My Tools. Mismo patrón que `task-reminder`.

## Excepciones y particularidades
- JS plano (ES modules), sin build ni dependencias; Node 22 solo para tests, servidor local y e2e.
- Comandos: `npm test` · `node tests/e2e/e2e.mjs [--shots=carpeta]` · `npm run icons` · `npm run version:sync` · `node serve.mjs [puerto]` (8096; My Tools usa `abrir-shopping-list.ps1`, con `-Parar` y `-SoloComprobar`).
- `js/format.js`, `stores.js`, `products.js`, `list.js`, `stats.js` y `migrations.js` son puros (sin DOM ni reloj); la interfaz vive solo en `js/app.js`.
- Prohibido cambiar la forma de los datos sin migración + fixture + test (`docs/datos-y-migraciones.md`). Esquema actual: 2.
- Sin push, backend ni telemetría; iPhone y PC no se sincronizan (ADR 0001).
- Los iconos de súper son círculos con siglas, no logotipos (marca).
- `?hoy=AAAA-MM-DD`, `window.__setToday` y `__store` solo en `localhost`; usar `localhost`, no `127.0.0.1` (origen de My Tools).
- Publicar en GitHub Pages (`hector-yago/shopping-list`, rama `main`) requiere autorización expresa; commits con la identidad noreply del repo.
- Release: una vez al final de la cola (skill `release`), no por cada cambio.

## Más contexto
- Reglas de producto, diseño y estado pendiente: `docs/diseno.md` (requisitos en `docs/requisitos.md`, decisiones en `docs/adr/`).
