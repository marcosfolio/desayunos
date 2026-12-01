# MenuGenerator — cuándo usarlo

Pieza lúdica de Home: título con gradiente animado, frase cursiva, palabras generadas y botón 3D.

## Cuándo sí

- Solo en `Home` — es un organismo de una vista, no un patrón reusable.

## Cuándo no

- Como referencia de estilo para otros componentes: sus tokens (Passion One, sombra 3D, radius 5px) son excepciones deliberadas, no la norma.

## Notas

- `.generate-btn` usa sintaxis legacy (`filter: dropshadow`, `-webkit-box-shadow`). Funciona, pero si se toca conviene reescribir con `box-shadow` estándar.
