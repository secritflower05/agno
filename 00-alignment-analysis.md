# Alignment Analysis: Original Requirements vs Repo Specs

**Original requirements:** `image-system.md` (attached)
**Repo specs:** `docs/specs/image-system/` (01–09)
**Date:** 2026-03-31

---

## Purpose

This document compares the original requirements spec against the repo specs created by the team. It focuses on alignment across the four core conceptual areas — image types, image sources, licence status, and request source — and then summarises other significant divergences.

---

## 1. Image Types

### Original requirements

Defines three formal types, each with a distinct pipeline:

| Type | `kind` value | Source strategy | Prompt strategy |
|---|---|---|---|
| **Content** | `content` | External provider → LLM generation | LLM agent constructs prompt per-activity |
| **Thinking Routine** | `thinking_routine` | Library exact match → string-substitution generation | No LLM — stored template with parameter substitution |
| **Whole Activity** | `whole_activity` | Always rendered fresh | No prompt — Playwright headless render of activity JSON |

Each type has a dedicated code path, DB columns (`thinking_routine_id`, `default_image_type` on `ActivityType`), and explicit search shortcuts.

### Repo specs

No formal image type taxonomy. The specs describe two categories informally:

- **Stock API images** — the primary MVP path (Pixabay, iStock, Pexels)
- **LLM-generated images** — Nano Banana Pro 2, explicitly post-MVP

Thinking routines are mentioned once as a future idea under LLM generation. Whole activity rendering is explicitly called out of scope (`09-scope.md`).

### Alignment verdict: **Divergent**

The repo specs do not implement the image type system. In the original, `image_type` drives search logic, prompt strategy, and DB indexing. In the repo specs, this distinction does not exist — all images follow the same stock API → approve → cache path. The thinking routine and whole activity types are deferred or excluded entirely.

---

## 2. Image Sources

### Original requirements

Defines a formal `ImageSource` enum used throughout the pipeline and returned on every `ImageResult`:

| Value | Meaning |
|---|---|
| `library` | Returned from internal pgvector library search |
| `external` | Found via a pluggable `BaseExternalProvider` (museums, national libraries, open-licence banks) |
| `generated` | New image from LLM (DALL-E 3, Imagen 3) |
| `rendered` | Whole-activity render via Playwright |

External providers are a first-class concept with a full `BaseExternalProvider` ABC, `ExternalImageMetadata` Pydantic model, and per-image `embed_url`, `embed_type`, and `institution` fields. The pipeline explicitly tiers: internal library → external provider → LLM generation.

### Repo specs

Uses a `source_api` string field (e.g., `"pixabay"`, `"istock"`, `"nano_banana_pro_2"`) rather than a formal enum. The pipeline is:

1. **Qdrant cache** — approved images from prior teacher interactions (equivalent to `library`)
2. **Stock API** — Pixabay, Pexels, iStock (loosely equivalent to `external`, but simpler)
3. **LLM generation** — Nano Banana Pro 2, post-MVP

The `BaseExternalProvider` ABC is explicitly called out of scope in `09-scope.md` as over-engineered. Curated institutional sources (Trove, Museums Victoria) are noted as a future idea, not a planned tier.

### Alignment verdict: **Partially aligned, significantly simplified**

The three-tier sourcing concept exists in both. However:
- The repo specs collapse `library` (pgvector match) and `external` (institutional providers) into different mechanisms with no shared abstraction
- `rendered` is out of scope
- The `source_api` string approach replaces the typed enum, meaning source identity is provider-specific rather than pipeline-stage-specific
- Institutional/curated sources are demoted from a planned MVP tier to a future idea

---

## 3. Licence Status

### Original requirements

Defines a formal `LicenceStatus` enum with five values and per-image tracking:

| Value | Meaning | Frontend behaviour |
|---|---|---|
| `open` | CC0, public domain | Standard display, no attribution needed |
| `open_attribution` | CC-BY | Attribution text **mandatory** below image and in export |
| `educational_use` | Rights-cleared for education only | Export restriction flag |
| `unknown` | Source didn't provide clear licence info | **Warning badge required**; teacher must explicitly acknowledge before approving for export |
| `ai_generated` | LLM-generated image | No external copyright concerns |

Every image stores `licence_status`, `licence_code`, and `attribution_text` in the `images` table. Export behaviour is gated on licence status (not just approval status). The `unknown` state triggers a mandatory teacher acknowledgement workflow.

### Repo specs

Licence is treated as a property of the **provider**, not the **image**:

```python
LICENCE_MAP = {
    "pixabay": "Pixabay License — free commercial use",
    "pexels": "Pexels License — free commercial use",
    "istock": "Enhanced RF — paid commercial distribution",
    "nano_banana_pro_2": "AI-generated — full ownership",
}
```

No per-image `licence_status` field. No `open_attribution`, `educational_use`, or `unknown` states. PDF export uses a single generic footer line: `"Images sourced from licensed stock providers."` Attribution is only needed for Wikimedia (future), where `licence_code` would be stored per image.

### Alignment verdict: **Divergent**

This is the largest conceptual gap. The original requires a rich per-image licence state machine with teacher-facing warnings and export gating. The repo specs explicitly exclude this (`09-scope.md`: *"Licence tracking per image — Not needed for stock APIs"*). The simplification is defensible for a stock-API-only MVP, but would need to be revisited if institutional/curated sources (Trove, Museums Victoria, Wikimedia) are added — those require exactly the per-image tracking the original specifies.

---

## 4. Request Source

### Original requirements

Defines a formal `RequestSource` enum:

| Value | Meaning |
|---|---|
| `workflow` | Called from Step 6 of the Agno pipeline (automatic, post-generation) |
| `frontend` | Called directly from the frontend (teacher-initiated modification, standalone generation) |

`request_source` is a required field on `ImageSearchRequest`. Both paths use the same `ImageGenerationGateway`. Standalone frontend generation is a first-class flow — teachers can trigger image creation, modification, or regeneration at any time via `POST /api/images/generate` and `POST /api/images/{image_id}/modify`.

### Repo specs

No `RequestSource` concept. Image resolution is workflow-only in MVP — images are resolved in Step 5b running in parallel with activity generation. The re-search flow (`POST /api/images/re-search`) is the only post-delivery teacher-initiated action. There is no standalone generation endpoint and no image modification endpoint.

### Alignment verdict: **Divergent**

The original treats workflow and frontend as two equal entry points sharing the same pipeline. The repo specs have only the workflow path in MVP, with a limited re-search flow for rejection handling. Teacher-initiated image modification (the `POST /api/images/{image_id}/modify` flow) is not present.

---

## 5. Other Key Divergences

### 5.1 Pipeline architecture

| | Original | Repo specs |
|---|---|---|
| **Integration point** | Step 6 — sequential post-processor after Step 5 | Step 5b — parallel branch alongside Step 5a using `Parallel()` |
| **Latency impact** | Adds time after activity generation | Zero added latency (runs during activity generation) |
| **Failure mode** | Step 6 failure blocks or delays activities | `skip_on_failure=True` — activities always delivered |

The repo specs explicitly list "Post-processor Step 6" as out of scope. This is not a gap — it is a deliberate architectural choice with a clear rationale (zero latency, resilience). The original's Step 6 approach optimises for a complete pipeline; the repo's parallel approach optimises for teacher experience.

### 5.2 Vector store

| | Original | Repo specs |
|---|---|---|
| **Store** | pgvector (already in stack) | Qdrant (recommended); pgvector noted as viable alternative |
| **Embedding model** | `text-embedding-3-small` (1536-dim) | Gemini Embedding 2 multimodal (3072-dim) |
| **Embedding strategy** | Text-only: subject, grade, curriculum descriptors, activity snapshot | Multimodal: image bytes + educational context string |
| **Collection design** | Single `images` table with `search_vector` column | Separate Qdrant collections per source type (`images_stock`, `images_generated`) |

The multimodal embedding strategy in the repo specs (embedding the actual image, not just text describing it) is a meaningful quality improvement over the original's text-only approach. The original's pgvector approach avoids a new infrastructure dependency; the repo specs introduce Qdrant as a new component.

### 5.3 Approval state machine

| | Original | Repo specs |
|---|---|---|
| **States** | `pending`, `approved`, `rejected`, `deleted` | Effectively boolean: approved / not-approved |
| **Initial state** | `pending` for every new image | No pending state — images are unapproved until teacher acts |
| **DB tracking** | Separate `image_approvals` audit table | `image_usage_log` with `approved` boolean and `approved_at` timestamp |
| **Reuse approval** | Even pre-approved library images start as `pending` in a new activity | Approved images build the Qdrant cache; re-searched images go through the same flow |

The original's pending state is meaningful because images are embedded in activities before teacher review. The repo specs deliver 5 alternatives alongside activities — the teacher's selection IS the approval action. The design difference means the state machine complexity of the original is not needed in the repo's architecture.

### 5.4 Image modification and versioning

| | Original | Repo specs |
|---|---|---|
| **Modification flow** | `POST /api/images/{image_id}/modify` — LLM revises prompt, generates new image, creates version chain | Reject → re-search with same or edited search terms → 5 new stock results |
| **Version chains** | `parent_image_id` creates a linked modification history | Not present; explicitly out of scope |
| **Rollback** | Teacher can re-reference any previous `image_id` | Not applicable |

The repo specs' re-search approach is appropriate for stock photos. The original's modification chain is designed for LLM-generated images where a specific prompt needs iterative refinement. This divergence resolves naturally as LLM generation is added post-MVP.

### 5.5 Infrastructure: storage backend

| | Original | Repo specs |
|---|---|---|
| **Dev** | Local filesystem (`IMAGE_STORAGE_PATH`) | Azure Blob Storage (no local filesystem in dev) |
| **Prod** | GCS (`IMAGE_GCS_BUCKET`) | Azure Blob Storage |

The original abstracts storage behind `ImageStorage` ABC (`LocalImageStorage` + `GCSImageStorage`). The repo specs mandate Azure Blob Storage in all environments. This reflects a deployment difference (GCP vs Azure Container Apps) and is not a conceptual misalignment, but both developers need to be aware of the target infrastructure.

### 5.6 Developer model and shared contracts

| | Original | Repo specs |
|---|---|---|
| **Team** | 3 developers, strict area ownership, shared contract file | 1 developer, end-to-end |
| **Contracts** | `ImageSearchRequest` / `ImageResult` in `image_contracts.py` — neither developer owns | No shared contracts needed |
| **Build order** | 4-week structured timeline with integration weeks | Not specified |

The three-area split in the original was designed to parallelise a large build. The repo specs simplify this to a single-developer service, which also removes the need for the formal `ImageSearchRequest`/`ImageResult` contract models. The `ImageSearchTerms` and `ResolvedImage` models in the repo specs are lighter equivalents scoped to the simpler pipeline.

### 5.7 Image captions

| | Original | Repo specs |
|---|---|---|
| **Caption concept** | Not present | Not present |
| **Closest equivalent** | `attribution_text` — legal credit string stored per image | `alt_text` — visual description of the image used for accessibility and vector embedding |
| **Student-facing text** | Not addressed | Not addressed |
| **PDF output** | Attribution in export tied to `licence_status` | Generic footer: `"Images sourced from licensed stock providers."` |

Neither spec addresses captions as a distinct concept. Both conflate two things that serve different purposes in educational content:

- **`alt_text`** describes what the image *is* — its objects, composition, and visual content. It is written for accessibility and as input to the vector embedding. Example: *"A colourful pizza divided into four equal slices on a white plate."*
- **Caption** explains why the image *matters here* — its relevance to the learning objective. It is written for students. Example: *"This image shows how a whole can be split into equal parts — the idea behind fractions."*

The distinction is significant for educational use. An image used for Year 4 fractions and the same image reused for Year 6 ratios would share the same `alt_text` but require different captions. This means caption is a property of the **activity-image pairing**, not of the image itself, and cannot be stored in the Qdrant payload alongside the image vector.

The correct pipeline placement is Step 5b search term generation, where the LLM already holds the full educational context (strand, sub-strand, teacher request, curriculum descriptors, objectives) needed to write a meaningful caption. Adding `caption` to `ImageSearchTerms` costs no additional LLM call and produces a student-facing sentence at the moment of maximum context availability. It is then stored in `image_usage_log` against the specific activity-image pairing, not in Qdrant.

### Alignment verdict: **Gap in both specs**

Neither the original requirements nor the repo specs define captions. The gap is immaterial for stock-only MVP where images are supporting visual aids. It becomes significant as soon as images appear in student-facing export — at that point, displaying an image without a caption explaining its educational purpose is a curriculum design failure, not just a missing feature.

---

## 6. Summary Table

| Concept | Original | Repo specs | Verdict |
|---|---|---|---|
| **Image types** | 3 formal types (content, thinking routine, whole activity) with distinct pipelines | 2 informal categories (stock, LLM-generated); thinking routine and whole activity deferred/excluded | Divergent |
| **Image sources** | 4-value enum (library, external, generated, rendered); external providers are first-class with ABC | `source_api` string; stock APIs primary; curated sources a future idea; rendered out of scope | Simplified |
| **Licence status** | 5-value per-image enum; `unknown` triggers teacher warning; export gated on licence | Per-provider only; no per-image tracking; generic PDF footer | Divergent |
| **Request source** | 2-value enum (workflow, frontend); standalone frontend generation first-class | Workflow-only in MVP; re-search on rejection only | Divergent |
| **Pipeline position** | Step 6 sequential post-processor | Step 5b parallel branch | Architectural choice |
| **Vector store** | pgvector (in-stack) + text embedding | Qdrant + multimodal embedding (image bytes) | Different approach |
| **Approval states** | pending / approved / rejected / deleted | approved boolean | Simplified |
| **Image modification** | Full modify endpoint + version chains | Reject → re-search | Deferred to LLM phase |
| **Storage** | Local dev + GCS prod (abstracted ABC) | Azure Blob always | Infrastructure difference |
| **Team model** | 3 developers + shared contracts | 1 developer | Scope reduction |

---

## 7. Recommendations

1. **Licence status:** The per-provider approach in the repo specs works for stock-only MVP. However, the `licence_status` field and `unknown` warning path from the original should be added before institutional sources (Trove, Museums Victoria, Wikimedia) are introduced. The DB column and enum can be added in the same migration that adds the first curated provider.

2. **Image types:** The `thinking_routine_id` concept and the distinction between content and thinking routine images will be needed once LLM generation ships. The repo specs do not block this — the `source_api` field can route to different collections — but the type system from the original provides cleaner semantics and should be adopted when the post-MVP phase begins.

3. **Request source:** The standalone frontend generation path (`RequestSource.FRONTEND`) is absent from the repo specs. This is acceptable for MVP but will be required when teachers need to trigger image creation or modification outside the workflow. The re-search endpoint provides a partial substitute for stock images.

4. **Multimodal embedding:** The repo specs' use of Gemini Embedding 2 (image bytes + context) is a genuine improvement over the original's text-only vectors. This approach should be adopted in the final implementation regardless of which vector store is chosen.

5. **Infrastructure alignment:** The original assumes GCS; the repo specs assume Azure Blob. Confirm the deployment target before writing storage code. The `ImageStorage` ABC pattern from the original is worth keeping even if Blob is the only backend — it isolates storage from the rest of the service.

---

## 8. Infrastructure Requirements

This section inventories every infrastructure dependency the image system introduces, assesses whether the current environment already provides it, and notes what is needed. It applies the decision to use **pgvector instead of Qdrant** — eliminating the only new service dependency from the repo specs.

### 8.1 Current environment baseline

| Component | Status | Notes |
|---|---|---|
| **PostgreSQL with pgvector** | In stack | `agnohq/pgvector:16` in `docker/docker-compose.yml`. pgvector extension initialised by Agno for knowledge base use. Available in dev and prod. |
| **Azure Blob Storage** | Subscription exists | No container provisioned for images yet. Requires Terraform resource. |
| **Google Gemini API** | In stack | `GOOGLE_API_KEY` already in Secret Manager. Used for existing LLM steps. Gemini Embedding 2 uses the same key. |
| **`get_step_model()` / `StepModelConfig`** | In stack | Image search term LLM step (`image_search_terms`) plugs into the existing per-step model config system — no new infra. |
| **Qdrant** | Not in stack | Repo specs recommend this as the vector store. **Decision: do not add Qdrant. Use pgvector instead** — it is already available and eliminates the only new service dependency. See §8.2. |

---

### 8.2 Vector store: pgvector instead of Qdrant

The repo specs recommend Qdrant but explicitly note pgvector as a viable alternative (`04-storage.md`: *"the architecture is vector-store-agnostic — swapping Qdrant for pgvector means changing one file"*). Given that pgvector is already running in both dev and prod, there is no justification for introducing Qdrant as a new dependency.

| | Qdrant (repo spec) | pgvector (chosen) |
|---|---|---|
| **Availability** | Not in stack — new sidecar container required | Already running (`agnohq/pgvector:16`) |
| **Dev setup** | Docker Compose sidecar + collection init script | Zero — DB already starts with `make dev` |
| **Prod deployment** | New Azure Container App sidecar + persistent volume | Zero — existing PostgreSQL |
| **Terraform** | New `azurerm_container_app` resource + storage volume | No new resource — uses existing DB |
| **HNSW for 3072-dim vectors** | Native, optimised | Supported — use `CREATE INDEX USING hnsw` |
| **Payload filtering** | Native | SQL `WHERE` clause on indexed columns |
| **Scale ceiling** | Higher (purpose-built) | Fine for educational product scale (<100K images) |
| **`approval_count` boost** | Payload field + score weighting | Column on `image_vectors` table + `ORDER BY` |

**Implementation:** Add an `image_vectors` table to PostgreSQL via migration. The `qdrant_cache.py` interface (`vector_cache_search`, `store_approved_image`) is replaced by a pgvector equivalent. No other pipeline code changes.

```sql
-- Migration addition: image_vectors table
CREATE TABLE image_vectors (
    image_id        UUID PRIMARY KEY,
    blob_url        TEXT NOT NULL,
    source_api      TEXT NOT NULL,
    subject         TEXT NOT NULL,
    grade           TEXT NOT NULL,
    activity_type_id TEXT NOT NULL,
    image_style     TEXT NOT NULL,
    alt_text        TEXT NOT NULL,
    caption         TEXT,
    search_terms    JSONB NOT NULL,
    approval_count  INTEGER NOT NULL DEFAULT 1,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    embedding       VECTOR(3072)
);

CREATE INDEX ON image_vectors USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 64);

CREATE INDEX ON image_vectors (image_style);
CREATE INDEX ON image_vectors (subject, grade);
```

---

### 8.3 Required infrastructure additions

| Dependency | What | Current status | Action |
|---|---|---|---|
| **Azure Blob Storage container** | Image file storage (`images-dev`, `images-prod`) | Azure subscription exists; no container for images | Add `azurerm_storage_container` to Terraform. One container per environment. |
| **`IMAGE_BLOB_CONNECTION_STRING` secret** | Blob Storage auth | Not present | Add to Azure Key Vault. Reference in Container App environment via Terraform `secret` block. |
| **`IMAGE_BLOB_CONTAINER` env var** | Container name per environment | Not present | Add to Container App environment in Terraform. Varies: `images-dev` / `images-prod`. |
| **`PIXABAY_API_KEY` secret** | Stock photo search | Not present | Add to Azure Key Vault. Reference in Container App environment via Terraform `secret` block. |
| **`ISTOCK_API_KEY` secret** | Paid stock photo tier (optional) | Not present | Add to Azure Key Vault when Enhanced license is procured. Empty string disables the tier. |
| **`image_vectors` table + HNSW index** | pgvector cache for approved images | Not present | Add via standard migration in `IA/database/`. Runs automatically on startup via `run_migrations()`. No Terraform action. |
| **`image_usage_log` table** | Audit log for every image served | Not present | Add via standard migration. No Terraform action. |

---

### 8.4 No new infrastructure required

| Item | Why not needed |
|---|---|
| **Qdrant** | Eliminated — pgvector covers the use case (see §8.2) |
| **Gemini Embedding 2** | Uses existing `GOOGLE_API_KEY` already in Secret Manager |
| **Search term LLM** | Uses existing `get_step_model()` infrastructure |
| **New Container App** | Image system runs inside the existing app container |
| **New database** | pgvector runs inside the existing PostgreSQL instance |

---

### 8.5 Terraform considerations (Azure)

The image system requires two Terraform additions: Blob Storage and secrets. Everything else is either already provisioned or handled by application-level migration.

**Blob Storage**

```hcl
resource "azurerm_storage_container" "images" {
  for_each             = toset(["dev", "prod"])
  name                 = "images-${each.key}"
  storage_account_name = azurerm_storage_account.main.name
  container_access_type = "private"
}
```

Access type must be `private`. The application serves images to the frontend via blob URL (public read) or a proxied FastAPI endpoint. If direct blob URLs are used, set `container_access_type = "blob"` — but only after confirming no sensitive content will be stored.

**Secrets**

```hcl
resource "azurerm_key_vault_secret" "image_blob_connection_string" {
  name         = "image-blob-connection-string"
  value        = azurerm_storage_account.main.primary_connection_string
  key_vault_id = azurerm_key_vault.main.id
}

resource "azurerm_key_vault_secret" "pixabay_api_key" {
  name         = "pixabay-api-key"
  value        = var.pixabay_api_key   # passed in via Terraform variable, not hardcoded
  key_vault_id = azurerm_key_vault.main.id
}
```

**Container App environment**

The new environment variables must be wired into the Container App definition. Follow the existing pattern for secrets already referenced there (`DB_PASSWORD`, `OPENAI_API_KEY`, etc.):

```hcl
secret {
  name  = "image-blob-connection-string"
  value = azurerm_key_vault_secret.image_blob_connection_string.value
}

secret {
  name  = "pixabay-api-key"
  value = azurerm_key_vault_secret.pixabay_api_key.value
}

# In the container env block:
env {
  name        = "IMAGE_BLOB_CONNECTION_STRING"
  secret_name = "image-blob-connection-string"
}
env {
  name        = "IMAGE_BLOB_CONTAINER"
  value       = "images-${var.environment}"   # "images-dev" or "images-prod"
}
env {
  name        = "PIXABAY_API_KEY"
  secret_name = "pixabay-api-key"
}
```

**Build pipeline**

No changes to the build pipeline are required. The image system is part of the existing application container — no new Docker image, no new build step. The pgvector migration runs automatically on startup via `run_migrations()`. The Blob Storage container is provisioned by Terraform before the first deploy; the application will start cleanly with placeholder images if `PIXABAY_API_KEY` or `IMAGE_BLOB_CONNECTION_STRING` are not yet set (graceful degradation is specified in `07-resilience.md`).

> **Note:** The CI/CD documentation (`docs/deployment/CI-CD-SETUP.md`) references GCP Cloud Run and Cloud Build. These docs predate the move to Azure Container Apps. The Terraform references above assume the Azure Container Apps deployment is the active target. Confirm with the team before applying.
