# Table — cuándo usarlo

Tabla de dos columnas (nombre / valor) pensada para datos nutricionales.

## Cuándo sí

- Resúmenes clave-valor: nutrientes, totales del menú.

## Cuándo no

- Tablas densas con muchas columnas (el layout fixed 60/40 solo cubre 2 columnas).
- Listas accionables tipo tarjeta → `ProductCard`/grid.

## Tipos de fila

`regular` | `success` (#28a745) | `warning` (#dc3545 — ojo, rojo) | `danger` (tipado pero sin estilo en Table.css).

## Notas

- `warning` pinta rojo igual que un error: revisar si debería ser `#ff9933` como en `.nutrition-table` de Shopping.
