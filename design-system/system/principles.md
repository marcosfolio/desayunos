# Principios del sistema

Lo que el código ya practica (extraído) + reglas para mantener coherencia al crecer.

## Postura

**Organic growth**: este design-system documenta patrones que ya existen en pantallas reales; no anticipa componentes que nadie ha pedido. Nueva pieza entra aquí solo cuando se repite o se generaliza.

## Principios extraídos del código

1. **Superficie clara, texto oscuro.** Fondo `#f9f9f9`, cards blancas, texto `#242424`/`#333`. Nada de dark mode ni superficies oscuras (salvo el header de `.nutrients-table` y estados activos de filtro).
2. **Una sombra manda.** `0 2px 4px rgba(0,0,0,0.1)` es el default; más elevación solo para overlays (dropdown) y CTAs.
3. **Interactivos = borde 2px oscuro.** Filtros, selects de ordenación y LinkButton llevan `2px solid var(--main-text-color)`. Es la seña de identidad más reconocible.
4. **El dominio tiene su propio lenguaje cromático.** La paleta de nutrientes (protein/carb/vegetable/fat) es semántica: no reciclar esos colores para otra cosa.
5. **Cooper solo en titulares.** El cuerpo siempre va en la pila del sistema; las fuentes decorativas quedan confinadas a MenuGenerator.
6. **Desktop-down.** Todos los breakpoints son `max-width`; diseñar el caso grande primero, degradar a móvil.
7. **Feedback por color de texto en datos.** Las tablas comunican estado con `tr.success/.warning/.danger`, no con fondos.

## Reglas de gobierno

- Un componente se promueve a `src/components/` (y a esta carpeta) cuando lo usa más de una vista. Mientras viva en una sola vista, su CSS queda junto a la vista.
- Antes de introducir un hex nuevo: comprobar `tokens/colors.md` — si ya hay un valor para el mismo rol, reutilizarlo.
- Cada ficha de `components/` lleva `metadata.json` (datos: paths, props, tokens) + `usage.md` (criterio: cuándo sí, cuándo no). El código real sigue en `src/components/` — aquí solo está la ficha para el agente/humano.
