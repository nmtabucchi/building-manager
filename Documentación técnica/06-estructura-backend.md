# 6. Estructura de carpetas del backend

API **FastAPI** en Python orientada a objetos, ubicada en `backend/`.

## Árbol

```
backend/
├── app/                      Código de la aplicación
│   ├── api/                  Capa HTTP
│   │   └── routes/
│   ├── core/                 Configuración y piezas transversales
│   ├── domain/               Entidades, enumerados y excepciones
│   ├── schemas/              Formatos de entrada y salida de la API
│   ├── services/             Casos de uso
│   ├── repositories/         Acceso a datos mediante stored procedures
│   ├── infrastructure/       Servicios externos
│   │   ├── database/
│   │   ├── embeddings/
│   │   ├── llm/
│   │   ├── queue/
│   │   └── storage/
│   ├── rag/                  Inteligencia documental
│   │   ├── ingestion/
│   │   ├── pipelines/
│   │   ├── prompts/
│   │   └── retrieval/
│   └── main.py               Punto de entrada
└── tests/
    ├── unit/
    ├── integration/
    └── fixtures/
```

No se incluyen carpetas generadas o del editor (`__pycache__/`, `*.egg-info/`, `.idea/`).

## Capas de la aplicación

```
api → services → repositories → infrastructure/database → Supabase (sp_*)
          │
          └→ rag → infrastructure (embeddings, llm, storage, queue)
```

## `app/api/`: capa HTTP

| Archivo | Descripción |
|---------|-------------|
| `routes/routes.py` | Endpoints REST. No tienen lógica de negocio: delegan en los servicios. |
| `dependencies.py` | Dependencias de FastAPI: contenedor y contexto de autenticación. |
| `error_handlers.py` | Convierte las excepciones en respuestas JSON uniformes. |

## `app/core/`: configuración y piezas transversales

| Archivo | Descripción |
|---------|-------------|
| `config.py` | Configuración desde variables de entorno (`.env`). |
| `container.py` | Inyección de dependencias: arma los objetos de la aplicación. |
| `security.py` | Verificación del JWT emitido por Supabase Auth. |
| `rate_limit.py` | Límite de consultas por usuario, para controlar el costo del modelo. |
| `logging.py` | Registro de eventos con un identificador por petición. |

## `app/domain/`: dominio

| Archivo | Descripción |
|---------|-------------|
| `entities.py` | Entidades (usuario, edificio, documento, conversación, mensaje, fragmento recuperado, etc.). |
| `enums.py` | Roles, estados, tipos de archivo, categorías y roles de mensaje. |
| `exceptions.py` | Excepciones de negocio e infraestructura. |
| `auth.py` | Contextos de autenticación (usuario o servicio). |

## `app/schemas/`: contratos de la API

| Archivo | Descripción |
|---------|-------------|
| `schemas.py` | Modelos de validación de las peticiones y respuestas. |

## `app/services/`: casos de uso

| Archivo | Descripción |
|---------|-------------|
| `services.py` | Servicios de usuarios, panel, edificios, miembros, documentos y conversaciones. |
| `chat_service.py` | Preguntar al asistente dentro de una conversación. |
| `ingestion_service.py` | Estados del procesamiento de un documento. |
| `file_validation.py` | Validación de archivos subidos: extensión, firma real, tamaño y nombre. |

## `app/repositories/`: acceso a datos

Cada método invoca un stored procedure; no hay SQL ni ORM en Python.

| Archivo | Descripción |
|---------|-------------|
| `base_repository.py` | Clase base de los repositorios. |
| `user_and_building_repositories.py` | Usuarios, edificios, miembros y panel. |
| `document_and_conversation_repositories.py` | Documentos, conversaciones, mensajes y búsqueda de fragmentos. |
| `ingestion_repository.py` | Operaciones del procesamiento, siempre con permisos de servicio. |

## `app/infrastructure/`: servicios externos

| Carpeta | Descripción |
|---------|-------------|
| `database/` | `stored_procedure_client.py`: único punto de acceso a la base de datos (RPC a Supabase). |
| `embeddings/` | Proveedores de embeddings (Voyage y uno falso para pruebas) y limitador de tasa. |
| `llm/` | Proveedores del modelo de lenguaje (Claude y Gemini) y la fábrica que elige según la configuración. |
| `queue/` | Cola de procesamiento de documentos, en memoria. |
| `storage/` | Acceso al bucket privado de Supabase Storage. |

## `app/rag/`: inteligencia documental

| Carpeta | Descripción |
|---------|-------------|
| `ingestion/` | Extracción de texto (PDF y DOCX), limpieza, división en fragmentos y pipeline completo. |
| `pipelines/` | Grafo LangGraph de las consultas: estado, nodos y conexiones. |
| `prompts/` | Instrucciones para el modelo y esquema de la respuesta. |
| `retrieval/` | Búsqueda de los fragmentos más similares a la pregunta. |

El detalle del flujo está en `03-funcionamiento-del-rag.md`.

## `app/main.py`

Crea la aplicación FastAPI y es el punto de entrada del servidor.

## `tests/`: pruebas

| Carpeta / archivo | Descripción |
|-------------------|-------------|
| `unit/` | Pruebas sin servicios externos: API, seguridad, arquitectura (sin SQL en Python), repositorios, ingesta, RAG, proveedores y sintaxis del SQL. |
| `integration/` | Prueba de punta a punta contra Supabase local; se omite si no está disponible. |
| `fixtures/` | Paquete reservado para datos de prueba. |
| `helpers.py` | Genera archivos PDF y DOCX de prueba. |
| `conftest.py` | Configuración compartida de pytest. |

## Archivos de la raíz

| Archivo | Descripción |
|---------|-------------|
| `pyproject.toml` | Dependencias y configuración de pytest y ruff. |
| `.env.example` | Plantilla de variables de entorno; la real es `.env`, que no se versiona. |
| `README.md` | Instrucciones del backend. |

## Fuera de `backend/`

La base de datos está en `supabase/` (migraciones, datos iniciales y pruebas SQL). Ver `04-tablas-de-la-base-de-datos.md`.
