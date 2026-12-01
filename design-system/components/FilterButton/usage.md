# FilterButton — cuándo usarlo

Pill outlined para filtrar una lista por un valor (tipo de alimento, objetivo…).

## Cuándo sí

- Grupos de filtros de selección única o toggle (`.goals-filter`, `.filter-menu`).
- Cuando el estado activo debe ser visible de un vistazo (invierte a fondo oscuro).

## Cuándo no

- Acción única no persistente → `Button`.
- Selección entre muchas opciones → `SelectInput` (menos espacio).

## Estados

- `active` (selectedType === type): fondo `#242424`, texto blanco. Mismo aspecto que hover.

## Notas

- El estado lo controla el padre; el componente es presentacional.
