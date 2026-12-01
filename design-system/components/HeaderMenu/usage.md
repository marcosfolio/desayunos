# HeaderMenu — cuándo usarlo

Barra de navegación sticky única de la app. Sin props: lee `MENU_ITEMS` y el contexto de auth.

## Cuándo sí

- Una sola instancia, montada en `App.tsx` fuera de las rutas.

## Cuándo no

- Navegación interna de una vista (usar `LinkButton` o `FilterButton`).
- No parametrizable: si necesitas otra variante de header, toca ampliar props.

## Notas

- `NavLink` gestiona `.active` (borde + fondo blanco). `login-section` va posicionada absolute con z-index 101.
