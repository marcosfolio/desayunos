# LinkButton — cuándo usarlo

Botón amarillo con borde oscuro que navega. Es la CTA visual de la app.

## Cuándo sí

- Navegación destacada entre vistas ("Ir a la compra", "Crear menú").
- Enlaces externos (`href` + `target="_blank"` gestiona `rel` automáticamente).

## Cuándo no

- Acciones que no navegan (submit, toggle, generar) → `Button` o botón propio.
- Texto en línea dentro de un párrafo → usa un `<a>` o `<Link>` sin estilo de botón.

## Estados

- `hover`: `#f5c94d` y pierde la sombra (efecto "hundido").

## Notas

- Decide `<a>` vs `<Link>` por `href` vs `to`; si falta `to`, cae a `/`.
