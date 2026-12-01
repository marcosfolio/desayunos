# ProductCard — cuándo usarlo

⚠️ **No es un componente**: es un patrón CSS duplicado en dos vistas. Documentado aquí porque es el "card" de la app.

## Cuándo sí (el patrón)

- Cualquier ficha de producto/alimento en grid: imagen 200px, título, badge de nutriente, tabla nutricional, tags de comida.

## Cuándo no

- Elementos de carrusel compactos: `.carousel-product` es una variante con imagen cuadrada 1:1 y radius 12px.

## Anatomía

`.product-card` (blanco, radius 8px, sombra elevation-1) → `.product-tag[data-type]` circular top-left → `img` → `h3` → `.nutrition-table` → `.meal-tags`.

## Notas

- Definición duplicada literal en `Shopping.css` y `MenuComposer.css` (incluidos los 4 colores de `product-tag`).
- Extraer a `src/components/ProductCard/` eliminaría ~120 líneas duplicadas y haría único el punto de cambio.
