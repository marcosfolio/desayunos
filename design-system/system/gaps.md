# Gaps e inconsistencias detectadas

Hallazgos de la extracción (2026-12-01), ordenados por impacto. Nada de esto está arreglado — es la lista de deuda de diseño.

## Alto

1. ~~**Sin variables de diseño.**~~ **Resuelto 2026-12-01**: `src/assets/styles/tokens.css` define 87 custom properties y todo el CSS las consume (colores, radios, elevación, fuentes, z-index). Pendiente solo la escala de espaciado.
2. **`.product-card` + `.product-tag` + `.meal-tag` + `.nutrition-table` duplicados literalmente** en `Shopping.css` y `MenuComposer.css` (~120 líneas). Es el patrón más usado del producto y no existe como componente.
3. **Dos carruseles distintos.** `components/Carousel` (autoplay, radius 12px) y el patrón de `Home.css` (flechas, radius 8px, breakpoints). Home usa ambos.

## Medio

4. **`Switch` huérfano**: implementado y testeado, sin uso en vistas.
5. **`warning` ambiguo**: `#dc3545` (rojo) en `Table.css` vs `#ff9933` (naranja) en `.nutrition-table`. Mismo nombre semántico, dos significados.
6. **`Table` declara tipo `danger` sin estilo** — `tr.danger` no pinta nada en `Table.css`.
7. **Fuentes**: `Anonymous Pro` referenciada pero no importada; Cooper solo existe en peso Black pero se declara `font-weight: 700` (vale, pero documenta que Cooper es one-weight).

## Bajo

8. **Hover amarillo inconsistente**: `#f5c94d` (LinkButton) vs `#f5c846` (Google sign-in).
9. **Radios 4px vs 5px** conviviendo (`proteins-list`/`generate-btn` vs el resto).
10. **Breakpoints de dos familias**: 576/992/1200 vs 480/600/768/1024.
11. **`.generate-btn` con sintaxis legacy** (`filter: dropshadow`, `-webkit-box-shadow`). Parcial: el typo `-3pxpx` quedó corregido al tokenizar; la sintaxis legacy sigue.
12. **Sin `prefers-reduced-motion`** pese a animaciones infinitas (gradiente 10s, rotate, pulse).
13. **`slideIn` definido en Home.css sin uso aparente.**
14. ~~**`--main-text-color-rgb` nunca definido**~~ **Resuelto**: definido como `36, 36, 36` en tokens.css; el focus ring de `.sort-select` ya pinta.
