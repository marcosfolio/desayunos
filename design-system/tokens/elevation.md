# Elevación

Implementadas como `--elevation-*` en `src/assets/styles/tokens.css`.

| Sombra | Token propuesto | Uso |
|---|---|---|
| `0 2px 4px rgba(0,0,0,0.1)` | `elevation-1` | **La sombra del sistema**: cards, header, tablas, auth-section, drag-drop |
| `0 2px 8px rgba(0,0,0,0.15)` | `elevation-2` | `dropdown-menu` |
| `0 2px 10px rgba(0,0,0,0.1)` | `elevation-2-soft` | `carousel-product` (variante más difusa de elevation-1) |
| `0 4px 4px rgba(0,0,0,0.2)` (`#0003`) | `elevation-cta` | `link-button` (desaparece en hover) |
| `0 4px 8px #423ac524` | `elevation-tinted` | `welcome-tag` (sombra teñida, única) |
| `0 0 10px rgba(0,0,0,0.1)` | `elevation-glow` | `menu-generator-container` (sin offset, halo) |
| `inset 0 1px 0 #FFE5C4, 0 10px 0 #915100` | `elevation-3d` | `generate-btn` — borde inferior sólido tipo botón físico; en `:active` se invierte |

## Reglas extraídas

- Elevación baja y gris: casi todo usa `elevation-1`.
- La elevación expresa interacción: `link-button` pierde la sombra al hacer hover (se "hunde"), `generate-btn` la comprime al hacer `:active`.
- `carousel-product` compensa con movimiento (`translateY(-5px)` en hover), no con más sombra.
