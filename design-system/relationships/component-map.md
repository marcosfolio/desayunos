# Mapa de relaciones

Quién compone a quién y qué vista usa cada cosa (verificado contra los imports reales).

## Árbol de composición

```text
App.tsx
└── HeaderMenu
│   └── LoginComponent          (posición absolute, z-index 101)
│
views/Home
├── MenuGenerator
│   └── Button
├── Carousel                    (autoplay, sin flechas)
├── .carousel-products          (patrón CSS propio de Home.css, CON flechas)
├── .welcome-tag                (chip decorativo, CSS)
└── LinkButton
│
views/Shopping
├── FilterButton × N            (filtros por tipo/objetivo)
├── SelectInput                 (ordenación)
├── Table                       (nutrición por producto)
├── .product-card (CSS)         (grid principal)
│   ├── .product-tag[data-type] (badge nutriente)
│   ├── .nutrition-table
│   └── .meal-tag
└── LinkButton
│
views/MenuComposer
├── FilterButton
├── Table                       (totales del menú)
├── .product-card (CSS, duplicado de Shopping)
├── .generate-button (CSS propio)
└── LinkButton
│
views/UploadProduct             (solo CSS, sin componentes compartidos)
views/FoodAndPortions           (solo CSS, tablas .nutrients-table propias)
```

## Matriz vista ↔ componente

| Componente / patrón | Home | Shopping | MenuComposer | UploadProduct | FoodAndPortions |
|---|:-:|:-:|:-:|:-:|:-:|
| Button | (vía MenuGenerator) | — | — | — | — |
| LinkButton | ✓ | ✓ | ✓ | — | — |
| FilterButton | — | ✓ | ✓ | — | — |
| SelectInput | — | ✓ | — | — | — |
| Switch | — | — | — | — | — |
| Table | — | ✓ | ✓ | — | — |
| Carousel | ✓ | — | — | — | — |
| .product-card (CSS) | (`.carousel-product`) | ✓ | ✓ | — | — |
| .product-tag (CSS) | — | ✓ | ✓ | — | — |
| .nutrition-table (CSS) | — | ✓ | ✓ | — | — |

## Reglas extraídas

- Los componentes React compartidos viven en `src/components/<Name>/` (tsx + css + test).
- Los "componentes" de vista (`.product-card`, `.welcome-tag`, `.generate-button`, `.drag-drop-area`) son clases CSS re-declaradas en cada vista — ver `system/gaps.md`.
- `Switch` es el único componente sin consumidor; `UploadProduct` y `FoodAndPortions` son las vistas más aisladas.
