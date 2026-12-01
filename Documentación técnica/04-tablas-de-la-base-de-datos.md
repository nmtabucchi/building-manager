# 4. Explicación de las tablas

Todas las tablas están en el esquema privado `app` (no expuesto por la API de Supabase). El backend accede únicamente mediante stored procedures `sp_*` del esquema `public`. Todas las tablas tienen RLS activado. El listado exacto de columnas y políticas está en `base de datos.md`.

## Diagrama de relaciones

```
auth.users (Supabase Auth)
     │ 1:1 (trigger al registrarse)
     ▼
  users ──────────────┬───────────────────────────────┐
     │ created_by     │ N:M                           │ user_id
     ▼                ▼                               ▼
 buildings ◄──── building_users              conversations ──► messages
     │ 1:N                                          ▲ (building_id)
     ▼                                              │
 documents ──── 1:N ──► document_chunks             │
     │                        (building_id)─────────┘ mismo edificio
```

## 4.1 `users`
Perfil de aplicación, 1:1 con `auth.users` de Supabase Auth. Un *trigger* lo crea al registrarse el usuario.

| Columna | Descripción |
|---------|-------------|
| `id` | PK; igual al id de `auth.users` (se elimina en cascada). |
| `email` | Correo, único sin distinguir mayúsculas; debe contener `@`. |
| `full_name` | Nombre completo (opcional). |
| `created_at`, `updated_at` | Auditoría; `updated_at` se actualiza por trigger. |

Acceso: cada usuario ve su propio perfil y el de quienes comparten edificio; solo puede modificar el suyo.

## 4.2 `buildings`
Edificios o consorcios. Es la **unidad de aislamiento** de la información.

| Columna | Descripción |
|---------|-------------|
| `id` | PK (uuid). |
| `nombre`, `direccion`, `localidad`, `provincia` | Datos obligatorios con límites de longitud. |
| `informacion_general` | Texto libre opcional (máx. 5000 caracteres). |
| `created_by` | Usuario creador (FK a `users`, no se puede borrar mientras tenga edificios). |
| `created_at`, `updated_at` | Auditoría. |
| `deleted_at` | **Borrado lógico**: conserva el historial de conversaciones. |

Acceso: ven el edificio sus miembros (y el creador mientras no está eliminado); solo el `administrador` lo modifica.

## 4.3 `building_users`
Relación N:M entre usuarios y edificios, con el rol de cada uno.

| Columna | Descripción |
|---------|-------------|
| `building_id`, `user_id` | PK compuesta; se eliminan en cascada. |
| `rol` | `administrador`, `colaborador` o `lector` (por defecto `lector`). |
| `created_at` | Fecha de alta. |

Reglas: solo el administrador asigna, cambia o quita miembros. Excepción: el creador de un edificio **sin miembros** puede agregarse como primer administrador (así se crea el edificio inicial).

| Rol | Ver y consultar | Subir/editar/eliminar documentos | Administrar miembros y edificio |
|-----|:---:|:---:|:---:|
| `lector` | ✔ | ✘ | ✘ |
| `colaborador` | ✔ | ✔ | ✘ |
| `administrador` | ✔ | ✔ | ✔ |

## 4.4 `documents`
Un registro por archivo cargado. El binario está en Supabase Storage (bucket privado); aquí se guardan sus metadatos y el estado del procesamiento.

| Columna | Descripción |
|---------|-------------|
| `id` | PK. |
| `building_id` | Edificio dueño (cascada). |
| `uploaded_by` | Quién lo subió (queda en `null` si el usuario se elimina). |
| `file_name`, `file_type`, `mime_type`, `size_bytes` | Datos del archivo. `file_type`: `pdf` o `docx`; tamaño máximo 20 MB. |
| `sha256` | Huella del contenido; el par `(building_id, sha256)` es único: evita duplicados en el mismo edificio. |
| `storage_path` | Ruta en Storage (única). |
| `categoria` | `reglamento`, `acta_asamblea`, `acta_reunion`, `comunicacion`, `contrato`, `presupuesto`, `manual_tecnico`, `otro`. |
| `titulo`, `fecha_documento` | Metadatos opcionales; la fecha permite responder por "el acta más reciente". |
| `status` | `pendiente` → `procesando` → `procesado` o `error`. |
| `error_message` | Obligatorio cuando `status = error`. |
| `page_count`, `chunk_count` | Resultado del procesamiento. |
| `processed_at` | Fin del procesamiento. |
| `created_at`, `updated_at` | Auditoría. |

La restricción única `(id, building_id)` existe para que `document_chunks` pueda referenciar el documento y el edificio a la vez.

## 4.5 `document_chunks`
Fragmentos de texto de cada documento con su vector. Es la tabla sobre la que opera la búsqueda semántica.

| Columna | Descripción |
|---------|-------------|
| `id` | PK. |
| `document_id`, `building_id` | FK **compuesta** a `documents (id, building_id)`: un fragmento nunca puede quedar asociado a un edificio distinto del de su documento. Se eliminan en cascada con el documento. |
| `chunk_index` | Posición del fragmento dentro del documento (único por documento). |
| `page_number`, `page_end` | Página inicial y final (nulas en DOCX). |
| `content` | Texto del fragmento. |
| `token_count` | Tokens estimados (opcional). |
| `metadata` | JSON adicional. |
| `embedding` | `vector(1024)` generado con Voyage `voyage-3.5`. |
| `embedding_model` | Modelo que generó el vector (trazabilidad para reindexar). |
| `created_at` | Fecha de creación. |

`building_id` está **desnormalizado a propósito**: permite filtrar la búsqueda por edificio sin JOIN y aplicar RLS directamente. Acceso: solo lectura para miembros; los fragmentos los escribe únicamente el backend con `service_role`.

Índices: HNSW coseno sobre `embedding`, e índice por `building_id`.

## 4.6 `conversations`
Hilos de chat. Cada conversación pertenece a un usuario y a un edificio, y es **privada** de ese usuario.

| Columna | Descripción |
|---------|-------------|
| `id` | PK. |
| `building_id`, `user_id` | Edificio y dueño (cascada). |
| `titulo` | Título (opcional, máx. 200 caracteres). |
| `created_at`, `updated_at` | Auditoría; el índice `(user_id, building_id, updated_at desc)` ordena el listado. |

## 4.7 `messages`
Mensajes de cada conversación, del usuario y del asistente.

| Columna | Descripción |
|---------|-------------|
| `id` | PK. |
| `conversation_id` | Conversación (cascada). |
| `role` | `user` o `assistant`. |
| `content` | Texto (1 a 20.000 caracteres). |
| `sources` | JSON array con las citas documentales de la respuesta. Un mensaje de usuario debe tener `[]`. |
| `metadata` | JSON con cobertura, modelo, tokens, latencia y datos de recuperación. |
| `created_at` | Fecha; se indexa con `conversation_id` para reconstruir el historial. |

Acceso: se hereda de la conversación; solo se ven los mensajes de conversaciones propias.

## 4.8 Tipos enumerados

| Tipo | Valores |
|------|---------|
| `building_role` | `administrador`, `colaborador`, `lector` |
| `document_status` | `pendiente`, `procesando`, `procesado`, `error` |
| `file_type` | `pdf`, `docx` |
| `document_category` | `reglamento`, `acta_asamblea`, `acta_reunion`, `comunicacion`, `contrato`, `presupuesto`, `manual_tecnico`, `otro` |
| `message_role` | `user`, `assistant` |

## 4.9 Funciones auxiliares y stored procedures

**Auxiliares (`app`)**: `fn_usuario_actual`, `fn_edificios_usuario`, `fn_es_miembro`, `fn_tiene_rol`, `fn_exigir_rol`, `fn_edificio_sin_miembros`, `raise_error`, y los triggers `tg_sync_auth_user` y `tg_set_updated_at`. Las políticas RLS se apoyan en ellas.

**Stored procedures (`public`, 27)**, agrupados por tema:

| Grupo | Procedimientos |
|-------|----------------|
| Usuarios | `sp_user_obtener_actual` |
| Edificios | `sp_building_crear`, `_actualizar`, `_eliminar`, `_obtener_por_id`, `_listar_por_usuario` |
| Miembros | `sp_building_usuario_listar`, `_asignar`, `_quitar` |
| Panel | `sp_dashboard_resumen` |
| Documentos | `sp_document_crear`, `_listar_por_edificio`, `_obtener_por_id`, `_actualizar_metadatos`, `_eliminar`, `_reprocesar` |
| Ingesta (solo `service_role`) | `sp_ingesta_document_obtener`, `_actualizar_estado`, `_listar_pendientes`, `sp_ingesta_chunks_eliminar_por_documento`, `_insertar_lote` |
| Búsqueda | `sp_chunk_buscar_similares` |
| Conversaciones | `sp_conversation_crear`, `_listar`, `_obtener_por_id`, `sp_message_crear`, `sp_message_listar_por_conversacion` |

Los errores se devuelven con códigos SQLSTATE propios (`BM401`, `BM403`, `BM404`, `BM409`, `BM422`) que el backend traduce a excepciones de dominio. El detalle completo está en `docs/catalogo-stored-procedures.md`.
