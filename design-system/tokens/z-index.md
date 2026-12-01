# Z-index

Implementadas como `--z-header`, `--z-header-overlay`, `--z-dropdown` en `tokens.css`.

| Capa | Valor | Elemento |
|---|---|---|
| Base | `0` (auto) | Contenido |
| Header sticky | `100` | `.header-menu` |
| Login flotante | `101` | `.login-section` (encima del header) |
| Dropdown | `1000` | `.dropdown-menu` del perfil |

## Regla extraída

Tres niveles bastan hoy: contenido < chrome (header) < overlay (dropdown). No hay modales ni toasts; si aparecen, proponer `2000` para overlay/modal y `3000` para toast, reservando centenas intermedias.
