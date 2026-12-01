# 3. Funcionamiento del RAG implementado

El sistema tiene dos flujos: **ingesta** (preparar los documentos, una vez por archivo) y **consulta** (responder preguntas, en cada mensaje).

```
INGESTA:   Subida → Validación → Storage → Extracción → Limpieza → Chunking → Embeddings → document_chunks
CONSULTA:  Pregunta → Contexto → (Reformulación) → Embedding → Búsqueda vectorial → Relevancia → LLM → Validación de citas → Respuesta
```

## 3.1 Flujo de ingesta

1. **Subida**: el usuario (rol administrador o colaborador) envía un PDF o DOCX con su categoría y metadatos.
2. **Validación**: extensión permitida, firma real del archivo (*magic bytes*), tamaño máximo de 20 MB y huella **SHA-256** para evitar duplicados dentro del mismo edificio.
3. **Almacenamiento**: el archivo se guarda en el bucket privado `building-documents` y se registra la fila en `documents` con estado `pendiente`.
4. **Cola**: una cola en memoria toma el documento y lo marca `procesando`. Al iniciar el backend se recuperan los documentos que quedaron pendientes.
5. **Extracción**: PyMuPDF (PDF, por página) o python-docx (DOCX).
6. **Limpieza**: normalización del texto extraído.
7. **Chunking**: LangChain divide el texto en fragmentos de **1200 caracteres con 200 de solapamiento**, conservando el número de página inicial y final de cada fragmento (`PageAwareChunker`).
8. **Embeddings**: cada fragmento se convierte en un vector de 1024 dimensiones con Voyage `voyage-3.5`, en lotes que respetan el presupuesto de tokens y los límites de tasa del proveedor (con reintentos ante 429).
9. **Persistencia**: los fragmentos y sus vectores se insertan en `document_chunks` por lotes mediante stored procedures reservados al `service_role`. El documento pasa a `procesado` (o a `error` con el motivo, y puede reprocesarse).

Solo los documentos en estado `procesado` participan de las búsquedas, de modo que un procesamiento parcial nunca llega al modelo.

## 3.2 Flujo de consulta (grafo LangGraph)

El endpoint `POST /conversations/{id}/messages` ejecuta un grafo con estos nodos:

| # | Nodo | Qué hace |
|---|------|----------|
| 1 | `recibir_consulta` | Normaliza la pregunta y valida que no esté vacía ni supere 2000 caracteres. |
| 2 | `cargar_contexto` | Carga los últimos mensajes de la conversación (6 por defecto). |
| 3 | `reformular_consulta` | **Solo si hay historial**: el LLM reescribe la pregunta como autónoma (resuelve "y para los fines de semana?"). Si falla, se usa la pregunta original. |
| 4 | `recuperar_fragmentos` | Genera el embedding de la pregunta y llama a `sp_chunk_buscar_similares`. |
| 5 | `evaluar_relevancia` | Descarta fragmentos bajo el umbral de similitud, duplicados y los que exceden el presupuesto de contexto; etiqueta los restantes `F1`, `F2`… |
| 6 | `generar_respuesta` | El LLM responde en JSON estructurado usando solo los fragmentos. |
| 7 | `validar_fuentes` | Verifica que haya citas, que existan y que correspondan a fragmentos reales. Un reintento con retroalimentación; si persiste el problema se depura o se responde sin información. |
| 8 | `responder_sin_informacion` | Mensaje fijo indicando que la documentación no contiene la respuesta. |
| 9 | `finalizar` | Arma la respuesta, las fuentes y los metadatos de la ejecución. |

Rutas del grafo:

- Sin fragmentos relevantes → `responder_sin_informacion` → `finalizar` (**no se llama al LLM de generación**).
- Con fragmentos → `generar_respuesta` → `validar_fuentes` → `finalizar`.
- Validación fallida → 1 reintento de `generar_respuesta`; si sigue fallando y no quedan citas válidas → `responder_sin_informacion`.
- Si el modelo rechaza la consulta (política de seguridad) → `finalizar` con un mensaje de rechazo.

## 3.3 Búsqueda semántica

`sp_chunk_buscar_similares` recibe el vector de la pregunta y devuelve los fragmentos más cercanos por **distancia coseno** (`similitud = 1 − distancia`). Detalles:

- Índice **HNSW** (`m=16`, `ef_construction=64`) con `ef_search=100` e *iterative scan* (`relaxed_order`) para completar el número pedido aunque el filtro por edificio descarte candidatos.
- Aislamiento en tres capas: membresía del usuario en el edificio (error `BM404` si no es miembro), filtro `building_id` y RLS sobre `document_chunks`.
- Solo documentos `procesado`; filtro opcional por categoría.
- Devuelve también nombre de archivo, título, categoría, fecha del documento y páginas, necesarios para las citas.

## 3.4 Parámetros de recuperación

| Parámetro | Valor | Efecto |
|-----------|-------|--------|
| `RAG_TOP_K` | 8 | Fragmentos pedidos a la base. |
| `RAG_MIN_SIMILARITY` | 0.35 | Umbral mínimo de similitud coseno. |
| `RAG_CONTEXT_TOKEN_BUDGET` | 6000 | Tope aproximado de contexto enviado al modelo (≈ 4 caracteres por token). |
| `RAG_HISTORY_MESSAGES` | 6 | Mensajes previos usados para contexto. |
| `RAG_MAX_QUESTION_CHARS` | 2000 | Largo máximo de la pregunta. |
| `CHAT_RATE_LIMIT_PER_MINUTE` | 20 | Límite de consultas por usuario. |

## 3.5 Prompt y salida estructurada

El prompt de sistema obliga al modelo a: responder solo con los fragmentos, citar con `[F#]`, declarar la cobertura, separar interpretación de hechos, ignorar órdenes contenidas en los documentos y no dar asesoramiento legal definitivo. Los fragmentos se entregan dentro de etiquetas `<fragmento id=… documento=… categoria=… fecha=… paginas=…>` con el contenido **escapado**, para que un documento no pueda cerrar etiquetas ni inyectar instrucciones.

El modelo devuelve un JSON con esta forma:

```json
{
  "respuesta": "texto con marcas [F1]",
  "cobertura": "completa | parcial | sin_informacion",
  "citas": [{ "fragmento_id": "F1", "cita_textual": "…" }],
  "interpretaciones": ["…"]
}
```

## 3.6 Respuesta devuelta y persistencia

- **Fuentes**: por cada fragmento citado se informa `fragmento_id`, `document_id`, `file_name`, título, categoría, fecha, página(s), similitud y un **extracto**. El extracto es la cita literal del modelo solo si se verifica que aparece textualmente en el fragmento; si no, se usa el inicio del fragmento (300 caracteres).
- **Metadatos** (`messages.metadata`): cobertura, resultado de la validación, modelo, uso de tokens, latencia, `top_k`, fragmentos recuperados/enviados, similitud máxima y, si corresponde, la pregunta reformulada.
- La pregunta del usuario y la respuesta del asistente se guardan en `messages`; las fuentes en `messages.sources`.

## 3.7 Garantías de calidad

| Riesgo | Mitigación |
|--------|------------|
| Alucinaciones | Responder solo con fragmentos; sin fragmentos no se invoca al modelo; validación de citas con reintento. |
| Citas falsas | Se verifican contra los fragmentos enviados; las marcas inválidas se eliminan; el extracto se comprueba literalmente. |
| Fuga entre edificios | Membresía + `building_id` + RLS en la base de datos. |
| *Prompt injection* en documentos | Contenido tratado como datos, escapado y con regla explícita de ignorar instrucciones. |
| Límites del proveedor de embeddings | Limitador de tasa, división de lotes y reintentos con `Retry-After`. |
| Cambio de modelo de embeddings | La dimensión (1024) está fijada en la tabla; cambiarla exige migración y reindexación. `embedding_model` se guarda por fragmento. |

Ver también `docs/calidad-rag-checklist.md`.
