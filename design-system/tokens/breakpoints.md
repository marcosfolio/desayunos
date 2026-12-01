# Breakpoints

Inventario real de `@media (max-width: …)` en el CSS.

| Valor | Dónde | Qué cambia |
|---|---|---|
| `400px` | MenuGenerator | `generated-words` 2.5rem |
| `480px` | Home | Hero 30px, padding 0.5rem |
| `576px` | Home | Carousel 1 item, imagen 150px |
| `600px` | MenuGenerator | Container compacto, generate-btn 24px |
| `768px` | Home, FilterButton, Shopping, Table | Carousel 1 item / max 400px, filtros compactos, tabla 0.8rem |
| `992px` | Home | Carousel 2 items |
| `1024px` | Home | Layout hero a columna, título 40px |
| `1200px` | Home | Carousel 3 items |

## Regla extraída y gap

- El patrón dominante es max-width (mobile-first no aplica; el diseño es desktop-down).
- ⚠️ Mezcla de familias: `576/992/1200` huelen a grid tipo Bootstrap; `480/600/768/1024` son ad-hoc. No hay breakpoints a los 768 px para la mayoría de vistas salvo Home.
- Propuesta al formalizar: `sm: 480 · md: 768 · lg: 1024 · xl: 1200` y migrar `576/992` al más cercano.
