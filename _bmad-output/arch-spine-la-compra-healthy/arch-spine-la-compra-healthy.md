---
title: "La Compra Healthy: arquitectura de la iniciativa"
template: arch-spine
label: "Architecture Spine"
version: 1.0.0
status: final
created: "2026-12-07"
updated: "2026-12-07"
view: offer
mode: freeform
sources:
  - ../prd-la-compra-healthy/prd-la-compra-healthy.md
  - ../brief-la-compra-healthy/brief-la-compra-healthy.md
  - ../../README.md
  - ../../src/App.tsx
  - ../../src/config/firebase.ts
  - ../../src/context/AuthContext.tsx
  - ../../src/data/products.ts
  - ../../src/views/MenuComposer/MenuComposer.tsx
  - ../../src/views/FoodAndPortions/FoodAndPortions.tsx
  - ../../src/views/UploadProduct/UploadProduct.tsx
---

# La Compra Healthy: arquitectura de la iniciativa

## Table of Contents

- [Context and inherited invariants](#context-and-inherited-invariants) — PRD, OKR, INV, código actual
- [Coupling radar](#coupling-radar) — enlaces, catálogo compartido
- [Design paradigm and boundaries](#design-paradigm-and-boundaries) — capas, dueño de Producto
- [Invariants and decisions](#invariants-and-decisions) — AD-1…AD-10
- [Consistency conventions](#consistency-conventions) — nombres, unidades, errores
- [Stack](#stack) — versiones
- [Structural seed and operations](#structural-seed-and-operations) — despliegue, scraper, ERD
- [Contract index](#contract-index) — esquema de Producto
- [Capability map](#capability-map) — E01–E03
- [Explicitly deferred decisions](#explicitly-deferred-decisions)
- [Open questions](#open-questions)

## Context and inherited invariants

- Fuente: [PRD](../prd-la-compra-healthy/prd-la-compra-healthy.md) (sin ticket de iniciativa ni `arch-enterprise` padre).
- OKR que debe aguantar la arquitectura:
  - **Compra completa (OKR-1):** Passable 5 días × 5 comidas sin huecos; Good 7 × 5 con cantidades.
  - **Menús que varían (OKR-2):** Passable todos los días con menú completo; Good sin repetir combinación principal en la semana.
  - **Cobertura nutricional (OKR-3):** Passable ≥80 % de productos con nutrición y ración; Good ≥95 %.
- Invariantes heredados: **acceso sin login (INV-1)**, **marcar lo no comprado (INV-2)**, **catálogo fresco semanal (INV-3)**.
- Nombres compartidos: **Producto**, **Lista de compra semanal**, **Menú diario**.
- Stakes: uso personal; juzga el creador.
- Convenciones ratificadas del código:
  - SPA React + TypeScript (CRA), rutas en `src/App.tsx`, vistas en `src/views/<Vista>/`, componentes en `src/components/<Componente>/` con CSS al lado.
  - Firebase como único backend (Auth Google, Firestore, Storage).
  - Nutrición por 100 g con claves en español (`energia`, `grasas`, `grasasSaturadas`, `grasasInsaturadas`, `hidratosCarbono`, `azucares`, `proteinas`).
  - Comidas: `desayuno | almuerzo | comida | merienda | cena`.

## Coupling radar

| Señal | Origen | Toca a |
| --- | --- | --- |
| Los enlaces a producto deben salir del scraping, no a mano | PRD E01 "Saved for this epic" | E01 (produce), E02 (consume en checklist/enlaces) |
| Un único catálogo de Producto alimenta compra y menús | PRD UJ-2 | E01, E02, E03 |
| Ración consumida, no solo valores por 100 g | Brief, Solution | E01 (dato), E03 (cálculo) |

## Design paradigm and boundaries

SPA sin backend propio + un job de ingesta fuera del navegador; la lógica de dominio como funciones puras en `src/domain/`.

```mermaid
flowchart LR
  Scraper["Job de ingesta (E01)"] -->|escribe| FS[("Firestore: products")]
  FS -->|lee| Catalog["src/catalog (repositorio)"]
  Catalog --> Domain["src/domain (puro: compra, menús, nutrición)"]
  Domain --> Views["src/views"]
  Catalog --> Views
```

- Las vistas dependen del dominio y del repositorio de catálogo; el dominio no importa React ni Firebase.
- Dueño de Producto: el job de ingesta. La app solo lee.

## Invariants and decisions

### AD-1 — Firestore es el único registro de Producto
- **Binds:** all
- **Prevents:** que compra y menús usen catálogos distintos (hoy `products.ts` frente a Firestore).
- **Rule:** toda vista lee Producto a través de un único módulo de catálogo respaldado por Firestore; `src/data/products.ts` queda solo como semilla de carga.
- **Why:** INV-3 exige refresco semanal sin redesplegar.

### AD-2 — Lógica de dominio pura y testeable
- **Binds:** E02, E03
- **Prevents:** cálculo nutricional y selección duplicados por vista (hoy en `MenuComposer.tsx`).
- **Rule:** generación de compra, generación de menú y cálculo de nutrición viven en `src/domain/` como funciones puras con la aleatoriedad inyectada (semilla).
- **Why:** OKR-2 exige comprobar variedad entre días de forma reproducible.

### AD-3 — Ingesta en GitHub Action programada
- **Binds:** E01
- **Prevents:** scraping desde el cliente (CORS, sin programación) y depender del plan Blaze.
- **Rule:** un workflow de GitHub Actions con `schedule` semanal (y `workflow_dispatch` manual) ejecuta el scraper en Node y escribe en Firestore con `firebase-admin`; la cuenta de servicio vive solo en GitHub Secrets.
- **Why:** gratis y sin infraestructura que mantener; cumple INV-3.

### AD-4 — Id de Producto estable y upsert
- **Binds:** E01, E02, E03
- **Prevents:** duplicados en cada refresco y referencias rotas en listas guardadas.
- **Rule:** el id del documento es `mercadona-<id del producto en Mercadona>`; la ingesta hace upsert por id. Un producto que desaparece se marca `disponible: false`, nunca se borra.
- **Why:** las listas y menús en localStorage (AD-6) guardan ids.

### AD-5 — Correcciones manuales separadas del dato scrapeado
- **Binds:** E01, `/upload-product`
- **Prevents:** que el refresco semanal pise lo corregido a mano.
- **Rule:** la ingesta solo escribe el bloque `scraped`; `/upload-product` solo escribe el bloque `override`. El catálogo de la app resuelve cada campo como `override ?? scraped`. Los productos creados a mano llevan id `manual-<uuid>` y solo `override`.

### AD-6 — Estado del usuario en localStorage
- **Binds:** E02, E03
- **Prevents:** exigir login (INV-1) y crear datos de usuario en Firestore.
- **Rule:** lista de compra semanal y menús se guardan en localStorage bajo claves versionadas (`lch:v1:compra`, `lch:v1:menus`) como ids de Producto + cantidades en gramos; nunca copias del producto. Un cambio de forma sube la versión y descarta el valor anterior.
- **Why:** un solo usuario y un dispositivo en v1; si un id deja de estar `disponible`, se trata como no comprado (INV-2).

### AD-7 — Escritura de catálogo restringida
- **Binds:** E01, `/upload-product`
- **Prevents:** que cualquier cuenta de Google escriba productos (hoy solo lo impide el cliente).
- **Rule:** `firestore.rules` y `storage.rules` se versionan en el repo: lectura pública de `products`; escritura solo para una lista de uids admin. La Action usa Admin SDK (no pasa por reglas).

### AD-8 — Catálogo acotado a categorías útiles
- **Binds:** E01, E02, E03
- **Prevents:** agotar las 50.000 lecturas diarias del plan gratuito leyendo miles de productos por visita.
- **Rule:** la ingesta solo trae una lista blanca de categorías de Mercadona (frescos, lácteos, proteínas, cereales y similares; la lista exacta la fija E01), del orden de cientos de productos. La app lee el catálogo con la caché persistente de Firestore activada.
- **Why:** basta para OKR-1 y OKR-3; publicar un `catalog.json` desde la Action queda como salida si el catálogo crece.

### AD-9 — App estática en Dinahosting
- **Binds:** all
- **Prevents:** rutas rotas al recargar y login de Google bloqueado en producción.
- **Rule:** se despliega el resultado de `npm run build` como estáticos en Dinahosting, con un `.htaccess` que reescribe toda ruta desconocida a `index.html` (la app usa `BrowserRouter`). El dominio de producción se añade a los dominios autorizados de Firebase Auth.

### AD-10 — Fruta y verdura como alimento genérico
- **Binds:** E01, E02, E03
- **Prevents:** huecos en menús por fruta y verdura sin etiqueta nutricional y que solo cuente lo comprado en Mercadona.
- **Rule:** fruta y verdura comparten el tipo `vegetable` y son sustituibles entre sí en las comidas que lo permitan. Su nutrición vive en un alimento genérico (`generico-<slug>`, p. ej. `generico-manzana`) cargado desde una tabla curada versionada en el repo. Un producto de Mercadona de fruta o verdura enlaza a su genérico (`genericoId`) y hereda de él la nutrición que le falte. Un genérico puede usarse en compra y menús sin producto de supermercado (mercado, huerta).
- **Why:** la fruta y verdura fresca rara vez trae tabla nutricional y se compra fuera del supermercado.

## Consistency conventions

| Concern | Convention |
| --- | --- |
| Nutrición | Por 100 g, claves en español de `products.ts`; ración en gramos aparte (`racionGramos`) |
| Cálculo | Siempre sobre gramos consumidos: `valor100g × gramos / 100` (brief) |
| Tipo de producto | `protein`, `carbohydrate`, `vegetable` (fruta y verdura, sustituibles; AD-10), `fat`. Toda vista cubre los cuatro (hoy `FoodAndPortions` omite `fat`) |
| Comidas | `desayuno`, `almuerzo`, `comida`, `merienda`, `cena` |
| Ids | `mercadona-<id>`, `manual-<uuid>` o `generico-<slug>` (AD-4, AD-5, AD-10) |
| Fechas | Firestore `Timestamp`; en localStorage ISO 8601 |
| Datos faltantes | campo ausente = `null`, nunca `0`; un producto sin nutrición completa no entra en menús (OKR-3), salvo fruta y verdura que la heredan de su genérico (AD-10) |
| Acceso a Firebase | solo desde `src/catalog/` y `src/context/`; las vistas no importan `firebase/*` |

## Stack

| Name | Version |
| --- | --- |
| React | 18 (instalado) |
| TypeScript | 4.9 (instalado) |
| Firebase JS SDK | 11 (instalado) |
| Node (Action) | LTS vigente, se fija en E01 |
| firebase-admin | se fija en E01 |

## Structural seed and operations

- Despliegue de la app: estáticos en Dinahosting (AD-9); aún no está publicada.
- Ingesta: `.github/workflows/ingest.yml` semanal; un fallo del job no rompe la app, que sigue con el catálogo de la semana anterior.
- Coste: plan gratuito de Firebase (Spark) y minutos gratis de Actions; sin dependencias de pago.
- Verificación tras cada ingesta: el job calcula la cobertura nutricional y falla en rojo si baja del 80 % (OKR-3 Passable).

```text
.github/workflows/ingest.yml
scripts/ingest/          # scraper Node + escritura con firebase-admin
scripts/ingest/genericos # tabla curada de fruta y verdura (AD-10)
firestore.rules
storage.rules
public/.htaccess        # reescritura SPA (AD-9)
src/catalog/             # lectura de Firestore + resolución override ?? scraped
src/domain/              # compra, menús, nutrición (puro)
src/storage/             # localStorage versionado
```

```mermaid
erDiagram
  PRODUCTO ||--o{ ITEM_COMPRA : "aparece en"
  LISTA_COMPRA ||--|{ ITEM_COMPRA : contiene
  MENU_DIARIO ||--|{ COMIDA : tiene
  COMIDA ||--|{ RACION : usa
  PRODUCTO ||--o{ RACION : "se consume en"
  GENERICO ||--o{ PRODUCTO : "da nutrición a"
  GENERICO ||--o{ RACION : "se consume en"
```

## Contract index

| Contract | Status | Owning epic | Canonical path |
| --- | --- | --- | --- |
| Documento Producto (`scraped` / `override`) | por definir | E01 | `arch-epic` de E01 |
| Tabla de genéricos | por definir | E01 | `arch-epic` de E01 |
| Forma de `lch:v1:compra` | por definir | E02 | `arch-epic` de E02 |
| Forma de `lch:v1:menus` | por definir | E03 | `arch-epic` de E03 |

## Capability map

| Epic | Ubicación | Gobernado por |
| --- | --- | --- |
| E01 — Catálogo de supermercados | `scripts/ingest/` + Action + `products` en Firestore | AD-1, AD-3, AD-4, AD-5, AD-7, AD-8, AD-10 |
| E02 — Compra semanal propuesta | `src/domain/` + `src/storage/` + vista nueva | AD-1, AD-2, AD-4, AD-6, AD-10 |
| E03 — Menús diarios desde la compra | `src/domain/` + `src/storage/` + `MenuComposer` | AD-1, AD-2, AD-4, AD-6, AD-10 |
| Corrección manual | `/upload-product` | AD-5, AD-7 |

## Explicitly deferred decisions

| Decisión | Epic | Revisar cuando |
| --- | --- | --- |
| Campos exactos del documento Producto y mapeo desde Mercadona | E01 | al diseñar el scraper |
| Imágenes: URL de Mercadona o copia en Storage | E01 | si las URLs caducan |
| Condiciones de uso, robots y ritmo del scraping (OQ-1 del PRD) | E01 | antes del primer scrape |
| Algoritmo de cantidades de la compra (OQ-3) | E02 | al diseñar la lista |
| Umbrales de azúcar y grasas saturadas (OQ-4) | E03 | antes de llamar "saludable" a un menú |
| Migración de CRA a Vite | — | si CRA bloquea una dependencia |
| Fuente de la tabla de genéricos (p. ej. BEDCA) y qué comidas admiten sustituir fruta por verdura | E01 / E03 | al cargar la tabla / al diseñar el generador |
| Si un genérico no comprado lleva el badge "habría que comprarlo" (INV-2) o uno propio de mercado/huerta | E03 | al diseñar el badge |
| Cómo se sube el build a Dinahosting (FTP manual o Action con SFTP) | — | al primer despliegue |
| `catalog.json` publicado por la Action | E01 | si el catálogo supera unos 1.000 productos o las lecturas se acercan al límite |

## Open questions

- Lista exacta de categorías de Mercadona a ingerir (creador, E01).
