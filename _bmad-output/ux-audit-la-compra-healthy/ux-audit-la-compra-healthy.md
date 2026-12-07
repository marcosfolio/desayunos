---
title: "UX Audit — La Compra Healthy"
template: ux-audit
label: "UX Audit"
version: 1.0.0
status: final
created: "2026-12-03"
updated: "2026-12-03"
mode: step-by-step
sources:
  - ../brief-la-compra-healthy/brief-la-compra-healthy.md
  - ../prd-la-compra-healthy/prd-la-compra-healthy.md
  - ../../src/App.tsx
  - ../../src/views/Home/Home.tsx
  - ../../src/views/MenuComposer/MenuComposer.tsx
  - ../../src/views/Shopping/Shopping.tsx
  - ../../src/views/FoodAndPortions/FoodAndPortions.tsx
  - ../../src/views/UploadProduct/UploadProduct.tsx
  - ../../src/components/HeaderMenu/HeaderMenu.tsx
  - ../../src/assets/styles/tokens.css
  - ../../design-system/system/gaps.md
  - ../../design-system/system/principles.md
---

# UX Audit — La Compra Healthy

## Table of Contents

- [Executive scorecard](#executive-scorecard)
- [Audit scope and baseline](#audit-scope-and-baseline)
- [Usability and task clarity](#usability-and-task-clarity)
- [Visual hierarchy and craft](#visual-hierarchy-and-craft)
- [State and edge coverage](#state-and-edge-coverage)
- [Accessibility and keyboard](#accessibility-and-keyboard)
- [Responsive and consistency](#responsive-and-consistency)
- [Remediation backlog](#remediation-backlog)

## Executive scorecard

**Veredicto: Friction.** Vista a vista la app es usable y tiene identidad propia, pero con la lente del PRD: la promesa central (compra semanal → menús) no existe en la UI, el único flujo de escritura termina en pantalla en blanco, y el dato estrella (calorías del día) está mal calculado. Todo lo grave son fixes acotados, no rediseños.

| Dimensión | Score | En una línea |
| --- | --- | --- |
| Usabilidad y claridad de tarea | Friction | Journey partido en dos vistas sin conexión; faltan merienda y total correcto |
| Jerarquía visual y craft | Adequate | Identidad real y consistente; deriva por duplicación y semáforo roto |
| Estados y edge cases | Friction | Success path roto (`/shop`); sin empty states; errores desnudos |
| Accesibilidad y teclado | Friction | Foco invisible; `lang` erróneo; ARIA ausente en interactivos |
| Responsive | Friction | Grids aguantan; header sin estrategia móvil |
| Consistencia | Friction | Duplicados divergiendo; mezcla EN/ES; dos familias de breakpoints |

**Top 3 bloqueantes:**
1. `navigate('/shop')` → pantalla en blanco tras subir producto (FIX-1).
2. Total nutricional del día omite el almuerzo + falta la merienda (FIX-2).
3. El journey compra→menú del PRD no existe en UI (FIX-5).

**Primer slice a construir:** FIX-1 + FIX-2 juntos — dos bugs de datos/rutas pequeños que restauran la confianza en los números y cierran el único flujo de escritura. Después FIX-3 + FIX-4 (feedback y estados), y en paralelo la decisión UX de FIX-5 para preparar E02/E03.

## Audit scope and baseline

**Encuadre (confirmado con el creador):** sin usuarios reales todavía — el creador juzga (PRD, OKRs). Accesibilidad auditada con criterio de sentido común, no conformidad WCAG formal. La vara de medir es el journey del PRD **UJ-1**: entrar a sacar ideas → recibir propuesta de compra semanal → checklist/enlaces → menús diarios con raciones y calorías, marcando lo no comprado (INV-2).

**Superficies inspeccionadas** (código real, sin screenshots; no hay `imports/`):

| Ruta | Vista | Piezas clave | Fuente de datos |
| --- | --- | --- | --- |
| `/` | `Home.tsx` | Hero + `MenuGenerator` (frase aleatoria) + `Carousel` de 30 productos | `src/data/products.ts` (local) |
| `/shopping` | `Shopping.tsx` | Filtros por tipo, orden por kcal, `product-card` + `Table` nutricional + enlaces Mercadona/Amazon | local |
| `/menu-composer` | `MenuComposer.tsx` | Selector de objetivo (perder/energía) + 4 secciones de comida con generador aleatorio, raciones y tablas | local |
| `/food-and-portions` | `FoodAndPortions.tsx` | 3 tablas (proteínas/carbos/vegetales) con ración | Firestore `products` |
| `/upload-product` | `UploadProduct.tsx` | Formulario drag&drop → Storage + Firestore; `ProtectedRoute` | Firestore/Storage |
| Global | `HeaderMenu.tsx` + `LoginComponent.tsx` | Nav (`NavLink`), login Google con dropdown | Firebase Auth |

**Baseline de diseño:** `design-system/` extraído del CSS real el 2026-12-01 — 87 tokens en `src/assets/styles/tokens.css`, `system/principles.md` (superficie clara, borde 2px oscuro en interactivos, paleta de nutrientes semántica, desktop-down) y `system/gaps.md` (deuda ya catalogada: `product-card` duplicado, dos carruseles, `warning` ambiguo, sin `prefers-reduced-motion`…).

**Brecha de journey respecto al PRD (contexto de toda la auditoría):** el flujo UJ-1 no existe como tal — hoy el usuario navega a un catálogo (`/shopping`) y a un generador de menús aleatorio (`/menu-composer`) sin conexión entre compra y menús. No hay propuesta de compra semanal (E02), ni menús *desde* la compra (E03), ni badge "habría que comprarlo" (INV-2). El audit puntúa la UX actual **y** señala dónde la experiencia actual aleja del modelo del PRD.

**Tarea primaria evaluada:** descubrir qué comprar esta semana y convertirlo en comidas diarias con raciones y calorías entendibles.

## Usability and task clarity

**Score: Friction** — los flujos individuales funcionan, pero la tarea principal (idea → compra → menú) no se puede completar, y hay errores de contenido que minan la confianza.

| # | Hallazgo | Evidencia | Impacto |
| --- | --- | --- | --- |
| U1 | **El journey UJ-1 está partido en dos vistas sin conexión.** `/shopping` es un catálogo navegable y `/menu-composer` genera menús del catálogo entero; nada materializa la "compra semanal" ni lleva de una vista a la otra. | `Shopping.tsx`, `MenuComposer.tsx` | Alto — la propuesta de valor del PRD no existe en UI |
| U2 | **Cuatro comidas, no cinco: falta la merienda.** El composer muestra Desayuno/Almuerzo/Comida/Cena. *Decisión del creador:* "almuerzo" = snack de media mañana (intencionado); la que falta es la merienda (snack de media tarde) que el PRD sí lista — y el catálogo ya trae `typeOfMeal: 'merienda'` en los productos, así que solo falta renderizarla. Riesgo residual menor: para parte del público español "almuerzo" se lee como la comida del mediodía. | `MenuComposer.tsx:443-504`, `data/products.ts` | Alto — la estructura no cubre las 5 comidas del PRD |
| U3 | **El "Total del día" miente:** `calculateTotalDayNutrition()` suma solo desayuno+comida+cena; omite el almuerzo/snack. Las calorías del día quedan subestimadas respecto a lo que la propia página propone. | `MenuComposer.tsx:305-319` | Alto — dato clave incorrecto |
| U4 | **El `MenuGenerator` de Home: pieza de identidad, promesa ambigua.** *Decisión del creador: se queda* — es elemento de marca. Fricción residual: su título "Genera tu menú" promete un menú y entrega una frase aleatoria; con un ajuste de copy queda claro que es el juguete de la casa y no el compositor real. | `MenuGenerator.tsx`, `Home.tsx:31` | Bajo — solo ajuste de expectativa |
| U5 | **Selector de objetivo (perder/energía).** *Decisión del creador: se queda* — la funcionalidad ya existe y el PRD debería actualizarse para reflejarla (objetivos calóricos diferidos parcialmente implementados). Fricción residual: cambiar de objetivo regenera las 4 comidas sin aviso (`useEffect [goal]`) y el hero de Home ("Pierde peso y gana energía") debería revisarse cuando el PRD se actualice. | `MenuComposer.tsx:28,37-43`, `Home.tsx:29` | Bajo — solo queda la pérdida silenciosa de menús |
| U6 | **Nav que no anticipa el destino:** "¿Cómo comer?" lleva a una página titulada "Food & Portions" en inglés. | `menuItems.ts:18-22`, `FoodAndPortions.tsx:87` | Medio |
| U7 | **Raciones opacas e inconsistentes.** Multiplicadores fijos (0.2/1/2.4/1.8…) sobre valores por 100g; los gramos mostrados cuadran con el multiplicador en carbs/proteína, pero la verdura lleva ×1.8 sin gramos declarados — el usuario no puede verificar qué ración se está contando (el brief exige calcular por ración consumida). | `MenuComposer.tsx:225-319,404-411` | Medio |
| U8 | **Enlaces a supermercado posiblemente muertos**, hardcodeados en el catálogo local (el propio PRD lo reconoce: "pueden estar caducados"). | `data/products.ts`, `Shopping.tsx:166-172` | Medio — CTA clave sin verificar |

## Visual hierarchy and craft

**Score: Adequate** — hay identidad real y la jerarquía por vista es clara (título → controles → grid → resumen); los defectos son deriva entre copias y una segunda voz visual que compite con el producto.

Lo que funciona: la seña de identidad es consistente — interactivos con borde 2px oscuro (`FilterButton`, `sort-select`, `LinkButton`), Cooper confinado a titulares, paleta de nutrientes semántica en `product-tag`, una sola sombra base (`--elevation-1`). 87 tokens consumidos por todo el CSS.

| # | Hallazgo | Evidencia | Impacto |
| --- | --- | --- | --- |
| V1 | **`product-card` duplicado y ya divergiendo.** ~120 líneas copiadas entre las dos vistas; ya difieren (padding `20px` vs `1rem`, `min-height: 350px` + `space-between` vs `justify-content: center`). El patrón más usado del producto no existe como componente. | `Shopping.css:26-49`, `MenuComposer.css:64-97` | Medio — deriva garantizada |
| V2 | **`tr.warning`/`tr.danger` significan cosas distintas según la vista.** En `Table.css` warning pinta rojo (`--color-danger`) y `tr.danger` **no pinta nada**; en `Shopping.css` warning es naranja y danger sí pinta. Resultado: en `/shopping` el semáforo nutricional funciona, pero en `/menu-composer` los azúcares/grasas >5g (danger) se ven como una fila normal — el feedback desaparece justo en la vista donde más importa. | `Table.css:42-48`, `Shopping.css:123-133`, `MenuComposer.css` (sin reglas `tr.*`) | Alto — feedback roto por deriva |
| V3 | **El `MenuGenerator` es la voz lúdica de la casa.** *Decisión del creador: se queda* como pieza de identidad. Su estilo (gradiente animado, botón 3D Passion One) es deliberadamente distinto; vigilar solo que el CTA real del hero no quede eclipsado en el primer viewport. | `MenuGenerator.css:14-104`, `Home.tsx:39-41` | Bajo |
| V4 | **La marca nunca está quieta.** Logo + título del header ciclan color cada 10s (incluido rojo `--color-danger-strong`) en un header sticky — movimiento perpetuo y color de marca inestable. | `HeaderMenu.css:92-123` | Bajo-medio |
| V5 | **CSS muerto y legacy.** `.carousel-*` de Home.css en gran parte huérfano (el componente usa `carousel-viewport/track/group`), `slideIn` sin uso, `.proteins-list` y `.container` en MenuGenerator.css sin objetivo vivo, `filter: dropshadow` y `-webkit-box-shadow` legacy, Anonymous Pro referenciada sin importar. | `Home.css:120-239`, `MenuGenerator.css:80,171-191`, gaps.md | Bajo — deuda catalogada |
| V6 | **Inconsistencias de detalle ya catalogadas:** hover amarillo `#f5c94d` vs `#f5c846`, radios 4/5px, dos familias de breakpoints, espaciado en literales pese a la escala `--space-*`. | `design-system/system/gaps.md` | Bajo |

## State and edge coverage

**Score: Friction** — los estados felices existen, pero el camino de éxito de la única escritura está roto, los errores se muestran desnudos y no hay estado vacío en ninguna superficie.

| Superficie | Cold load | Empty | Loading | Error | Success | Offline / permiso |
| --- | --- | --- | --- | --- | --- | --- |
| Home | instantáneo (datos locales) | carrusel vacío silencioso si `items=[]` | n/a | n/a | n/a | n/a |
| Shopping | instantáneo | **grid en blanco sin mensaje** si el filtro no devuelve nada | n/a | n/a | n/a | n/a |
| MenuComposer | instantáneo | si falta una categoría, el menú **pierde ítems sin avisar** (`.filter(Boolean)`) | animación `generating` ok | n/a | n/a | n/a |
| FoodAndPortions | fetch a Firestore | 3 tablas con cabecera y **nada dentro**, sin mensaje | `<div>Loading...</div>` **sin estilar** | `<div>{error}</div>` **sin estilar** y en inglés; `item.grams` no está en el tipo → probable "undefinedg" | n/a | sin manejo offline |
| UploadProduct | formulario | — | `disabled` + "Subiendo..." | validación de imagen y error estilado ok | **`navigate('/shop')` → ruta inexistente: pantalla en blanco tras subir** | n/a |
| ProtectedRoute / Login | — | — | `<div>Loading...</div>` bare en route guard; `.loading` estilado en login | `.error-message` estilado | dropdown sin cerrar al click fuera ni Escape | redirect silencioso a `/` |

Notas:
- El bug de `/shop` es el hallazgo más grave de toda la auditoría: el único flujo de escritura del producto termina en pantalla en blanco (`UploadProduct.tsx:114`).
- El producto subido **nunca aparece** en Home/Shopping/Composer (leen el catálogo local); solo FoodAndPortions lee Firestore — el usuario no recibe confirmación visible de que su producto existe.
- `typeOfMeal` está marcado como obligatorio (`*`) pero no se valida; se puede enviar vacío.
- `Home.tsx:18` muta el array importado `products` (`array.sort` in-place) — efecto colateral sobre el catálogo compartido.

## Accessibility and keyboard

**Score: Friction** (criterio de sentido común, no WCAG formal) — la base semántica es decente (botones reales, `<table>` real, labels con `htmlFor`), pero el foco de teclado es prácticamente invisible y el idioma del documento está mal declarado.

| # | Hallazgo | Evidencia |
| --- | --- | --- |
| A1 | **Sin foco visible.** Solo dos selects tienen `:focus` y ambos hacen `outline: none`; el resto (nav, botones, LinkButton, tarjetas, checkbox, drag&drop) no muestra foco → un usuario de teclado va a ciegas. | `Shopping.css:220-223`, `SelectInput.css:10-13`; ausencia total en el resto |
| A2 | **`lang="en"` en `index.html`** con todo el contenido en español — lectores de pantalla pronunciarán mal todo. | `public/index.html` |
| A3 | **Tablas que no son tablas:** FoodAndPortions maqueta las tablas de raciones con `div`s (sin `<table>`/`<th>`), mientras Shopping/Composer sí usan `<table>` real vía `Table`. | `FoodAndPortions.tsx:33-49` |
| A4 | **Estado interactivo sin ARIA:** `FilterButton` activo solo visual (`aria-pressed` disponible y gratis), dropdown de perfil sin `aria-expanded` ni cierre por Escape/click fuera, carrusel de divs sin región ni pausa al hover/focus. | `FilterButton.tsx`, `LoginComponent.tsx:103-141`, `Carousel.tsx` |
| A5 | **Significado solo por color/icono:** el `product-tag` comunica el tipo con un círculo de color + icono blanco sobre fondo pastel (contraste icono/fondo pobre); sin texto ni etiqueta. | `Shopping.tsx:145-150`, `MenuComposer.css:87-122` |
| A6 | **Animaciones infinitas sin `prefers-reduced-motion`:** colorChange del logo (10s), rotate, pulse, gradientRotation. | `HeaderMenu.css:94-123`, `MenuComposer.css:139-169`, `MenuGenerator.css:129-141` |
| A7 | **Lo que sí está bien:** imágenes con `alt` real (nombre de producto), formulario de upload con `<label htmlFor>` en todos los campos, botones nativos (`<button>`, `<select>`) que ya son operables por teclado. | `UploadProduct.tsx`, `Table.tsx` |

## Responsive and consistency

**Score: Friction** — los grids aguantan (`auto-fit minmax(300px)` + breakpoints), pero el header no tiene estrategia móvil y la consistencia entre vistas se resiente de la duplicación.

| # | Hallazgo | Evidencia |
| --- | --- | --- |
| R1 | **Header sin estrategia móvil.** Logo en absolute a la izquierda, login en absolute a la derecha y menú centrado: sin media query para el header, en pantallas estrechas logo, login y enlaces se solapan — no hay hamburguesa ni wrap. | `HeaderMenu.css:45-50,82-90` |
| R2 | **Dos familias de breakpoints conviviendo:** 576/992/1200 (Home carrusel) vs 480/600/768/1024 (resto). | `Home.css:65-231`, gaps.md #10 |
| R3 | **Deriva entre vistas por duplicación:** `product-card`, `product-tag`, `meal-tag`, `nutrition-table` copiados en Shopping.css y MenuComposer.css con diferencias ya existentes (ver V1/V2). | `Shopping.css` vs `MenuComposer.css` |
| R4 | **Mezcla de idiomas en producto español:** página "Food & Portions" con "Available Proteins:", "Portion Size", "Loading..." mientras nav y resto van en español; `alt="Preview"` en upload. | `FoodAndPortions.tsx:35-39,76,87`, `UploadProduct.tsx:146` |
| R5 | **Tono de copy inconsistente:** "a comeeeeer" / "Ohhhhhh rico rico" (MenuGenerator) vs. tono neutro del resto; meal-tags en minúsculas en datos vs. capitalizadas en el formulario. | `MenuGenerator.tsx:15,34,67`, `UploadProduct.tsx:196` |
| R6 | **Sistema mayoritariamente tokenizado** (87 custom properties) pero espaciado y algún color quedan en literales — deuda conocida y documentada. | `tokens.css`, gaps.md |

## Remediation backlog

Slices ordenadas por impacto de usuario, acotadas para `bmad-build` o Sofia.

### Critical

- **FIX-1 — El flujo de subida termina en pantalla en blanco.**
  - *Target:* `src/views/UploadProduct/UploadProduct.tsx:114`
  - *Fix:* `navigate('/shop')` → `navigate('/shopping')` + confirmación visible de éxito (mensaje o redirección a la vista donde el producto sea visible). Relacionado: decidir si el producto subido debe aparecer en alguna vista (hoy ninguna lo lee de Firestore salvo FoodAndPortions).
  - *Verification:* tras subir un producto, el usuario aterriza en una ruta existente y ve confirmación.
- **FIX-2 — El "Total del día" omite una comida y falta la merienda.**
  - *Target:* `src/views/MenuComposer/MenuComposer.tsx` (`calculateTotalDayNutrition`, `generateSnackItems`, secciones)
  - *Fix:* incluir `snackMenu` en el total del día; añadir sección **Merienda** reutilizando el patrón existente (el catálogo ya trae `typeOfMeal: 'merienda'`).
  - *Verification:* el total del día = suma de las 5 comidas mostradas; la merienda genera ítems.

### High

- **FIX-3 — Semáforo nutricional inconsistente/invisible en el composer.**
  - *Target:* `src/components/Table/Table.css`, `src/views/Shopping/Shopping.css`, `src/views/MenuComposer/MenuComposer.css`
  - *Fix:* una sola definición de `tr.success/.warning/.danger` (warning = naranja, danger = rojo) en `Table.css`; borrar las reglas divergentes de las vistas.
  - *Verification:* azúcares >5g se ve rojo en Shopping **y** en Composer; warning naranja en ambas.
- **FIX-4 — Sin estados vacíos ni errores estilados.**
  - *Target:* `src/views/Shopping/Shopping.tsx` (grid vacío), `src/views/FoodAndPortions/FoodAndPortions.tsx` (loading/error/empty + `item.grams` no existe en el tipo), `src/App.tsx` (`ProtectedRoute` loading bare)
  - *Fix:* mensajes de estado vacío, loading estilado consistente, errores reutilizando `.error-message` en español.
  - *Verification:* filtro sin resultados muestra aviso; error de Firestore muestra mensaje estilado; tabla sin datos lo dice.
- **FIX-5 — Conectar el journey compra → menú (preparación E02/E03).**
  - *Target:* `Shopping.tsx`, `MenuComposer.tsx`, `HeaderMenu`
  - *Fix:* al menos un CTA cruzado entre catálogo y compositor; anotar en UX el futuro badge "habría que comprarlo" (INV-2) y la propuesta de compra semanal. No es rewrite: es coser el flujo.
  - *Verification:* desde cada vista hay un camino evidente a la otra mitad del journey.

### Medium

- **FIX-6 — Foco de teclado invisible + a11y de sentido común.**
  - *Target:* `src/assets/styles/` + `FilterButton.tsx`, `LoginComponent.tsx`, `Carousel.tsx`, `public/index.html`
  - *Fix:* `:focus-visible` ring global (patrón del `box-shadow` de `.sort-select`), `lang="es"`, `aria-pressed` en filtros, `aria-expanded` + Escape/click-fuera en dropdown, `prefers-reduced-motion` para las 4 animaciones infinitas.
  - *Verification:* Tab por toda la app muestra foco visible en cada interactivo.
- **FIX-7 — Header sin estrategia móvil.**
  - *Target:* `src/components/HeaderMenu/HeaderMenu.css`
  - *Fix:* media query para <768px (wrap del menú o hamburguesa); logo/login dejan de solapar.
  - *Verification:* a 375px el header no colisiona.
- **FIX-8 — `product-card` duplicado divergiendo.**
  - *Target:* `Shopping.css` + `MenuComposer.css` (ya hay ficha en `design-system/components/ProductCard/`)
  - *Fix:* extraer a `src/components/ProductCard/` una sola implementación con variantes.
  - *Verification:* una sola fuente de verdad; ambas vistas renderizan igual.

### Low

- **FIX-9 — Español everywhere:** título y textos de FoodAndPortions ("Food & Portions", "Available X", "Portion Size", "Loading...") al español; `alt="Preview"` → español.
- **FIX-10 — Limpieza de CSS muerto:** `slideIn`, `.carousel-*` huérfano de Home.css, `.proteins-list`/`.container` de MenuGenerator.css, `filter: dropshadow`, doble amarillo de hover, radios 4/5.
- **FIX-11 — Actualizar PRD + copy:** reflejar que el selector de objetivo ya existe (decisión del creador) y revisar el hero "Pierde peso y gana energía"; ajustar el título del `MenuGenerator` para que prometa juego, no menú.
