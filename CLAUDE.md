# Itaka Post-Tour — Página Web para Turistas en Venecia

**Host:** Cloudflare Pages — `itaka-post-tour.pages.dev`
**Stack:** HTML + CSS + JS vanilla. Sin build step.

Página post-tour para turistas de **Itaka Tours** en Venecia. Estilo elegante, moderno, negro/blanco/dorado.

> Para detalles extensos (subcarpetas de imágenes, specs del hero, paquetes de fotografía, lista de tours, roadmap) → leer [`memory.md`](./memory.md) on-demand.

---

## Mapa del sitio

| Archivo | Rol |
|---------|-----|
| `index.html` | Hero fullscreen + 3 CTAs + opinión (Google/TripAdvisor) + video YouTube |
| `tours.html` | Grid de los 5 tours disponibles |
| `restaurantes.html` | **La página más usada.** Lista de lugares con filtros por categoría y zona + "Cerca de mí" |
| `fotografia.html` | Galería, video, paquetes y CTA WhatsApp |
| `feedback.html` | **Desactivada** — el archivo existe pero sin links desde nav/footer (las reseñas se canalizan vía Google + TripAdvisor) |

---

## Convenciones críticas (no romper)

- **`Images/` con I mayúscula** — Cloudflare Pages es case-sensitive, nunca `images/`
- **Dónde Comer:** cada `.place-card` necesita `data-cat`, `data-zone`, `data-lat` y `data-lng` correctos; sin ellos fallan los filtros y "Cerca de mí". No inventar recomendaciones, precios ni datos sin gluten: los da Julián
- **Responsive del hero index:** ajustes solo en el bloque base o `@media (min-width: 641px)`. Nunca tocar `@media (max-width: 640px)` sin necesidad explícita
- **Nav sincronizado** entre las 5 páginas (header desktop, mobile-nav, footer "Páginas"): cualquier cambio debe replicarse en todos los archivos HTML
