# 08 — Configuration & Dependencies

**Dependencies:** All previous documents

---

## Purpose

All new settings, infrastructure dependencies, and blockers in one place.

---

## New Settings

Add to `IA/config/settings.py`. Follows existing `pydantic_settings` pattern.

**Defaults policy:** Settings that have a sensible, safe default get one — so the system works without configuring every variable in each environment. Settings that are secrets or environment-specific (API keys, connection strings) have **no default** and must be explicitly set.

```python
# --- Image System ---

# Stock Photo APIs — no defaults, must be set per environment
PIXABAY_API_KEY: str                            # required for MVP
ISTOCK_API_KEY: str = ""                        # optional, empty = paid tier disabled

# Azure Blob Storage — no defaults, environment-specific
IMAGE_BLOB_CONNECTION_STRING: str               # required, different per environment
IMAGE_BLOB_CONTAINER: str                       # required, e.g. "images-dev", "images-prod"

# Vector Store — sensible defaults for local dev
QDRANT_URL: str = "http://localhost:6333"        # default: local Docker. Override in prod.
QDRANT_API_KEY: str = ""                         # empty = no auth (local dev). Set in prod.

# Embedding — safe defaults, rarely need to change
IMAGE_EMBEDDING_MODEL: str = "gemini-embedding-2-preview"   # default: best available multimodal
IMAGE_EMBEDDING_DIMENSIONS: int = 3072                       # default: max quality. Reduce to 1536 or 768 to save storage.

# Cache — safe defaults, tunable
IMAGE_CACHE_SIMILARITY_THRESHOLD: float = 0.92   # default: high precision. Lower = more cache hits, less accuracy.

# Search — safe default
IMAGE_RESULTS_PER_QUERY: int = 5                 # default: 5 alternatives per activity
```

### Summary

| Setting | Has default? | Why |
|---------|-------------|-----|
| `PIXABAY_API_KEY` | No | Secret. Different per environment. |
| `ISTOCK_API_KEY` | Yes (`""`) | Empty disables paid tier. System works without it. |
| `IMAGE_BLOB_CONNECTION_STRING` | No | Secret + environment-specific. Must be set. |
| `IMAGE_BLOB_CONTAINER` | No | Environment-specific (`images-dev` vs `images-prod`). Must be explicit. |
| `QDRANT_URL` | Yes (`localhost:6333`) | Works for local dev out of the box. Override in prod. |
| `QDRANT_API_KEY` | Yes (`""`) | No auth needed locally. Set in prod. |
| `IMAGE_EMBEDDING_MODEL` | Yes | Rarely changes. Safe to default. |
| `IMAGE_EMBEDDING_DIMENSIONS` | Yes (`3072`) | Tied to model. Safe to default. |
| `IMAGE_CACHE_SIMILARITY_THRESHOLD` | Yes (`0.92`) | Tunable but has a good starting value. |
| `IMAGE_RESULTS_PER_QUERY` | Yes (`5`) | Standard value. No reason to change per environment. |

**If `PIXABAY_API_KEY` or `IMAGE_BLOB_CONNECTION_STRING` are not set, the image system should log a clear error on startup and disable itself gracefully** — activities generate normally with placeholder images.

---

## Infrastructure Dependencies

### Required for MVP

| Dependency | What | Status | Action needed |
|------------|------|--------|---------------|
| **Azure Blob Storage** | Image file storage | Available (Azure subscription exists) | Create container, add connection string to `.env` |
| **Vector store** (Qdrant recommended, pgvector alternative) | Vector cache for approved images | Qdrant: new dependency. pgvector: already available. | Qdrant: add Docker container to dev compose + Azure Container Apps sidecar. pgvector: add `image_vectors` table + HNSW index. See [04-storage § Vector Store](./04-storage.md). |
| **Pixabay API key** | Free stock photo search | Available | Free signup at https://pixabay.com/api/docs/ |
| **Gemini Embedding 2** | Multimodal image+text embeddings | Available | Uses existing `GOOGLE_API_KEY` or separate key |
| **Search term LLM** | Light model for search term generation | Available | Uses existing `get_step_model()` infra. Must work with Google + OpenAI providers. Configurable via Admin UI (`StepModelConfig`). |

### Required for Paid Tier

| Dependency | What | Action needed |
|------------|------|---------------|
| **iStock API key** | Paid stock photo fallback | Getty developer portal signup + Enhanced license agreement |

### Required for Post-MVP

| Dependency | What | Action needed |
|------------|------|---------------|
| **Nano Banana Pro 2** | LLM image generation | API key + integration |
| **Curated source APIs (Trove, etc.)** | Future idea — batch ingestion from specific institutions | Per-source API signup when needed |

---

## Qdrant Setup

### Local Dev (Docker Compose)

```yaml
# docker-compose.yml addition
qdrant:
  image: qdrant/qdrant:latest
  ports:
    - "6333:6333"    # REST API
    - "6334:6334"    # gRPC
  volumes:
    - qdrant_data:/qdrant/storage
  environment:
    - QDRANT__SERVICE__GRPC_PORT=6334

volumes:
  qdrant_data:
```

### Production (Azure Container Apps Sidecar)

Qdrant runs as a sidecar container alongside the main app. Same deployment unit, independent resource allocation. Configure via Azure Container Apps multi-container setup.

### Collection Initialization

Create collections on first use (or in a startup script):

```python
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams

client = QdrantClient(url=settings.QDRANT_URL)

# MVP collection
client.create_collection(
    collection_name="images_stock",
    vectors_config=VectorParams(
        size=settings.IMAGE_EMBEDDING_DIMENSIONS,  # 3072
        distance=Distance.COSINE,
    ),
)

# Post-MVP: client.create_collection("images_generated", ...) when LLM generation ships
```

---

## StepModelConfig Integration

Add a new entry for the search term LLM so it's configurable via Admin UI:

| `step_name` | `display_name` | Default `model_provider` | Default `model_id` |
|-------------|---------------|-------------------------|-------------------|
| `image_search_terms` | Image Search Terms | *(set via Admin UI)* | *(set via Admin UI — use a fast, lightweight model)* |

This is auto-created on first use by `get_step_model()`, same as all existing workflow steps.

---

## Blockers

| Blocker | Impact | Workaround |
|---------|--------|-----------|
| **Structured JSON output** | Resolved on the `stru` branch. Activities now output zone-based JSON (`zones: dict[str, Zone]`) with image blocks (`{type: "image", kind: "content"}`). Image system can integrate directly with zone schemas — no longer a blocker. |

No remaining blockers. Everything can proceed independently.

---

## Makefile Targets

```makefile
# Start Qdrant for local dev
qdrant:
	docker run -d --name qdrant -p 6333:6333 -p 6334:6334 \
		-v qdrant_data:/qdrant/storage qdrant/qdrant:latest

# Initialize Qdrant collections
qdrant-init:
	python -m IA.services.image_search.qdrant_cache --init
```

---

## Environment Example

```bash
# .env additions for image system

# REQUIRED — no defaults, must be set
PIXABAY_API_KEY=
IMAGE_BLOB_CONNECTION_STRING=
IMAGE_BLOB_CONTAINER=images-dev

# OPTIONAL — have sensible defaults, override only if needed
# ISTOCK_API_KEY=                   # empty = paid tier disabled (default)
# QDRANT_URL=http://localhost:6333  # default works for local dev
# QDRANT_API_KEY=                   # empty = no auth (default for local dev)
# IMAGE_EMBEDDING_MODEL=gemini-embedding-2-preview
# IMAGE_EMBEDDING_DIMENSIONS=3072
# IMAGE_CACHE_SIMILARITY_THRESHOLD=0.92
# IMAGE_RESULTS_PER_QUERY=5
```
