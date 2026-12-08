# shopping-list

- perfil: web-spa (excepción: sin build ni dependencias, JS plano) · estándares: v0.2.0
- Contexto: PWA personal de lista de la compra (una lista filtrada por súper, precios, historial y estadísticas). Proyecto **nuevo**, **personal**. Se instala en el iPhone desde GitHub Pages y se lanza en el PC desde My Tools. Mismo patrón que `task-reminder`.

## Excepciones y particularidades
- Capturas del e2e: `node tests/e2e/e2e.mjs --shots=carpeta`. Servidor: `node serve.mjs [puerto]` (8096; My Tools usa `abrir-shopping-list.ps1`, con `-Parar` y `-SoloComprobar`).
- `js/format.js`, `stores.js`, `products.js`, `list.js`, `stats.js` y `migrations.js` son puros (sin DOM ni reloj); la interfaz vive solo en `js/app.js`.
- Datos entre versiones: `docs/datos-y-migraciones.md`. Esquema actual: 3.
- iPhone y PC no se sincronizan (ADR 0001).
- Los iconos de súper son círculos con siglas, no logotipos (marca).
- `?hoy=AAAA-MM-DD`, `window.__setToday` y `__store` solo en `localhost`.
- Publicación en GitHub Pages (`hector-yago/shopping-list`, rama `main`) con el release, sin pedir permiso; commits con la identidad noreply del repo.
- Release: una vez al final de la cola (skill `release`), no por cada cambio.

## Más contexto
- Reglas de producto, diseño y estado pendiente: `docs/diseno.md` (requisitos en `docs/requisitos.md`, decisiones en `docs/adr/`).
