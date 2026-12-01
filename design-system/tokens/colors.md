# Colores

Implementado en `src/assets/styles/tokens.css` (2026-12-01): los nombres semánticos ya existen como custom properties y el CSS los consume. `--main-text-color` se mantiene como alias de `--color-text-primary` por compatibilidad.

## Variable existente

| Token real | Valor | Uso |
|---|---|---|
| `--main-text-color` | `#242424` | Texto principal; también se reutiliza como color de acción oscuro (fondos de `generate-button`, `carousel-button`, `filter-button.active`) |

## Texto

| Valor | Token | Dónde aparece |
|---|---|---|
| `#242424` | `color-text-primary` | `--main-text-color` |
| `#333333` | `color-text-body` | Párrafos, títulos de sección, tabla, labels de formulario |
| `#666666` | `color-text-muted` | Texto secundario, `.meal-tag`, `.product-nutrition`, `.loading` |

## Superficies

| Valor | Token | Dónde aparece |
|---|---|---|
| `#f9f9f9` | `color-surface-page` | `body`, `header-menu`, filas pares de tabla |
| `#ffffff` | `color-surface-card` | Cards, formularios, dropdowns, selects |
| `#f5f5f5` | `color-surface-sunken` | `.nutrition-table`, `.proteins-list`, hover de `sort-select` |
| `#f0f0f0` | `color-surface-chip` | `.meal-tag`, hovers de menú |

## Acción / marca

| Valor | Token | Dónde aparece |
|---|---|---|
| `#4CAF50` | `color-action-primary` | `Button`, `Switch` activo |
| `#45a049` | `color-action-primary-hover` | `Button:hover` |
| `#fbd570` | `color-action-secondary` | `LinkButton`, `google-signin-button` |
| `#f5c94d` / `#f5c846` | `color-action-secondary-hover` | Hover de `LinkButton` y de Google sign-in (⚠️ dos valores distintos para lo mismo) |
| `#FFA12B` | `color-action-playful` | `generate-btn` (MenuGenerator) |
| `#F78900` | `color-action-playful-active` | `generate-btn:active` |
| `#94580b` / `#915100` | `color-action-playful-edge` | Borde y sombra 3D de `generate-btn` |
| `#4285f4` | `color-action-upload` | `submit-button`, drag-drop activo |
| `#3367d6` | `color-action-upload-hover` | `submit-button:hover` |

## Feedback

| Valor | Token | Dónde aparece |
|---|---|---|
| `#dc3545` | `color-danger` | Errores, `signout-button`, `Table` fila `warning` |
| `#f8d7da` | `color-danger-surface` | Fondo de `error-message`, hover de signout |
| `#f44336` | `color-danger-strong` | `reset-btn` |
| `#ff3333` | `color-danger` (duplicado) | `nutrition-table` fila `danger` (⚠️ inconsistente con `#dc3545`) |
| `#28a745` | `color-success` | Filas `success` de tablas |
| `#ff9933` | `color-warning` | `nutrition-table` fila `warning` (⚠️ en `Table.css` la fila `warning` usa `#dc3545`) |

## Paleta de nutrientes (codificación semántica del dominio)

| Tipo | Fondo | Borde | Uso |
|---|---|---|---|
| `protein` | `#f09c8e` | `#804646` | `.product-tag[data-type="protein"]` |
| `carbohydrate` | `#ceb470` | `#9f7d27` | `.product-tag[data-type="carbohydrate"]` |
| `vegetable` | `#90be6d` | `#43691d` | `.product-tag[data-type="vegetable"]` |
| `fat` | `#ffd166` | `#cc9933` | `.product-tag[data-type="fat"]` |

## Acentos puntuales

| Valor | Dónde | Nota |
|---|---|---|
| `#efebfd` / `#c1befa` / `#3d3a79` | `.welcome-tag` (Home) | Chip decorativo lila; sombra `#423ac524` |
| `#FFD700` / `#FFA500` / `#FF4500` | Gradiente animado de `.title` (MenuGenerator) | Solo decorativo |
| `#FFE5C4` | Highlight inset de `generate-btn` | Parte del efecto 3D |

## Neutros de borde

`#dddddd` (bordes de tabla, separadores), `#cccccc` (bordes de input, disabled, drag-drop), `#eeeeee` (separador de dropdown, `.nutrition-section`).

## Reglas extraídas

- El texto oscuro `#242424` hace doble función de color de acción "neutro" (botones oscuros, chips activos). Si se formaliza, separar `color-action-neutral` de `color-text-primary` aunque compartan valor.
- Los elementos interactivos "outlined" usan siempre `border: 2px solid var(--main-text-color)` (FilterButton, sort-select, LinkButton).
