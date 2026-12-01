# Movimiento

## Transiciones

| Duración | Easing | Uso |
|---|---|---|
| `0.2s` | ease / default | `signin-button` background, dropdown-arrow |
| `0.3s` | ease / default | `Button`, `filter-button`, `carousel-button`, nav hover, `sort-select`, `drag-drop` border |
| `0.4s` | default | `.slider` del Switch y su knob |
| `0.5s` | ease | `carousel-track` translateX, `carousel-product` transform |

## Keyframes definidos

| Nombre | Duración | Uso |
|---|---|---|
| `gradientRotation` | 10s infinite | Gradiente animado del `.title` (MenuGenerator) |
| `rotate` | 1s linear infinite | Spinner `.rotating` durante generación |
| `pulse` | 0.5s ease-in-out infinite | `product-card.generating` (estado de espera) |
| `slideIn` | (definido en Home.css) | Entrada lateral — ⚠️ definido pero sin referencia clara en el CSS leído |

## Reglas extraídas

- Hover interactivo: `translateY(-5px)` en cards; inversión de color en `filter-button`.
- Las animaciones infinitas solo aparecen en `MenuGenerator` (es la vista "lúdica").
- No hay `prefers-reduced-motion` en ningún CSS — gap si algún día se opta por accesibilidad formal.
