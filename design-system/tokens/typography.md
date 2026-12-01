# Tipografía

Familias implementadas como tokens en `src/assets/styles/tokens.css`: `--font-ui`, `--font-display` (Cooper), `--font-nav` (Plus Jakarta Sans), `--font-decorative` (Matemasie), `--font-script` (Sacramento), `--font-impact` (Passion One), `--font-mono`, `--font-code`.

## Familias

| Familia | Origen | Rol extraído |
|---|---|---|
| `Cooper` (CooperBlack-Std) | Local `@font-face` en `global.css` (woff/woff2/otf en `src/assets/fonts/`) | Display: títulos de vista y de sección (`welcome-title`, h1/h2 de secciones, `food-and-portions-title`) |
| `Plus Jakarta Sans` | Google Fonts (400/500/600) | UI de navegación (`header-menu`) |
| `Matemasie` | Google Fonts | Título decorativo de `MenuGenerator` con gradiente animado |
| `Sacramento` | Google Fonts | Frase cursiva `phrase-display` (MenuGenerator) |
| `Passion One` | Google Fonts (400/700/900) | Texto del `generate-btn` |
| `Anonymous Pro` | Referenciada en `.text-words` | ⚠️ No está importada en `index.html` — hoy cae al fallback monospace |
| System stack (`-apple-system`, Segoe UI, Roboto…) | `body` en `global.css` | Texto de UI por defecto en toda la app |
| `source-code-pro, Menlo, Monaco…` | `code` en `global.css` | Monoespaciada |

## Escala extraída (px ↔ rem, base 16)

| Uso | Tamaño | Peso | Line-height | Familia |
|---|---|---|---|---|
| Título hero (desktop) | 70px | 700 | 75px | Cooper |
| Título hero (≤1024px) | 40px | 700 | 45px | Cooper |
| Título hero (≤480px) | 30px | 700 | 30px | Cooper |
| Títulos de vista (h1/h2) | 2rem (32px) / 1.8rem | 400 (Cooper = Black) | — | Cooper |
| Título decorativo | 2.5rem (40px) | 700 | — | Matemasie |
| Frase decorativa | 2rem | 400 | — | Sacramento |
| Botón display | 36px | 400 | — | Passion One |
| Texto generado | 4rem | — | — | system |
| Subtítulo hero | 18px | 500 | 30px | system |
| Cuerpo / controles | 1rem (16px) | 400–600 | — | system |
| Texto secundario | 0.9rem / 0.875rem (14px) | 400–500 | — | system |
| Micro (tags, tabla móvil) | 0.8rem (~13px) | 400–600 | — | system |

## Pesos usados

400 (regular), 500 (medium, subtítulos y `Button`), 600 (semibold, nav/filtros/th), 700 (bold, títulos y `LinkButton`).

## Reglas extraídas

- Cooper = solo titulares. Nunca en cuerpo, botones estándar ni tablas.
- Las fuentes decorativas (Matemasie, Sacramento, Passion One) viven solo en `MenuGenerator`; no promoverlas a otras vistas sin decisión explícita.
- Mezcla de unidades px y rem sin criterio consistente (títulos en px, cuerpo en rem). Al formalizar: rem para todo excepto bordes.
