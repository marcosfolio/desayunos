<!-- bmad:context -->
<!-- Verified 2026-12-01 against f97971fbab235b5aa9570ce2fe0d4a08dd293869. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## La Compra Healthy

Aplicación de planificación de menús y compra saludable en React y TypeScript. Firebase proporciona autenticación, Firestore y almacenamiento; el catálogo de las vistas principales es local. Consulta `README.md` para las funciones y la puesta en marcha.

## Where things are

- Rutas y protección de `/upload-product`: `src/App.tsx`; estado de autenticación: `src/context/AuthContext.tsx`.
- Catálogo local: `src/data/products.ts`; lectura y subida de productos en Firestore: `src/views/FoodAndPortions/FoodAndPortions.tsx` y `src/views/UploadProduct/UploadProduct.tsx`.

## Running and verifying

- Para ejecutar todas las pruebas sin entrar en modo interactivo, usa `CI=true npm test -- --watchAll=false --runInBand`.
- No uses `npm run dev` ni `npm run init-db`: sus scripts apuntan a `src/server.ts` y `src/db/initDb.ts`, que no existen. Para desarrollar el frontend, usa `npm start`.

## Conventions that differ from defaults

- No presupongas que subir un producto a Firestore actualiza el catálogo local: `Home`, `MenuComposer` y `Shopping` leen `src/data/products.ts`; `FoodAndPortions` lee Firestore. Actualiza la fuente que utiliza la vista afectada.

<!-- /bmad:context -->

## Design system

- La documentación de diseño (tokens extraídos del CSS real, fichas de componentes con `metadata.json` + `usage.md`, mapa de relaciones y gaps) vive en `design-system/`. Consulta `design-system/README.md` antes de maquetar; los nombres semánticos marcados como "propuesto" aún no existen como variables CSS.
