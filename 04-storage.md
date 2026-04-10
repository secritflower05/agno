# 04 — Storage & Embedding

**Dependencies:** [01-architecture.md](./01-architecture.md)

---

## Purpose

Three storage layers, each with a distinct role:

| Layer | What | When written | Purpose |
|-------|------|-------------|---------|
| **Azure Blob Storage** | Image binary files | On stock API download | Serve images to frontend and PDF export |
| **PostgreSQL** | Usage/audit log | On every image served | Cost tracking, approval rates, analytics |
| **Qdrant** | Embedding vectors + metadata | On teacher approval only | Cache layer for future image reuse |

---

## Azure Blob Storage

All image files stored in Azure Blob Storage. No local filesystem.

### Container Layout

```
images-{environment}/
  └── {image_id}.{ext}

Example:
images-prod/
  ├── a1b2c3d4-e5f6-7890-abcd-ef1234567890.jpg
  ├── f9e8d7c6-b5a4-3210-fedc-ba0987654321.png
  └── ...
```

### Configuration

See [08-config.md](./08-config.md) for all settings. Both `IMAGE_BLOB_CONNECTION_STRING` and `IMAGE_BLOB_CONTAINER` are required with no defaults.

### Implementation

Use `azure-storage-blob` SDK directly in the step executor — no custom wrapper class. This is the standard Agno pattern: plain Python functions doing I/O inside a workflow step executor.

```python
# Inside resolve_single_image() or helper functions:

from azure.storage.blob.aio import BlobServiceClient, ContentSettings

async def upload_to_blob(image_id: str, data: bytes, content_type: str) -> str:
    """Upload image bytes to Azure Blob. Returns the blob URL."""
    client = BlobServiceClient.from_connection_string(settings.IMAGE_BLOB_CONNECTION_STRING)
    container = client.get_container_client(settings.IMAGE_BLOB_CONTAINER)
    ext = _content_type_to_ext(content_type)
    blob_name = f"{image_id}.{ext}"
    await container.upload_blob(
        name=blob_name,
        data=data,
        content_settings=ContentSettings(content_type=content_type),
        overwrite=True,
    )
    return f"{container.url}/{blob_name}"

async def download_from_blob(blob_url: str) -> bytes:
    """Download image bytes. Used for embedding on approval."""
    client = BlobServiceClient.from_connection_string(settings.IMAGE_BLOB_CONNECTION_STRING)
    container = client.get_container_client(settings.IMAGE_BLOB_CONTAINER)
    blob_name = blob_url.split(f"{settings.IMAGE_BLOB_CONTAINER}/")[-1]
    blob = await container.download_blob(blob_name)
    return await blob.readall()
```

**Note:** Agno has `AzureBlobConfig` for reading files into knowledge bases (RAG). That's for ingestion, not for this use case. Here we're writing images to blob storage — use the SDK directly.

### Serving to Frontend

Two options (decide during implementation):

1. **Direct blob URL** — container has public read access. Frontend loads `blob_url` directly. Simplest.
2. **Proxied via FastAPI** — `GET /api/images/{image_id}/file` reads from blob and streams to client. More control (auth, logging), slightly more latency.

For MVP, prefer direct blob URL. Add proxy later if auth is needed.

---

## PostgreSQL — Usage/Audit Log

Lightweight table tracking every image served, regardless of whether the teacher approves or rejects it.

### Table: `image_usage_log`

```python
# IA/database/models.py addition

class ImageUsageLog(Base):
    """Tracks every image served to a teacher. Audit + analytics."""
    __tablename__ = "image_usage_log"

    id = Column(UUID, primary_key=True, default=uuid4)
    image_id = Column(UUID, nullable=False, index=True)
    blob_url = Column(String, nullable=False)

    # Source
    source_api = Column(String, nullable=False)       # "pixabay", "istock", etc.
    source_id = Column(String)                         # Provider's image ID
    source_url = Column(String)                        # Original URL at provider

    # Context
    search_terms = Column(JSONB, nullable=False)       # Terms that found this image
    activity_type_id = Column(String, nullable=False)
    subject = Column(String, nullable=False)
    grade = Column(String, nullable=False)
    image_style = Column(String)                       # "photograph", "diagram", "illustration"
    alt_text = Column(String)

    # Review
    approved = Column(Boolean, nullable=True)          # NULL=pending, True, False
    approved_at = Column(DateTime, nullable=True)

    # Cost
    cost_usd = Column(Float, default=0.0)             # 0 for free APIs

    # Timestamps
    created_at = Column(DateTime, server_default=func.now())
```

**Not a `ReferenceDataMixin` model** — this is operational/transient data, not exportable reference data.


### Written when

| Event | Action |
|-------|--------|
| Image fetched from stock API | Insert row: `approved=NULL` |
| Teacher approves | Update: `approved=True, approved_at=now()` |
| Teacher rejects | Update: `approved=False, approved_at=now()` |

### Queried for

- Cost analytics: `SELECT source_api, SUM(cost_usd) FROM image_usage_log GROUP BY source_api`
- Approval rates: `SELECT source_api, AVG(CASE WHEN approved THEN 1 ELSE 0 END) FROM image_usage_log WHERE approved IS NOT NULL GROUP BY source_api`

---

## Qdrant — Vector Cache

Only **teacher-approved** images are embedded and stored in Qdrant. This ensures the cache contains only validated, high-quality images.

### Vector Store: Qdrant (recommended) vs pgvector (alternative)

**Recommendation: Qdrant.** But pgvector is a viable alternative if the team prefers avoiding a new infrastructure dependency. The architecture is vector-store-agnostic — the cache interface (`qdrant_cache.py`) abstracts the vector store. Swapping Qdrant for pgvector means changing one file, not the pipeline.

| | pgvector | Qdrant |
|--|----------|--------|
| Scaling | Tied to PostgreSQL — competes for CPU/RAM | Independent container, scales separately |
| High-dim vectors (3072) | HNSW works but heavy on PG | HNSW native, optimised for high-dim |
| Payload filtering | SQL WHERE + vector search in same query | Native payload indexes, purpose-built |
| Production at scale | Fine for <100K, painful after | Built for millions |
| Deployment | Already available (pgvector initialised for Agno KB) | New dependency (Docker sidecar) |
| Infra overhead | Zero — uses existing PostgreSQL | New container to manage and monitor |

**If pgvector is chosen:** Use HNSW index (not IVFFlat) for 3072 dimensions. Add a `image_vectors` table with the same payload fields as the Qdrant record. The cache search/write logic stays the same, only the client changes.

### Collections

MVP uses a single collection: `images_stock` — teacher-approved stock photos.

Future collections (when needed):
- `images_generated` — LLM-generated images (Nano Banana Pro 2)
- Curated source collections — images from specific institutions (e.g., Trove), searched alongside the default collection for relevant contexts

### Embedding Strategy — Gemini Embedding 2 (Multimodal)

The key insight: Gemini Embedding 2 can embed **image bytes + text context together** in a single request. The resulting vector captures both visual content and educational meaning.

```python
from google import genai
from google.genai import types

client = genai.Client()

result = client.models.embed_content(
    model="gemini-embedding-2-preview",
    contents=[
        # Image modality — what the image looks like
        types.Part.from_bytes(
            data=image_bytes,
            mime_type="image/png",
        ),
        # Text modality — educational context
        f"{alt_text} | {subject} | {grade} | {', '.join(search_terms)}",
    ],
)

vector = result.embeddings[0].values  # 3072 dimensions
```

**Why both modalities:**
- Image-only: captures visual content but misses "this is for Year 4 fractions"
- Text-only: captures intent but can't match visual similarity
- Both together: "this looks like a pizza AND it's for Year 4 fractions" — much richer matching

### Qdrant Record

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "vector": [3072 float values],
  "payload": {
    "blob_url": "https://storageaccount.blob.core.windows.net/images-prod/a1b2c3d4.jpg",
    "image_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
    "search_terms": ["pizza", "slices", "fractions", "divided", "four"],
    "subject": "Mathematics",
    "grade": "Year 4",
    "image_style": "photograph",
    "source_api": "pixabay",
    "alt_text": "A colourful pizza divided into four equal slices showing quarter fractions",
    "activity_type_id": "worked_example",
    "approval_count": 1,
    "created_at": "2026-03-30T12:00:00Z"
  }
}
```

### Cache Search (at query time)

```python
# IA/services/image_search/qdrant_cache.py

from qdrant_client import AsyncQdrantClient
from qdrant_client.models import Filter, FieldCondition, MatchValue


async def vector_cache_search(
    terms: ImageSearchTerms,
    threshold: float = settings.IMAGE_CACHE_SIMILARITY_THRESHOLD,
) -> ResolvedImage | None:
    """
    Search vector cache for an approved image matching the search terms.
    Returns the best match above threshold, or None (triggers stock API fetch).
    """
    client = AsyncQdrantClient(
        url=settings.QDRANT_URL,
        api_key=settings.QDRANT_API_KEY or None,
    )

    # Embed the query (text-only at search time — we don't have the image yet)
    query_text = f"{terms.alt_text} | {', '.join(terms.search_terms)} | {terms.image_style}"
    query_vector = await embed_text(query_text)

    results = await client.query_points(
        collection_name="images_stock",
        query=query_vector,
        query_filter=Filter(
            must=[
                FieldCondition(key="image_style", match=MatchValue(value=terms.image_style)),
            ]
        ),
        limit=1,
        score_threshold=threshold,
    )

    if results.points:
        point = results.points[0]
        return ResolvedImage(
            image_id=point.payload["image_id"],
            blob_url=point.payload["blob_url"],
            source_api=point.payload["source_api"],
            # ... remaining fields from payload
        )

    return None  # Cache miss → proceed to stock API
```

**Threshold: 0.92+**

High threshold because in education, "similar" isn't good enough. A food chain diagram for Year 6 Australian ecosystems is NOT the same as a food chain for Year 3 marine biology, even though they're semantically close. A bad image match erodes teacher trust faster than a slightly slower response.

### Cache Write (on teacher approval)

```python
async def store_approved_image(
    image: ResolvedImage,
    terms: ImageSearchTerms,
) -> None:
    """
    Embed and store an approved image in Qdrant.
    Called when teacher approves (thumbs up).
    """
    # Download image bytes from Blob for embedding
    image_bytes = await download_from_blob(image.blob_url)

    # Multimodal embedding: image + text context
    vector = await embed_image_with_context(
        image_bytes=image_bytes,
        content_type=image.content_type,
        alt_text=terms.alt_text,
        subject=terms.subject,
        grade=terms.grade,
        search_terms=terms.search_terms,
    )

    # Upsert to Qdrant
    client = AsyncQdrantClient(
        url=settings.QDRANT_URL,
        api_key=settings.QDRANT_API_KEY or None,
    )

    await client.upsert(
        collection_name="images_stock",
        points=[
            PointStruct(
                id=image.image_id,
                vector=vector,
                payload={
                    "blob_url": image.blob_url,
                    "image_id": image.image_id,
                    "search_terms": terms.search_terms,
                    "subject": terms.subject,
                    "grade": terms.grade,
                    "image_style": terms.image_style,
                    "source_api": image.source_api,
                    "alt_text": terms.alt_text,
                    "activity_type_id": terms.activity_type_id,
                    "approval_count": 1,
                    "created_at": datetime.utcnow().isoformat(),
                },
            )
        ],
    )
```

### Cache Growth

The cache is empty on day 1. Every teacher approval adds one image. Over time:

```
Week 1:   ~50 approved images — cache hit rate ~0%
Month 1:  ~500 approved images — cache starts hitting for common topics
Month 6:  ~5,000 approved images — significant hit rate for core subjects/grades
Year 1:   ~20,000+ approved images — majority of common queries served from cache
```

No manual curation needed. The cache curates itself through teacher usage.

### `approval_count` Boost

When the same image is approved by multiple teachers (for different activities with similar context), increment `approval_count` in the Qdrant payload. At search time, use this as a soft boost signal — images with higher approval counts are preferred when similarity scores are close.

---

## Configuration

See [08-config.md](./08-config.md) for all settings related to Blob Storage, Qdrant, embedding, and cache threshold.

---

## File Structure

```
IA/services/image_search/
├── blob_storage.py      # upload_to_blob(), download_from_blob() — plain functions, no wrapper
└── qdrant_cache.py      # vector_cache_search(), store_approved_image()
```
