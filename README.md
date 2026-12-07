# La Compra Healthy 🥗🛒

Aplicación web interactiva construida con **React** y **TypeScript** para diseñar menús saludables en segundos, calcular información nutricional diaria y facilitar una compra inteligente de alimentos.

> Nacido originalmente como `desayunos-generator`, el proyecto evolucionó para cubrir la planificación nutricional de todo el día y el catálogo de compra saludable.

## Características principales

- **Generador rápido de menús (`/`):** Combinador aleatorio estilo "ruleta" de proteínas, carbohidratos y frutas, acompañado de un carrusel de productos saludables.
- **Compositor de menús diarios (`/menu-composer`):**
  - Genera propuestas para **Desayuno, Almuerzo, Comida y Cena**.
  - Ajuste dinámico de porciones y alimentos según el objetivo seleccionado: **Perder peso** o **Ganar energía**.
  - Cálculo automático de calorías y tablas nutricionales por comida y del total del día (con indicadores visuales para azúcares y grasas).
- **La Compra Saludable (`/shopping`):**
  - Catálogo de productos con tabla nutricional por cada 100 g.
  - Filtrado por tipo de nutriente (*Proteínas, Vegetales, Carbohidratos, Grasas buenas*) y ordenación por calorías.
  - Enlaces directos de compra a **Mercadona** y **Amazon**.
- **Alimentos y porciones (`/food-and-portions`):** Listado de alimentos y raciones agrupados por macronutriente desde **Firebase Firestore**.
- **Gestión de usuarios y subida de productos (`/upload-product`):**
  - Inicio de sesión con **Google** mediante Firebase Authentication.
  - Ruta protegida con formulario *drag & drop* para subir imágenes a **Firebase Storage** y registrar nuevos productos en **Firestore**.

## Tecnologías utilizadas

- **Frontend:** React 18, TypeScript, React Router v6, CSS3
- **Iconografía y fuentes:** Font Awesome, Google Fonts y tipografías locales
- **Backend / BaaS:** Firebase (Authentication, Cloud Firestore, Cloud Storage, Analytics)
- **Testing:** Jest y React Testing Library (`react-scripts test`)

## Estructura del proyecto

```text
src/
├── assets/             # Imágenes de productos, fuentes y estilos globales
├── components/         # Componentes reutilizables de UI
│   ├── Button/
│   ├── Carousel/
│   ├── FilterButton/
│   ├── HeaderMenu/
│   ├── LinkButton/
│   ├── LoginComponent/
│   ├── MenuGenerator/
│   ├── SelectInput/
│   ├── Switch/
│   └── Table/
├── config/
│   └── firebase.ts     # Configuración e inicialización de Firebase
├── context/
│   └── AuthContext.tsx # Contexto global de autenticación
├── data/
│   └── products.ts     # Catálogo estático de productos e info nutricional
├── helpers/            # Utilidades de navegación y generación de frases/menús
├── hooks/              # Custom hooks (ej. useFetch) y sus tests
├── services/
│   └── userService.ts  # Operaciones de usuarios en Firestore
├── views/              # Vistas principales de la aplicación
│   ├── Home/
│   ├── MenuComposer/
│   ├── Shopping/
│   ├── FoodAndPortions/
│   └── UploadProduct/
├── App.tsx             # Definición de rutas (públicas y protegidas)
└── index.tsx           # Punto de entrada de la aplicación
```

## Instalación y puesta en marcha

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/marcosfolio/desayunos.git
   cd desayunos
   ```

2. **Instalar dependencias:**
   ```bash
   npm install
   ```

3. **Iniciar el servidor de desarrollo:**
   ```bash
   npm start
   ```
   La aplicación estará disponible en `http://localhost:3000`.

## Scripts disponibles

- `npm start` — Inicia la aplicación en modo desarrollo (`http://localhost:3000`).
- `npm test` — Ejecuta la suite de tests interactiva con Jest y React Testing Library.
- `npm run build` — Genera la compilación optimizada para producción en la carpeta `build/`.

## Notas sobre los datos

Actualmente conviven dos fuentes de datos en la aplicación:
- **Catálogo local (`src/data/products.ts`):** Alimenta las vistas de *Inicio*, *Compositor de menús* y *La Compra Saludable*.
- **Firebase (`src/config/firebase.ts`):** Gestiona la autenticación con Google, los perfiles de usuario, la vista de *Alimentos y porciones* y la subida de nuevos productos.

## Licencia

Distribuido bajo la licencia MIT.
