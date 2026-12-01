# 2. Stack tecnológico

## 2.1 Frontend

| Tecnología | Uso |
|------------|-----|
| **Next.js 16** (App Router) | Framework de la aplicación web. |
| **React 19** | Biblioteca de interfaz. |
| **JavaScript** | Lenguaje del frontend. |
| **@supabase/supabase-js 2.100** | Registro, inicio de sesión y manejo de la sesión (JWT) contra Supabase Auth. |
| **react-markdown** | Renderiza las respuestas del asistente (listas, negritas). |
| **CSS plano con variables** | Tema oscuro (carbón con acento terracota). Todo el diseño sale de variables en `frontend/app/globals.css`. |
| `node --test` | Pruebas del frontend. |

Variables de entorno (`frontend/.env.local`): `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` (clave publicable), `NEXT_PUBLIC_API_BASE_URL`.

## 2.2 Backend

| Tecnología | Uso |
|------------|-----|
| **Python ≥ 3.12** | Lenguaje del backend, con programación orientada a objetos. |
| **FastAPI** + **Uvicorn** | API REST asíncrona. |
| **Pydantic / pydantic-settings** | Validación de datos y configuración por variables de entorno (`.env`). |
| **httpx** | Cliente HTTP asíncrono hacia Supabase (PostgREST y Storage), Voyage y Gemini. |
| **PyJWT** | Validación del JWT del usuario (JWKS de Supabase). |
| **LangGraph** | Orquesta el flujo del RAG como un grafo de nodos. |
| **LangChain Text Splitters** | Divide los textos en fragmentos (*chunks*). |
| **PyMuPDF** | Extrae texto de PDF por página. |
| **python-docx** | Extrae texto de documentos Word. |
| **anthropic** (SDK) | Proveedor Claude (opcional). |
| **pytest, respx, ruff** | Pruebas, simulación de HTTP y análisis estático. |

Estructura de `backend/app`: `api` (rutas), `services`, `repositories`, `infrastructure` (database, storage, embeddings, llm, queue), `rag` (ingestion, pipelines, prompts, retrieval), `domain`, `schemas`, `core`.

## 2.3 Base de datos y servicios gestionados

| Tecnología | Uso |
|------------|-----|
| **Supabase** | Plataforma que agrupa los servicios siguientes. Proyecto en la nube: `building-manager`. |
| **PostgreSQL** | Base de datos relacional. Tablas en el esquema privado `app`. |
| **pgvector** | Almacena embeddings (`vector(1024)`) y busca por similitud coseno con índice **HNSW**. |
| **Stored procedures (`sp_*`)** | Funciones PL/pgSQL en el esquema `public`, invocadas por RPC. Es la única vía de acceso a datos. |
| **Row Level Security (RLS)** | Políticas de acceso por usuario y rol sobre todas las tablas. |
| **Supabase Auth** | Usuarios y emisión de JWT. Un *trigger* crea el perfil en `app.users`. |
| **Supabase Storage** | Bucket privado `building-documents` con los archivos originales. |
| **PostgREST** | Expone las funciones como endpoint `/rest/v1/rpc/<sp>`. |

Las migraciones están en `supabase/migrations` (11 archivos: extensiones y tipos, tablas, índices, funciones auxiliares, RLS, y stored procedures de usuarios/edificios, documentos, ingesta, búsqueda semántica y conversaciones).

## 2.4 Servicios de inteligencia artificial

| Servicio | Modelo por defecto | Para qué se usa |
|----------|--------------------|-----------------|
| **Voyage AI** | `voyage-3.5` (1024 dimensiones) | Embeddings de fragmentos y de las preguntas. Incluye un limitador de tasa (`EMBEDDING_MAX_RPM` / `EMBEDDING_MAX_TPM`) para respetar los límites del plan (3 RPM y 10.000 TPM sin método de pago). |
| **Google Gemini** | `gemini-3.5-flash-lite` | Generación de respuestas y reformulación de preguntas (proveedor activo actualmente, `LLM_PROVIDER=gemini`). |
| **Anthropic Claude** | `claude-opus-5-5` | Proveedor alternativo, seleccionable con `LLM_PROVIDER=anthropic` y `ANTHROPIC_API_KEY`. |

Ambos modelos de lenguaje implementan la misma interfaz `LLMProvider`, por lo que cambiar de proveedor solo requiere modificar variables de entorno. Se solicita salida **JSON estructurada** (respuesta, cobertura, citas, interpretaciones).

## 2.5 Variables de entorno del backend (`backend/.env`)

| Variable | Descripción |
|----------|-------------|
| `SUPABASE_URL`, `SUPABASE_ANON_KEY` | Proyecto y clave publicable de Supabase. |
| `SUPABASE_SERVICE_ROLE_KEY` | Clave secreta (solo backend): ingesta y Storage. |
| `EMBEDDING_PROVIDER`, `EMBEDDING_MODEL`, `EMBEDDING_API_KEY` | Embeddings (`voyage`; `fake` solo para desarrollo y tests). |
| `EMBEDDING_MAX_RPM`, `EMBEDDING_MAX_TPM` | Límites del plan del proveedor de embeddings. |
| `LLM_PROVIDER`, `GEMINI_API_KEY`, `GEMINI_MODEL` | Proveedor y modelo de lenguaje. |
| `ANTHROPIC_API_KEY`, `CLAUDE_MODEL`, `CLAUDE_EFFORT` | Configuración de Claude. |
| `RAG_TOP_K`, `RAG_MIN_SIMILARITY`, `RAG_HISTORY_MESSAGES`, `RAG_CONTEXT_TOKEN_BUDGET` | Parámetros de recuperación (ver `03-funcionamiento-del-rag.md`). |
| `CHUNK_SIZE`, `CHUNK_OVERLAP`, `MAX_UPLOAD_MB` | Parámetros de ingesta. |

Las claves reales no se versionan: `.env` y `.env.local` están en `.gitignore`.
