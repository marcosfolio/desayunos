# Button — cuándo usarlo

Botón de acción primaria genérico (verde sólido). Renderiza texto + icono opcional.

## Cuándo sí

- Acción principal de una sección o formulario (guardar, generar, confirmar).
- Cuando necesitas un `<button>` con icono a la derecha del texto.

## Cuándo no

- Navegación → usa `LinkButton` (acepta `to`/`href`).
- Filtros seleccionables tipo pill → `FilterButton`.
- Acciones de la vista MenuComposer → allí el patrón es `.generate-button` (oscuro) definido en CSS de la vista, no este componente.

## Estados

- `hover`: oscurece a `#45a049`.
- `disabled`: gris `#ccc`, sin hover, `cursor: not-allowed`.

## Notas

- El ancho lo decide el contenedor; no hay variantes de tamaño ni de color (secondary/danger no existen — `.reset-btn` y `.submit-button` son clases sueltas, no variantes de Button).
