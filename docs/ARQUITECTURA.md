# 🏗️ Arquitectura de Corazón de Barro

<div align="center">

[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Stripe](https://img.shields.io/badge/Stripe-Pagos-635BFF?style=flat-square&logo=stripe&logoColor=white)](https://stripe.com)

</div>

Corazón de Barro es una aplicación frontend en React que sigue una separación por capas inspirada en arquitectura limpia: presentación, dominio, infraestructura y configuración. El backend y la pasarela de pagos se consumen a través de un gateway HTTP.

## 🗺️ Flujo general

```mermaid
flowchart LR
    Page["Página (presentation/pages)"] --> Hook["Hook (presentation/hooks)"]
    Hook --> UseCase["Caso de uso (domain/usecases)"]
    UseCase --> Repo["Repositorio / API (infrastructure)"]
    Repo --> Gateway["Gateway Azure API Management"]
    Gateway --> Services["Auth · Product · Cart · Order · Dashboard"]
    Page --> Stripe["Stripe.js"]
```

El flujo de una pantalla es: página → hook → caso de uso → repositorio/API → gateway. Las respuestas del backend se normalizan en los casos de uso y las páginas consumen estado y acciones de los hooks.

## 📂 Capas

```text
src/
├── application/
│   ├── App.jsx              # BrowserRouter y punto de entrada de rutas
│   └── routes/AppRoutes.jsx # Definición de rutas y protecciones por rol
├── config/
│   └── constants/           # Nombres de cookies y constantes de sesión
├── domain/
│   ├── constants/           # Constantes de dominio
│   └── usecases/            # Casos de uso por módulo
│       ├── auth/            # Login y registro
│       ├── cart/            # Carrito y cupones
│       ├── dashboard/       # KPIs, ventas, clientes, pedidos
│       ├── order/           # Pedidos y checkout
│       └── product/         # Productos, filtros e imágenes
├── infrastructure/
│   ├── api/                 # Clientes fetch por servicio
│   └── repositories/        # Adaptadores de sesión, cookies y JWT
└── presentation/
    ├── components/          # Navegación, campos, catálogo y protecciones
    ├── hooks/               # Hooks por dominio
    ├── pages/               # Páginas de la aplicación
    └── MainLayout.jsx       # Layout con navegación
```

| Capa | Responsabilidad |
| --- | --- |
| `application` | Monta el router y agrupa las rutas |
| `domain` | Reglas y casos de uso; no conoce React ni `fetch` |
| `infrastructure` | Llamadas HTTP, cookies, JWT y repositorios |
| `presentation` | Páginas, componentes, hooks de estado y protección de rutas |
| `config` | Constantes de cookies y configuración compartida |

## 🗺️ Rutas

| Ruta | Acceso | Página | Descripción |
| --- | --- | --- | --- |
| `/auth` | Pública | `AuthPage` | Login y registro |
| `/home` | Pública | `HomePage` | Catálogo de productos |
| `/producto/:id` | Pública | `ProductDetailScreen` | Detalle de producto |
| `/cart` | Pública | `CartPage` | Carrito |
| `/checkout` | Pública | `CheckoutPage` | Checkout con Stripe |
| `/my-orders` | Pública | `OrderPage` | Pedidos del usuario |
| `/my-orders/success` | Pública | `CheckoutSuccess` | Confirmación de pago |
| `/my-products` | `ADMIN` | `UserProductsPage` | Productos del administrador |
| `/add-product` | `ADMIN` | `ManageProductPage` | Crear producto |
| `/edit-product/:id` | `ADMIN` | `ManageProductPage` | Editar producto |
| `/dashboard` | `ADMIN` | `DashboardPage` | Panel de métricas |

`ProtectedRoute` valida el rol con `useUserRole` sobre el token guardado en cookies. Si no hay rol o no coincide con `allowedRoles`, redirige a `/unauthorized`. Las rutas desconocidas y `/` redirigen a `/home`.

## 🔐 Autenticación y sesión

- `setAuthCookies` guarda las cookies de sesión tras el login (expiración de 1 día, `secure` y `sameSite: Strict`).
- Los repositorios de `infrastructure/repositories/auth/` leen cookies, decodifican el JWT y obtienen los roles del claim `http://schemas.microsoft.com/ws/2008/06/identity/claims/role`.
- Las peticiones autenticadas envían `Authorization: Bearer <token>` y `Ocp-Apim-Subscription-Key`.
- El registro usa `/register-user` y el login `/login`; las credenciales se validan antes de enviar la petición.

## ⚙️ Configuración y entorno

Vite expone variables con prefijo `VITE_`:

| Variable | Uso |
| --- | --- |
| `VITE_API_URL` | URL base del gateway (Azure API Management) |
| `VITE_SUBSCRIPTION_KEY` | Clave de suscripción enviada en `Ocp-Apim-Subscription-Key` |
| `VITE_PUBLISHABLE_KEY` | Clave publicable de Stripe para `loadStripe` |

El repositorio incluye `.env.development` con valores de desarrollo y [`.env.example`](../.env.example) con marcadores de posición. No publiques claves reales en el repositorio. El workflow de GitHub Actions inyecta `VITE_PUBLISHABLE_KEY` desde `VITE_PUBLISHABLE_KEY_QA` o `VITE_PUBLISHABLE_KEY_PROD`.

Prefijos de API consumidos bajo `VITE_API_URL`:

| Servicio | Prefijo | Archivo |
| --- | --- | --- |
| Auth | `/auth/api/Auth` | `infrastructure/api/auth.api.js` |
| Productos | `/products/api/Product` | `infrastructure/api/product/*` |
| Imágenes | `/products/api/ProductImage` | `infrastructure/api/product/productImages.api.js` |
| Filtros | `/products/api` | `infrastructure/api/product/productFilters.api.js` |
| Carrito | `/cart/api/Cart` | `infrastructure/api/cart/cart.api.js` |
| Pedidos | `/order/api/Order` | `infrastructure/api/order/order.api.js` |
| Dashboard | `/dashboard/api/dashboard` | `infrastructure/api/dashboard/dashboard.api.js` |

## 🧩 Módulos funcionales

### Carrito, pedidos y pagos

- El carrito se consulta y modifica con los casos de uso de `domain/usecases/cart/` y las APIs de `infrastructure/api/cart/`.
- La creación de pedidos y el historial usan `domain/usecases/order/` y `infrastructure/api/order/`.
- El checkout carga Stripe con `loadStripe(VITE_PUBLISHABLE_KEY)` y redirige a `/my-orders/success` al completar el pago.
- El dashboard consume los casos de uso de KPIs, ventas en el tiempo, mejores vendedores, clientes, pedidos recientes y pagos fallidos. Los hooks viven en `presentation/hooks/Dashboard/`.

### Catálogo e imágenes de productos

- El catálogo público y el panel de administración comparten los casos de uso de productos y filtros.
- Las categorías y regiones se obtienen con casos de uso independientes.
- La gestión de imágenes usa `domain/usecases/product/images/` y hooks para listar, subir, marcar como primaria y eliminar imágenes.

### Hooks

Los hooks están agrupados por dominio en `presentation/hooks/`: `Auth`, `Cart`, `Dashboard`, `Order`, `Products` y `Products/images`. Cada hook encapsula carga, error y acciones, y las páginas no llaman a `fetch` directamente cuando existe un caso de uso intermedio.

## 🛠️ Stack

- React 19, Vite 7 y React Router 7.
- Tailwind CSS 4, Material UI 7, Flowbite y Emotion.
- Stripe React (`@stripe/react-stripe-js`, `@stripe/stripe-js`).
- React Hook Form, Yup y Lucide React.
- `js-cookie` y `jwt-decode`.
- ESLint 9 y Prettier.
- `zustand` y `axios` figuran en `package.json`; el estado visible se gestiona con hooks y las peticiones usan `fetch`.

## 🚀 Scripts y despliegue

| Script | Comando | Descripción |
| --- | --- | --- |
| `dev` | `vite` | Servidor de desarrollo en `http://localhost:5173` |
| `build` | `vite build` | Genera `dist/` |
| `lint` | `eslint .` | Análisis estático |
| `preview` | `vite preview` | Sirve el build localmente |

El workflow `.github/workflows/deploy.yml` se ejecuta en `push` y `pull_request` hacia `main` y `release`:

1. Instala dependencias con `npm ci`.
2. Ejecuta `npm run lint` y `npm run build`.
3. Publica el artefacto `dist/`.
4. En push a `release`, despliega en Azure Static Web Apps de QA.
5. En push a `main`, despliega en Azure Static Web Apps de producción.

Secretos usados: `VITE_PUBLISHABLE_KEY_QA`, `VITE_PUBLISHABLE_KEY_PROD`, `AZURE_STATIC_WEB_APPS_API_TOKEN_QA` y `AZURE_STATIC_WEB_APPS_API_TOKEN_PROD`.

## 📌 Alcance

- No hay pruebas unitarias ni de integración configuradas.
- El registro no crea sesión automáticamente; el usuario debe iniciar sesión después.
- El proyecto no declara licencia.
