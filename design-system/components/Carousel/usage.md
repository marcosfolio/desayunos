# Carousel — cuándo usarlo

Carrusel con autoplay que agrupa `itemsPerView` tarjetas por página y rota solo.

## Cuándo sí

- Escaparate de productos en Home (uso actual).

## Cuándo no

- Si necesitas flechas/controles manuales: este componente no los tiene; la vista Home implementa `.carousel-button` por CSS aparte.
- Contenido que el usuario deba leer con calma: el autoplay cada 2s no se puede pausar ni desactivar por props.

## Notas

- ⚠️ Coexisten dos implementaciones: este componente (radius 12px, sombra 10px) y el carrusel por CSS de `Home.css` (radius 8px, flechas, breakpoints). Decidir cuál es el patrón antes de reutilizar.
