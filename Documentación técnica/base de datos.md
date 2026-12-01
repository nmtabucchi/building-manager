## Table `users`

Perfil de aplicación de cada usuario de Supabase Auth.

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `email` | `text` |  |
| `full_name` | `text` |  Nullable |
| `created_at` | `timestamptz` |  |
| `updated_at` | `timestamptz` |  |

## Table `buildings`

Edificios administrados. Unidad de aislamiento de la información documental.

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `nombre` | `text` |  |
| `direccion` | `text` |  |
| `localidad` | `text` |  |
| `provincia` | `text` |  |
| `informacion_general` | `text` |  Nullable |
| `created_by` | `uuid` |  |
| `created_at` | `timestamptz` |  |
| `updated_at` | `timestamptz` |  |
| `deleted_at` | `timestamptz` |  Nullable |

## Table `building_users`

Relación N:M usuarios-edificios con rol de acceso.

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `building_id` | `uuid` | Primary |
| `user_id` | `uuid` | Primary |
| `rol` | `building_role` |  |
| `created_at` | `timestamptz` |  |

## Table `documents`

Documentos cargados por edificio, con metadatos y estado del pipeline.

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `building_id` | `uuid` |  |
| `uploaded_by` | `uuid` |  Nullable |
| `file_name` | `text` |  |
| `file_type` | `file_type` |  |
| `mime_type` | `text` |  |
| `size_bytes` | `int8` |  |
| `sha256` | `text` |  |
| `storage_path` | `text` |  Unique |
| `categoria` | `document_category` |  |
| `titulo` | `text` |  Nullable |
| `fecha_documento` | `date` |  Nullable |
| `status` | `document_status` |  |
| `error_message` | `text` |  Nullable |
| `page_count` | `int4` |  Nullable |
| `chunk_count` | `int4` |  |
| `processed_at` | `timestamptz` |  Nullable |
| `created_at` | `timestamptz` |  |
| `updated_at` | `timestamptz` |  |

## Table `document_chunks`

Fragmentos de documentos con su embedding vectorial (pgvector).

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `document_id` | `uuid` |  |
| `building_id` | `uuid` |  |
| `chunk_index` | `int4` |  |
| `page_number` | `int4` |  Nullable |
| `page_end` | `int4` |  Nullable |
| `content` | `text` |  |
| `token_count` | `int4` |  Nullable |
| `metadata` | `jsonb` |  |
| `embedding` | `vector` |  |
| `embedding_model` | `text` |  |
| `created_at` | `timestamptz` |  |

## Table `conversations`

Conversaciones con el asistente, privadas de cada usuario y ligadas a un edificio.

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `building_id` | `uuid` |  |
| `user_id` | `uuid` |  |
| `titulo` | `text` |  Nullable |
| `created_at` | `timestamptz` |  |
| `updated_at` | `timestamptz` |  |

## Table `messages`

Historial de mensajes de cada conversación.

### Columns

| Name | Type | Constraints |
|------|------|-------------|
| `id` | `uuid` | Primary |
| `conversation_id` | `uuid` |  |
| `role` | `message_role` |  |
| `content` | `text` |  |
| `sources` | `jsonb` |  |
| `metadata` | `jsonb` |  |
| `created_at` | `timestamptz` |  |

## Custom Types / Enums

### `building_role`

`administrador` | `colaborador` | `lector`

### `document_status`

`pendiente` | `procesando` | `procesado` | `error`

### `file_type`

`pdf` | `docx`

### `document_category`

`reglamento` | `acta_asamblea` | `acta_reunion` | `comunicacion` | `contrato` | `presupuesto` | `manual_tecnico` | `otro`

### `message_role`

`user` | `assistant`

## RLS Policies

### `users`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `users_update_propio` | UPDATE | authenticated | PERMISSIVE | `(id = ( SELECT auth.uid() AS uid))` | `(id = ( SELECT auth.uid() AS uid))` |
| `users_select` | SELECT | authenticated | PERMISSIVE | `((id = ( SELECT auth.uid() AS uid)) OR (EXISTS ( SELECT 1    FROM app.building_users bu   WHERE ((bu.user_id = users.id) AND (bu.building_id IN ( SELECT app.fn_edificios_usuario() AS fn_edificios_usuario))))))` | — |

### `buildings`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `buildings_update_admin` | UPDATE | authenticated | PERMISSIVE | `app.fn_tiene_rol(id, ARRAY['administrador'::app.building_role])` | `true` |
| `buildings_insert` | INSERT | authenticated | PERMISSIVE | — | `((created_by = ( SELECT auth.uid() AS uid)) AND (deleted_at IS NULL))` |
| `buildings_select` | SELECT | authenticated | PERMISSIVE | `((id IN ( SELECT app.fn_edificios_usuario() AS fn_edificios_usuario)) OR ((created_by = ( SELECT auth.uid() AS uid)) AND (deleted_at IS NULL)))` | — |

### `building_users`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `building_users_delete_admin` | DELETE | authenticated | PERMISSIVE | `app.fn_tiene_rol(building_id, ARRAY['administrador'::app.building_role])` | — |
| `building_users_update_admin` | UPDATE | authenticated | PERMISSIVE | `app.fn_tiene_rol(building_id, ARRAY['administrador'::app.building_role])` | `app.fn_tiene_rol(building_id, ARRAY['administrador'::app.building_role])` |
| `building_users_insert` | INSERT | authenticated | PERMISSIVE | — | `(app.fn_tiene_rol(building_id, ARRAY['administrador'::app.building_role]) OR ((user_id = ( SELECT auth.uid() AS uid)) AND (rol = 'administrador'::app.building_role) AND app.fn_edificio_sin_miembros(building_id) AND (EXISTS ( SELECT 1    FROM app.buildings b   WHERE ((b.id = building_users.building_id) AND (b.created_by = ( SELECT auth.uid() AS uid)))))))` |
| `building_users_select` | SELECT | authenticated | PERMISSIVE | `(building_id IN ( SELECT app.fn_edificios_usuario() AS fn_edificios_usuario))` | — |

### `documents`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `documents_delete` | DELETE | authenticated | PERMISSIVE | `app.fn_tiene_rol(building_id, ARRAY['administrador'::app.building_role, 'colaborador'::app.building_role])` | — |
| `documents_update` | UPDATE | authenticated | PERMISSIVE | `app.fn_tiene_rol(building_id, ARRAY['administrador'::app.building_role, 'colaborador'::app.building_role])` | `app.fn_tiene_rol(building_id, ARRAY['administrador'::app.building_role, 'colaborador'::app.building_role])` |
| `documents_insert` | INSERT | authenticated | PERMISSIVE | — | `((uploaded_by = ( SELECT auth.uid() AS uid)) AND app.fn_tiene_rol(building_id, ARRAY['administrador'::app.building_role, 'colaborador'::app.building_role]))` |
| `documents_select` | SELECT | authenticated | PERMISSIVE | `(building_id IN ( SELECT app.fn_edificios_usuario() AS fn_edificios_usuario))` | — |

### `document_chunks`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `document_chunks_select` | SELECT | authenticated | PERMISSIVE | `(building_id IN ( SELECT app.fn_edificios_usuario() AS fn_edificios_usuario))` | — |

### `conversations`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `conversations_owner` | ALL | authenticated | PERMISSIVE | `((user_id = ( SELECT auth.uid() AS uid)) AND (building_id IN ( SELECT app.fn_edificios_usuario() AS fn_edificios_usuario)))` | `((user_id = ( SELECT auth.uid() AS uid)) AND (building_id IN ( SELECT app.fn_edificios_usuario() AS fn_edificios_usuario)))` |

### `messages`

| Policy | Command | Roles | Action | USING | WITH CHECK |
|--------|---------|-------|--------|-------|------------|
| `messages_insert` | INSERT | authenticated | PERMISSIVE | — | `(EXISTS ( SELECT 1    FROM app.conversations c   WHERE (c.id = messages.conversation_id)))` |
| `messages_select` | SELECT | authenticated | PERMISSIVE | `(EXISTS ( SELECT 1    FROM app.conversations c   WHERE (c.id = messages.conversation_id)))` | — |

