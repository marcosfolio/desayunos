# LoginComponent — cuándo usarlo

Bloque de autenticación completo: botón de Google, estado de carga, error, avatar con dropdown y sign-out.

## Cuándo sí

- Punto único de login, hoy dentro de `HeaderMenu`.

## Cuándo no

- No es reusable como "card de auth" suelta: acopla Firebase/auth y posicionamiento en header.

## Estados

- logged-out → `google-signin-button` amarillo · loading → `.loading` · error → `error-message` rojo · logged-in → `profile-image` + `dropdown-menu` (z-index 1000).

## Notas

- `.auth-section` está definida también en `Home.css` con los mismos valores — estilos duplicados.
