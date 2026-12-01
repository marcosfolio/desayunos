# Espaciado

La escala `--space-1…16` existe en `tokens.css` para código nuevo; el CSS actual conserva literales (migración pendiente).

No existe escala formal. Inventario de valores reales en uso, agrupados por función.

## Valores usados (rem)

| Valor | Uso dominante |
|---|---|
| `0.25rem` | Padding vertical de chips (`.meal-tag`) |
| `0.5rem` | Gaps internos, `button` icon gap, separaciones de checkbox |
| `0.75rem` | Padding vertical de botones, inputs de formulario |
| `1rem` | Padding base de botones/cards, gaps de filtros, margins de sección internas |
| `1.5rem` | Padding de cards de carrusel, `.form-group` margin |
| `2rem` | Padding de contenedores de vista, gaps de grid, margins de títulos |
| `3rem` | `menu-section` margin-bottom |
| `4rem` | `products-section` margin-top |

## Valores usados (px)

`4px` (celdas de nutrition-table), `6px` (tabla móvil), `8px` (celdas de tabla, padding select), `10px` (offset de `product-tag`), `12px` (padding link nav), `15px` (padding columna), `16px` (link-button padding), `20px` (padding contenedor y gap de carousel-group), `40px` (padding horizontal generate-btn).

## Patrones de layout

| Patrón | Valor |
|---|---|
| Padding de página | `2rem` (`shopping-container`, `menu-composer-container`, `upload-product-container`) |
| Max-width de contenido | `800px` (formularios, welcome), `1200px` (grids de producto), `1400px` (products-section) |
| Gap de grid de productos | `2rem` |
| Padding de card | `1rem`–`20px`–`2rem` (⚠️ tres valores para el mismo patrón) |
| Secciones | `margin-bottom: 2rem–3rem` |

## Escala propuesta (4px base)

Para formalizar: `space-1: 4px · space-2: 8px · space-3: 12px · space-4: 16px · space-5: 20px · space-6: 24px · space-8: 32px · space-10: 40px · space-12: 48px · space-16: 64px`. El inventario real encaja salvo `15px`, `34px` (Switch, dimensional) y `36px` (product-tag, dimensional).
