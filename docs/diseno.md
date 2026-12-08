# Reglas de diseño

Decisiones en `adr/`, requisitos en `requisitos.md`.

- Una sola lista (`items`, un elemento por producto) sobre un catálogo de **productos habituales** (`products`); crear un producto desde Compra lo añade a Habituales.
- Preferencia por súper: `p` preferido · `n` no válido · sin marcar = **válido**. Con un súper elegido, los pendientes «no válido» se ocultan (línea desplegable «N ocultos»).
- Iconos de súper entre nombre y precio (`list.iconStores`): en «Todos», los súpers preferidos; en un súper concreto, solo los OTROS preferidos y solo si ese súper no es el preferido del producto. Sin preferidos, sin iconos. No hay colores de «válido».
- Precio por **unidad de medida** (ud, kg, g, l); cantidades decimales. Sin precio manual se usa la **media de las últimas 5 compras con precio** (`≈`). Caro/barato: precio manual vs. esa media, ±`thresholdPct` (15 %), con ≥2 compras con precio.
- Finalizar: comprados → historial (fecha, súper, cantidad, precio si lo hay, `pid` de la compra) y salen de la lista; no disponibles → pendiente; pendientes se quedan. Se puede deshacer desde el aviso.
- Círculo de progreso: `(comprados + no disponibles) / total` de lo visible; verde comprados, rojo no disponibles.
- `js/format.js`, `stores.js`, `products.js`, `list.js`, `stats.js` y `migrations.js` son **puros** (sin DOM ni reloj): reciben «hoy» como clave `YYYY-MM-DD`. La interfaz vive solo en `js/app.js`.
- Persistencia: un único documento JSON (`js/store.js`) en IndexedDB. **Prohibido cambiar la forma de los datos sin migración + fixture + test** (`docs/datos-y-migraciones.md`).
- Sin push, sin backend, sin telemetría. Datos solo en el dispositivo; export/import JSON + copias automáticas. iPhone y PC **no se sincronizan** (fuera de v1).
- Los iconos de súper son círculos con siglas, no logotipos (derechos de marca).
- Tema claro/oscuro con tokens CSS (los de task-reminder); texto de interfaz en castellano; código en inglés.
- `?hoy=AAAA-MM-DD` y `window.__setToday`/`__store` solo funcionan en `localhost` (pruebas).
- El origen `localhost` es el de My Tools (datos del PC); usar siempre `localhost`, no `127.0.0.1`.

- Habituales: `product.hidden` (ocultar/mostrar a mano; se reinicia en `finalize`), filtro `habFilter` (visible|hidden|all) y orden `habSort` (az|last) en `settings`. Esquema 2. `product.category` (congelador|nevera|despensa|aseo|'' sin categoría), se elige en la ficha del habitual y se muestra en su fila. Filtro por categoría `settings.habCategory` (all|none|clave), sin cambio de esquema. Esquema 3.

## Pendiente conocido
- 0.2.0 (local, sin publicar): Habituales con ocultar/filtro/orden y etiqueta verde «En la lista»; migración de esquema 1→2.
- 0.1.1 (local, sin publicar en Pages): exportar ya no falla si compartir ficheros no funciona (descarga). Publicada 0.1.0 el 2026-11-23 en `hector-yago/shopping-list` (commit b928cc2); URL `https://hector-yago.github.io/shopping-list/`. Remoto `origin` = `https://github.com/hector-yago/shopping-list.git` (el antiguo con 3 «p» redirige). Commits con identidad noreply del repo, no el correo personal.
- Instalación y persistencia en iPhone real: prueba manual (`docs/pruebas.md`).
- Sincronización iPhone↔PC / compartir lista; categorías por pasillo; logotipos reales: fuera de v1 (ADR 0001).
