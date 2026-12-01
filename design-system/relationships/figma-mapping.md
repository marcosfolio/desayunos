# Mapping Figma ↔ código

**Estado: no hay Figma conectado.** Esta tabla queda como punto de partida; cada `metadata.json` de componente tiene un campo `figma` a rellenar con el link/node-id cuando exista.

## Formato sugerido por componente

| Componente | code path | figma (node / component key) | sync |
|---|---|---|---|
| Button | `src/components/Button/Button.tsx` | — | pendiente |
| LinkButton | `src/components/LinkButton/LinkButton.tsx` | — | pendiente |
| FilterButton | `src/components/FilterButton/FilterButton.tsx` | — | pendiente |
| SelectInput | `src/components/SelectInput/SelectInput.tsx` | — | pendiente |
| Switch | `src/components/Switch/Switch.tsx` | — | pendiente |
| Table | `src/components/Table/Table.tsx` | — | pendiente |
| Carousel | `src/components/Carousel/Carousel.tsx` | — | pendiente |
| HeaderMenu | `src/components/HeaderMenu/HeaderMenu.tsx` | — | pendiente |
| LoginComponent | `src/components/LoginComponent/LoginComponent.tsx` | — | pendiente |
| MenuGenerator | `src/components/MenuGenerator/MenuGenerator.tsx` | — | pendiente |
| ProductCard | (sin componente — patrón CSS) | — | pendiente |

## Convención propuesta

- `metadata.json → figma`: URL del nodo (`https://figma.com/design/<file>?node-id=…`) o `null`.
- Dirección de la verdad: **el código manda** — Figma es referencia visual hasta que exista un pipeline de tokens.
- Si se adopta Figma MCP / Figma Make, los tokens de `design-system/tokens/` son el contrato a exportar como variables de Figma.
