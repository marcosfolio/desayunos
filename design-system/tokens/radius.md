# Radios (border-radius)

Implementados en `src/assets/styles/tokens.css` y consumidos por todo el CSS. `50px` (welcome-tag) es `--radius-tag`.

| Valor | Token propuesto | Uso |
|---|---|---|
| `4px` | `--radius-xs` | Inputs, selects, imágenes dentro de cards, botón submit, error-message |
| `5px` | `--radius-sm` | `.proteins-list`, `generate-btn`, `reset-btn` (⚠️ casi duplicado de 4px) |
| `8px` | `--radius-md` | Cards (`product-card`, `auth-section`), `generate-button`, sort-select, dropdowns, drag-drop, nutrition-table |
| `10px` | `--radius-lg` | `link-button`, `menu-generator-container` |
| `12px` | `--radius-xl` | `carousel-product` en `Carousel.css` (⚠️ la misma clase usa 8px en `Home.css`) |
| `20px` | `--radius-pill` | `filter-button` |
| `1rem` | `--radius-chip` | `.meal-tag` (16px ≈ 20px, mismo rol) |
| `34px` | `--radius-round` | `.slider.round` del Switch |
| `50%` | `--radius-circle` | Avatares, `product-tag`, `carousel-button`, `welcome-tag` |

## Regla extraída

- Contenedores y superficies: 8px.
- Elementos interactivos outlined (filtros, chips): pill.
- El único radio "grande" real es 10–12px; el sistema no pasa de ahí salvo círculos.
