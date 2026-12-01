# 5. Estructura de carpetas del frontend

Aplicación **Next.js (App Router)** en JavaScript, ubicada en `frontend/`.

## Árbol

```
frontend/
├── app/                      Páginas y rutas (App Router)
│   ├── (app)/                Páginas internas, con menú lateral
│   │   ├── asistente/
│   │   ├── dashboard/
│   │   ├── documentos/
│   │   └── edificios/
│   │       ├── [id]/
│   │       └── nuevo/
│   └── login/
├── components/               Componentes de interfaz reutilizables
├── hooks/                    Hooks de React propios
├── lib/                      Lógica de apoyo (API, Supabase, formatos)
├── public/                   Archivos estáticos
└── tests/                    Pruebas
```

No se incluyen las carpetas generadas (`node_modules/`, `.next/`).

## `app/`: páginas y rutas

Cada carpeta con un `page.js` es una URL; no hay un archivo de rutas aparte.

| Carpeta / archivo | URL | Descripción |
|-------------------|-----|-------------|
| `layout.js` | — | Layout raíz y metadatos de la aplicación. |
| `page.js` | `/` | Página de inicio. |
| `globals.css` | — | Estilos globales y variables del tema oscuro. |
| `icon.png` | — | Favicon. |
| `login/` | `/login` | Inicio de sesión y registro. |
| `(app)/` | — | Grupo de rutas internas; el paréntesis hace que no aparezca en la URL. Su `layout.js` contiene el menú lateral. |
| `(app)/dashboard/` | `/dashboard` | Resumen general. |
| `(app)/edificios/` | `/edificios` | Listado de edificios. |
| `(app)/edificios/nuevo/` | `/edificios/nuevo` | Alta de un edificio. |
| `(app)/edificios/[id]/` | `/edificios/:id` | Detalle de un edificio (`[id]` es un parámetro dinámico). |
| `(app)/documentos/` | `/documentos` | Carga y gestión de documentos. |
| `(app)/asistente/` | `/asistente` | Chat con el asistente. |

## `components/`: componentes reutilizables

| Archivo | Descripción |
|---------|-------------|
| `ui.js` | Piezas comunes: estado de documento, alerta de error, vacío, selectores de edificio y categoría, diálogo modal. |
| `BuildingForm.js` | Formulario de alta y edición de edificios. |
| `ChatMessage.js` | Mensaje del chat con sus fuentes citadas. |

## `hooks/`: hooks propios

| Archivo | Descripción |
|---------|-------------|
| `useSession.js` | Estado de la sesión: cargando, sin sesión o autenticado. |
| `useBuildings.js` | Carga los edificios del usuario y recuerda el seleccionado en el navegador. |

## `lib/`: lógica de apoyo

| Archivo | Descripción |
|---------|-------------|
| `api-client.js` | Cliente de la API del backend (objeto `api`). |
| `api-core.js` | Utilidades puras: construcción de URLs, lectura de respuestas y errores (`ApiError`). |
| `supabase-client.js` | Cliente de Supabase, usado solo para autenticación y con la clave pública. |
| `format.js` | Etiquetas de categorías, estados y roles, formato de fechas y tamaños, y comprobaciones de permisos para la interfaz. |

## `public/` y `tests/`

| Archivo | Descripción |
|---------|-------------|
| `public/logo.png` | Logo mostrado en el menú lateral y en el login. |
| `tests/lib.test.mjs` | Pruebas de las utilidades de `lib/`, con `node --test`. |

## Archivos de la raíz

| Archivo | Descripción |
|---------|-------------|
| `package.json` / `package-lock.json` | Dependencias y comandos (`dev`, `build`, `start`, `test`). |
| `next.config.mjs` | Configuración de Next.js. |
| `jsconfig.json` | Configuración de JavaScript e importaciones. |
| `.env.example` | Plantilla de variables de entorno; la real es `.env.local`, que no se versiona. |
| `README.md` | Instrucciones del frontend. |

## Cómo se conectan las capas

```
app/ (páginas) → components/ y hooks/ → lib/api-client.js → API del backend
                                      → lib/supabase-client.js → Supabase Auth
```

Los permisos que se comprueban en la interfaz solo sirven para mostrar u ocultar opciones; la autorización real la aplica la base de datos.
