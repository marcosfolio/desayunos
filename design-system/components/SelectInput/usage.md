# SelectInput — cuándo usarlo

`<select>` controlado con estilo neutro.

## Cuándo sí

- Ordenación o selección entre varias opciones donde los filtros-pill ocuparían demasiado.

## Cuándo no

- Sí/No o encendido/apagado → `Switch`.
- Pocas opciones que conviene ver siempre → grupo de `FilterButton`.

## Estados

- `focus`: borde `#666`, sin outline nativo.

## Notas

- Estilo deliberadamente discreto (borde 1px gris). El patrón "outlined fuerte" de la app (borde 2px `--main-text-color`) está en `.sort-select` de `Shopping.css` — si se formaliza, conviene unificar.
