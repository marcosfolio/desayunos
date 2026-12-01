# Design System — La Compra Healthy

Ficha legible por agentes y humanos de las decisiones visuales del proyecto.
El código de verdad vive en `src/components/` y `src/views/`; aquí solo está la documentación que lo describe.

> Extraído del CSS real el 2026-12-01. **Implementado**: los tokens viven en `src/assets/styles/tokens.css` (87 custom properties) y todo el CSS los consume. Deuda restante en `system/gaps.md`.

## Estructura

```
design-system/
├── tokens/          Valores y decisiones visuales (colors, typography, spacing,
│                    radius, elevation, motion, breakpoints, z-index)
├── components/      Una carpeta por componente: metadata.json (datos:
│                    paths, props, estados, tokens) + usage.md (cuándo sí,
│                    cuándo no — no es código)
├── relationships/   Cómo se relacionan: component-map (quién usa a quién)
│                    y figma-mapping (tabla Figma ↔ código, hoy vacía)
└── system/          Principios globales (principles.md) y deuda detectada
                     (gaps.md)
```

## Cómo usarlo

- **Antes de maquetar**: consulta `tokens/` para los valores y `components/<X>/usage.md` para decidir qué pieza encaja.
- **Antes de crear un componente nuevo**: mira `relationships/component-map.md` y `system/principles.md` (regla: se promueve cuando lo usan 2+ vistas).
- **Los tokens de `tokens/` existen en `src/assets/styles/tokens.css`** — usa `var(--…)` en código nuevo en vez de valores literales. Espaciado: la escala `--space-*` está disponible pero el CSS actual aún usa literales.

## Convenciones

- Valores extraídos = verbatim del CSS. Propuestas = marcadas explícitamente como "propuesto".
- Tier: `atom` (botón, input…), `molecule` (compuestos), `organism` (pieza de vista), `css-pattern-only` (patrón sin componente React).
