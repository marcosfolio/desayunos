---
title: "La Compra Healthy: menús con productos de supermercados españoles"
template: prd
label: "Initiative PRD"
version: 1.4.0
status: final
created: "2026-12-01"
updated: "2026-12-01"
mode: freeform
sources:
  - ../brief-la-compra-healthy/brief-la-compra-healthy.md
  - ../../README.md
---

# La Compra Healthy: menús con productos de supermercados españoles

## Table of Contents

- [Problem and users](#problem-and-users)
- [OKRs](#okrs)
- [Scope and non-goals](#scope-and-non-goals)
- [Invariants](#invariants)
- [Shared nouns and seams](#shared-nouns-and-seams)
- [Journeys](#journeys)
- [Epic map](#epic-map)
- [Deferred decisions and risks](#deferred-decisions-and-risks)
- [Assumptions](#assumptions)

## Problem and users

- Quién lee esto: quienes trocean y construyen la iniciativa; parte del [brief](../brief-la-compra-healthy/brief-la-compra-healthy.md) y de la app existente ([README](../../README.md)).
- Problema y quién lo tiene: personas en España que no saben hacer una compra semanal saludable — les cuesta sacar ideas de qué comprar con lo que ofrecen los supermercados españoles.
- Qué es: una aplicación web que propone la compra semanal con productos concretos de supermercados (con checklist y/o enlaces) y, a partir de ella, genera cada día menús sencillos de cinco comidas con raciones y calorías. Busca ayudar a hacer la compra y mejorar los hábitos alimenticios.
- Por qué ahora: amplía una app existente (generador de menús, compositor, shopping con enlaces a Mercadona y Amazon) cuyo catálogo hoy se alimenta a mano (`src/data/products.ts` + Firestore).
- Non-users: quien busca asesoramiento nutricional individualizado — los menús son orientativos (del brief).

## OKRs

Lo que la entrega debe demostrar: **que se puede comer sano — solo hay que saber qué poner en la cesta.** Lo juzga el creador (juicio propio en v1, sin panel de usuarios).

**O1 — Comer sano es saber qué comprar.**

| OKR | Medida | Hoy | Passable | Good | Excellent | Cómo se mide | Epics |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **OKR-1 — Compra completa** | Cobertura de la semana con productos reales scrapeados de Mercadona | 0 (lista manual) | 5 días × 5 comidas sin huecos | 7 días × 5 comidas con cantidades | cantidades calibradas sin sobrantes grandes | revisión del creador sobre una semana generada | E01, E02 |
| **OKR-2 — Menús que varían** | Variedad y refresco de los menús diarios desde la compra | menú fijo | todos los días generan menú completo | sin repetir la combinación principal en la semana | se refrescan solos con productos nuevos del catálogo | comparar menús generados en días distintos | E03 |
| **OKR-3 — Cobertura nutricional** | % de productos scrapeados con nutrición y ración completas | n/a | ≥80% | ≥95% | ~100% | chequeo del catálogo tras cada scrape | E01 |

*Counter-metric:* OKR-3 mantiene honestos a OKR-1 y OKR-2 — si el scraping trae productos sin nutrición, los menús y calorías pierden sentido.

Nota: tiempo/facilidad de preparación **no** es key result — descartado por el usuario.

## Scope and non-goals

- **In now:** catálogo scrapeado de **Mercadona** (fase inicial, una sola cadena); propuesta de compra semanal con checklist y enlaces reconstruidos; menús diarios de cinco comidas desde la compra, con variedad y refresco por productos nuevos.
- **Later** (con qué los traería de vuelta): varias cadenas de supermercados (cuando Mercadona funcione); objetivos calóricos personalizados, menús para perder peso y orientados al deporte (del brief, "Después"); validación con usuarios reales si se busca lanzamiento.
- **Never:** asesoramiento nutricional individualizado — los menús son orientativos.

Qué cambia en la app existente:

| Se queda | Cambia | Se añade | No debe cambiar |
| --- | --- | --- | --- |
| Vistas Home, MenuComposer, Shopping; Firebase Auth/Firestore | Catálogo: de carga manual (`src/data/products.ts`) a scraping; enlaces a supermercados se reconstruyen y verifican | Pipeline de scraping Mercadona, lista de compra semanal, generación de menús desde la compra | Acceso público a las vistas actuales |

## Invariants

- **INV-1 — Acceso sin login:** en fase inicial, todo es accesible sin autenticación.
- **INV-2 — Marcar lo no comprado:** un menú puede usar productos que no estén en la compra semanal, pero todo producto no cubierto se muestra con un badge — "habría que comprarlo".
- **INV-3 — Catálogo fresco:** el catálogo se refresca semanalmente desde el scraping.

## Shared nouns and seams

| Noun | Qué es | Estados | Record system |
| --- | --- | --- | --- |
| **Producto** | Producto concreto de un supermercado español con datos nutricionales y ración | — | hoy `src/data/products.ts` + Firestore; objetivo: fuente desde webs de supermercados |
| **Lista de compra semanal** | Compra propuesta de la semana con cantidades | propuesta → checklist | lo decide E02 |
| **Menú diario** | Cinco comidas (desayuno, almuerzo, comida, merienda, cena) con raciones y calorías por comida y total del día | ítem cubierto / ítem marcado "habría que comprarlo" | lo decide E03 |

Seams: páginas de supermercados españoles como fuente de productos y nutrición (hoy los enlaces salen a Mercadona y Amazon); Firebase (Auth, Firestore, Storage) ya en uso.

## Journeys

- **UJ-1 — De la idea a la semana:** una persona entra a sacar ideas para una compra semanal saludable → recibe una propuesta de compra con productos concretos de Mercadona (E02) → la usa como checklist o sigue los enlaces al supermercado (E02) → cada día genera sus menús con raciones y calorías (E03), donde lo no cubierto por la compra aparece marcado con badge (INV-2) → los menús van variando y se actualizan con productos nuevos.
- **UJ-2 — El catálogo se refresca solo (sistema):** cada semana el sistema corre el scraping de Mercadona (E01) → actualiza productos y nutrición en el catálogo (INV-3) → los menús y compras siguientes ya pueden usar los productos nuevos (E02, E03).

## Epic map

**Primer épico: E01** — sin catálogo scrapeado no hay compra ni menús, y concentra el mayor riesgo técnico (legalidad, parsing, cobertura de datos).

### E01 — Catálogo de supermercados
Obtiene productos y datos nutricionales mediante **scraping** de las páginas de los supermercados españoles (no hay API) y mantiene el catálogo actualizado sin carga manual. Fase inicial: **solo Mercadona**.

`Saved for this epic:` los enlaces actuales a Mercadona y Amazon pueden estar caducados — hay que reconstruirlos y verificar que siguen vigentes; los enlaces a producto deberían salir del propio scraping.
### E02 — Compra semanal propuesta
Propone la compra de la semana con cantidades; se entrega como checklist y/o enlaces al supermercado.
### E03 — Menús diarios desde la compra
Genera cada día las cinco comidas a partir de la compra, con raciones y calorías, marcando con badge lo que habría que comprar (INV-2), variando el menú y refrescándolo con productos nuevos.

## Deferred decisions and risks

| OQ | Decisión pendiente | Quién la resuelve | Cuándo se necesita |
| --- | --- | --- | --- |
| **OQ-1 — Scraping por cadena** | *Mecanismo decidido:* scraping (no hay API). Abierto: condiciones de uso/robots, frecuencia y tratamiento de valores faltantes | E01 | Antes de scrapear cada cadena |
| **OQ-3 — Cantidades de la compra** | Cómo estimar cantidades antes de concretar los menús y gestionar sobrantes/faltantes | E02 | Al diseñar la lista semanal |
| **OQ-4 — Umbrales nutricionales** | Criterios aplicables a azúcar y grasas saturadas y cómo validar el conjunto del menú | E03 | Antes de recomendar menús como saludables |
| **OQ-5 — Medida del piloto** | Cómo medir utilidad y abandono con usuarios — en v1 juzga el creador | Creador | Solo si se busca lanzamiento |

*Decidido aquí:* fuente = scraping (OQ-1); una sola cadena en fase inicial = Mercadona (OQ-2).

- **Riesgo — Demanda no demostrada:** la necesidad solo está confirmada en el caso del creador (del brief); mitigado por el alcance pequeño de la fase inicial.

## Assumptions

- "Comer sano" en la lista de fuera-de-scope se interpretó como **planes o dietas de alimentación personalizados**, no la propuesta de compra en sí (ver Scope and non-goals). Sin confirmar — pendiente del creador.
