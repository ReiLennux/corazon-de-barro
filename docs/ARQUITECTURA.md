# Arquitectura de Corazón de Barro

Corazón de Barro es una aplicación frontend en React que sigue una separación por capas inspirada en arquitectura limpia: presentación, dominio, infraestructura y configuración. El backend y la pasarela de pagos se consumen a través de un gateway HTTP.

## Capas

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

El flujo de una pantalla es: página → hook → caso de uso → repositorio/API → gateway. Las respuestas del backend se normalizan en los casos de uso y las páginas consumen estado y acciones de los hooks.

## Configuración y entorno

Vite expone variables con prefijo `VITE_`:

- `VITE_API_URL`: URL base del gateway (por ejemplo, Azure API Management).
- `VITE_SUBSCRIPTION_KEY`: clave de suscripción que se envía en `Ocp-Apim-Subscription-Key`.
- `VITE_PUBLISHABLE_KEY`: clave publicable de Stripe para `loadStripe`.

El repositorio incluye `.env.development` con valores de desarrollo y `.env.example` con marcadores de posición. No publiques claves reales en el repositorio. El workflow de GitHub Actions inyecta `VITE_PUBLISHABLE_KEY` desde secretos (`VITE_PUBLISHABLE_KEY_QA` o `VITE_PUBLISHABLE_KEY_PROD`).

## Rutas

| Ruta | Acceso | Página |
| --- | --- | --- |
| `/auth` | Pública | Login y registro |
| `/home` | Pública | Catálogo de productos |
| `/producto/:id` | Pública | Detalle de producto |
| `/cart` | Pública | Carrito |
| `/checkout` | Pública | Checkout con Stripe |
| `/my-orders` | Pública | Pedidos del usuario |
| `/my-orders/success` | Pública | Confirmación de pago |
| `/my-products` | `ADMIN` | Productos del administrador |
| `/add-product` | `ADMIN` | Crear producto |
| `/edit-product/:id` | `ADMIN` | Editar producto |
| `/dashboard` | `ADMIN` | Panel de métricas |

`ProtectedRoute` valida el rol usando el token guardado en cookies. Las rutas desconocidas y `/` redirigen a `/home`.

## Autenticación

- El login llama al gateway, guarda el token y los datos del usuario en cookies mediante `setAuthCookies`.
- Los repositorios de `infrastructure/repositories/auth/` leen cookies, decodifican el JWT y adjuntan `Authorization: Bearer <token>` y `Ocp-Apim-Subscription-Key` a las peticiones.
- El registro y el login tienen casos de uso separados en `domain/usecases/auth/`.

## Carrito, pedidos y pagos

- El carrito se consulta y modifica con los casos de uso de `domain/usecases/cart/` y las APIs de `infrastructure/api/cart/`.
- La creación de pedidos y el historial usan `domain/usecases/order/` y `infrastructure/api/order/`.
- El checkout carga Stripe con `loadStripe(VITE_PUBLISHABLE_KEY)` y redirige a la confirmación al completar el pago.
- El dashboard consume los casos de uso de métricas, ventas, mejores vendedores, clientes y pagos fallidos.

## Catálogo e imágenes de productos

- El catálogo público y el panel de administración comparten los casos de uso de productos y filtros.
- Las categorías y regiones se obtienen con casos de uso independientes.
- La gestión de imágenes usa los casos de uso de `product/images/` para listar, subir, marcar como primaria y eliminar imágenes.

## Despliegue

El workflow `.github/workflows/deploy.yml` se ejecuta en `push` y `pull_request` hacia `main` y `release`:

1. Instala dependencias con `npm ci`.
2. Ejecuta `npm run lint` y `npm run build`.
3. Publica el artefacto `dist/`.
4. En push a `release`, despliega en Azure Static Web Apps de QA.
5. En push a `main`, despliega en Azure Static Web Apps de producción.

Secretos usados: `VITE_PUBLISHABLE_KEY_QA`, `VITE_PUBLISHABLE_KEY_PROD`, `AZURE_STATIC_WEB_APPS_API_TOKEN_QA` y `AZURE_STATIC_WEB_APPS_API_TOKEN_PROD`.

## Alcance

- No hay pruebas unitarias ni de integración configuradas.
- El proyecto no declara licencia.
