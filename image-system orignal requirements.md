# Feature Specification: Image System

**Status:** Draft
**Date:** 2026-03-30
**Version:** 2.0
**Architecture ref:** `docs/specs/image-system-architecture.md`

---

## 1. Background — For New Developers

### What is Lessonate?

Lessonate is an AI-powered educational resource generation platform. Teachers provide a request
(topic, year level, curriculum codes, pedagogical approach) and multi-agent Agno workflows generate
structured educational activities. The backend is Python/FastAPI running on the Agno AgentOS
framework, with PostgreSQL for reference data and operational state. The frontend is SvelteKit.
Deployment is Docker on GCP.

### The Block Model

Activities are transitioning from `content: str` (flat markdown) to a structured JSON block model.
Each activity's content is an array of typed sections:

```json
{
  "sections": [
    { "type": "text_block", "content": "...", "text_type": "instructional_anchor" },
    { "type": "table", "columns": [...], "rows": [...] },
    { "type": "response_area", "lines": 3, "style": "lined" },
    { "type": "image", "image_id": "uuid", "kind": "content", "width": "full", "status": "pending" }
  ]
}
```

The `image` block type is how images enter activities. The Image System resolves what `image_id`
points to — ensuring the image exists, is contextually correct, and is approved before export.

### Template and Variant System

Resources are rendered via templates with variants (layout specs per year-level range). Templates
define zones with allowed block types. An image block is permitted in tier zones. A zone may
contain at most one image block. The first template is `tiered_step_up` (three-star vertical
progression).

### Where Images Fit in the Architecture

The Image System adds a new service layer (`IA/services/image_library/`,
`IA/services/image_generation/`) with its own routes (`IA/routes/images.py`), data model (four
new DB tables), and a new workflow step (Step 6). It does not replace any existing component.

### How the System is Split Across Developers

The Image System is built by two developers working in parallel. Each developer owns a distinct
area with a clear boundary defined by shared Pydantic contracts:

| Area | Developer | What it does |
|---|---|---|
| **Area 1 — Image Library** | New developer | Search, storage, approval, admin routes. Self-contained — no Agno workflow knowledge needed. |
| **Area 2 — Workflow Integration** | Experienced developer | Step 6 post-processor, context builder, prompt builder agent. Touches existing Agno workflow. |
| **Area 3 — Generation Gateway** | Both (shared) | Multi-provider, multi-key concurrent image LLM requests. No external dependencies. |

The contract between areas — `ImageSearchRequest` and `ImageResult` — is defined in
`IA/services/image_contracts.py` and agreed before coding starts. See Section 7.

### Two Integration Modes

1. **Integrated (automatic):** Step 6 of the activity generation workflow detects that an image
   is needed, searches the library (Area 1), and if no match, generates one (Area 3). The returned
   `image_id` is embedded in the activity's sections array. Activities stream to the frontend
   first; image metadata follows as a subsequent SSE event.

2. **Standalone (on-demand):** A teacher views a generated activity and triggers image creation,
   modification, or regeneration directly via the frontend API. The same Area 3 gateway handles
   the request regardless of whether it originated from the workflow or the frontend.

### Key Conventions

- All DB models: `IA/database/models.py`. New tables require an Alembic migration.
- DB access: `from IA.database import get_session_context`.
- LLM factory: `from IA.models import get_step_model` for workflow-integrated calls (supports
  per-step model override via Admin UI).
- Image generation uses a separate factory: `from IA.services.image_generation import get_provider`.
- Never hardcode DB credentials. Use `settings.POSTGRES_URL`.
- Never return `str(e)` in HTTP responses. Log server-side, return generic message.
- File storage uses GCS in production, local filesystem in dev — abstracted behind `ImageStorage`.

---

## 2. Problem Statement

### Who has the pain

Teachers using Lessonate to generate educational resources. Every generated activity is text-only.
To use the resource in a classroom, teachers must:

1. Leave Lessonate and search for images (Google Images, stock photo sites, curriculum image banks).
2. Evaluate licensing and appropriateness for the age group.
3. Resize, crop, and format the image for the activity layout.
4. Manually insert the image into their exported document.

This process takes 10–30 minutes per resource and is the primary reason teachers cite for not
using generated resources as-is.

### What it costs

- **Time:** 10–30 minutes per resource, multiplied across 5–15 resources per lesson plan.
- **Quality:** Teacher-sourced images are often generic stock photos with no connection to the
  specific curriculum content, grade-level vocabulary, or pedagogical approach.
- **Adoption:** Teachers who try Lessonate but must manually add images to every output perceive
  the platform as incomplete. Retention suffers.

### What success looks like

**Quantitative:**
- 80%+ of generated activities that would benefit from an image receive one automatically.
- Thinking routine images are reused from the library in 90%+ of cases (no regeneration).
- Teacher approval rate for auto-generated content images exceeds 70% on first attempt.
- Image modification (when needed) resolves in one round in 80%+ of cases.

**Qualitative:**
- Teachers see contextually relevant images in the right place, at the right size, matching the
  educational context of the activity.
- No image ever appears in an exported resource without teacher approval.
- The system is fast enough that image generation does not noticeably delay the pipeline from
  the teacher's perspective.

---

## 3. Feature Overview

The Image System is a search-first, lookup-second, generate-if-needed pipeline that finds or
creates educationally contextual images for activities. It maintains a persistent image library
(PostgreSQL metadata + file storage) that grows over time, making subsequent generations cheaper
and faster.

**Three-tier sourcing strategy:**
1. **Internal library search** — reuse previously approved images from our own library.
2. **External provider lookup** — find authentic primary-source images from external open-licence
   collections (museum archives, national libraries, educational image banks). Critical for
   subjects like history and geography where AI-generated images are inappropriate — historians
   want a real photograph of Lincoln, not a generated one.
3. **AI generation** — when no suitable existing image is found, generate one via image LLM.

**Design principle:** Prefer sources that provide images with structured metadata under open
licence. Image quality includes metadata quality — an image without clear provenance and licence
is lower value than one with it, regardless of visual quality.

Three image types are supported:
- **Type 1 — Content images:** contextual illustrations — sourced from external providers OR
  generated by an image LLM, unique per activity.
- **Type 2 — Thinking routine images:** structured template forms with very high reuse across activities.
- **Type 3 — Whole-activity images:** rendered exports of activity JSON (no LLM involved).

All images require teacher approval before export. The system integrates as Step 6 of the Agno
generation workflow and as a standalone API for post-generation modifications.

**External providers are pluggable.** The system defines a `BaseExternalProvider` abstraction.
Specific providers (likely Australian-focused first) are added via configuration without pipeline
changes. Which providers ship first is not yet decided — the architecture must not hardcode
provider choices.

---

## 4. Image Types Reference

| Property | Type 1: Content Image | Type 2: Thinking Routine Image | Type 3: Whole Activity Image |
|---|---|---|---|
| **Purpose** | Illustrate activity content (diagram, scene, concept visualization) | Structured response form (blank fields for student thinking) | Printable worksheet rendering of the full activity |
| **Source of truth** | Generated per-activity by image LLM | Pre-created library + stored generation prompt | Rendered from activity JSON by rendering service |
| **Reuse characteristics** | Low — contextually unique per activity/grade/subject | Very high — same routine reused across activities | None — unique to its activity instance |
| **Prompt strategy** | Dynamic prompt constructed by LLM (`image_prompt_builder` agent) | Stored prompt parameterised with year level — no LLM | No prompt — JSON rendered via HTML/CSS pipeline |
| **Search applicability** | Primary use case — metadata filter + pgvector similarity | Exact match on routine ID + year band | Not applicable — always rendered fresh |
| **Who triggers creation** | Workflow (automatic) or teacher (standalone) | Workflow (automatic), admin (library seeding), teacher (variant) | Teacher (export) or workflow (worksheet activity types) |
| **`kind` in block** | `"content"` | `"thinking_routine"` | `"whole_activity"` |

### Type 1: Content Image

A content image is generated specifically to support the educational content of one activity.
The prompt is not hand-written — it is constructed by an LLM agent (`image_prompt_builder`)
that receives the activity's full educational context and produces an image generation prompt
optimised for the target image LLM.

The prompt builder considers: subject, grade level, curriculum descriptor text, activity content,
teaching approach, and the target age group's visual comprehension level. A Year 4 image uses
simpler visual language than a Year 9 image for the same topic.

Examples:
- A labelled diagram of formal vs informal language registers for Year 4 English.
- A food web illustration for Year 7 Science showing producer-consumer relationships.
- A number line visualisation for Year 2 Mathematics showing skip counting by 5s.

### Type 2: Thinking Routine Image

Thinking routine images are structured visual templates that replace markdown response areas.
They are the image equivalent of a form. Examples: "I Used to Think / Now I Think" (two-column
layout), "See Think Wonder" (three-section layout).

The library is finite and well-defined. Each routine has:
- A canonical ID (e.g., `"see_think_wonder"`)
- A stored generation prompt template with year-level placeholders
- Year-level variants (Year 2 version has larger fields; Year 8 version is more dense)

When the workflow determines that a thinking routine is needed, it searches by routine ID and year
band. If an approved match exists, it is reused immediately. If not, the stored prompt is
parameterised and a new variant is generated. No LLM prompt builder call needed — string
substitution only.

### Type 3: Whole Activity Image

The entire activity is rendered as a printable image. Used for worksheet-style activities
(lab reports, reading scaffolds, graphic organisers). No image LLM is involved — the activity
JSON is rendered via an HTML template and captured by a headless browser (Playwright).

---

## 5. The Core Pipeline

### 5.1 The Shared Contract

Before any development starts, two Pydantic models are defined in `IA/services/image_contracts.py`.
These are the interface between all three areas. Neither developer owns them; both must agree on
any change.

```python
# IA/services/image_contracts.py

class ImageType(str, Enum):
    CONTENT = "content"
    THINKING_ROUTINE = "thinking_routine"
    WHOLE_ACTIVITY = "whole_activity"

class ImageSource(str, Enum):
    LIBRARY = "library"      # returned from internal library search
    EXTERNAL = "external"    # found via external provider lookup (e.g. museum API, open image bank)
    GENERATED = "generated"  # new image from LLM
    RENDERED = "rendered"    # whole activity render

class LicenceStatus(str, Enum):
    OPEN = "open"                       # CC0, public domain — free to use, no attribution needed
    OPEN_ATTRIBUTION = "open_attribution"  # CC-BY — free but must attribute
    EDUCATIONAL_USE = "educational_use"    # rights-cleared for education only
    UNKNOWN = "unknown"                 # source didn't provide clear licence info
    AI_GENERATED = "ai_generated"       # generated by image LLM — no external copyright

class RequestSource(str, Enum):
    WORKFLOW = "workflow"    # called from Step 6 of Agno pipeline
    FRONTEND = "frontend"    # called directly from frontend (modification, standalone)


class ImageSearchRequest(BaseModel):
    """
    Packaged educational context passed between all three areas.
    Assembled by ImageContextBuilder (Area 2) for workflow requests.
    Constructed by API route handlers for frontend requests.
    """
    image_type: ImageType
    request_source: RequestSource
    generation_run_id: Optional[str] = None   # workflow run ID; null for frontend

    subject: str
    grade: str
    year_band: str                             # e.g. "3-4", "7-8"
    curriculum_type_id: str
    curriculum_codes: list[str]
    curriculum_descriptors_text: str
    teaching_approach: str
    teacher_request: str
    activity_type_id: str
    activity_content_snapshot: Optional[str] = None  # null for thinking routines

    thinking_routine_id: Optional[str] = None        # null for content images

    parent_image_id: Optional[str] = None            # null for new generations
    modification_request: Optional[str] = None       # null for new generations


class ExternalImageMetadata(BaseModel):
    """
    Stored on images table for source=external.
    Schema designed to support future LLM-assisted retrieval/selection.
    """
    # Source identification
    external_provider: str              # provider key (config-driven, e.g. "trove", "museums_victoria")
    source_page_url: str                # link to original page at institution
    embed_url: str                      # direct image URL or IIIF manifest
    embed_type: str                     # "iiif" | "direct_url" | "stored_copy"

    # Rights
    licence_code: Optional[str] = None  # raw from source: "CC0", "CC-BY-4.0", etc.
    licence_status: LicenceStatus
    attribution_text: Optional[str] = None  # pre-formatted attribution string

    # Descriptive (rich enough for future LLM-assisted retrieval)
    title: Optional[str] = None
    creator: Optional[str] = None
    date_description: Optional[str] = None     # "circa 1865", "2019-03-15"
    description: Optional[str] = None          # source's own description text
    subject_tags: list[str] = []               # from source metadata
    institution: Optional[str] = None          # "National Library of Australia"

    # Technical
    thumbnail_url: Optional[str] = None
    dimensions: Optional[str] = None           # "1024x768" if known
    content_type: Optional[str] = None         # "image/jpeg"


class ImageResult(BaseModel):
    """
    Returned from Area 1 (library/external hit) or Area 3 (generation).
    Consumed by Area 2 to populate activity sections. Also returned to frontend.
    """
    image_id: str
    image_url: str                   # "/api/images/{id}/file" (local) or embed_url (external)
    status: str                      # always "pending" on creation
    source: ImageSource              # "library" | "external" | "generated" | "rendered"
    kind: str
    width_hint: str = "full"         # "full" | "half" | "third"
    match_score: Optional[float] = None   # cosine similarity if source=library
    generation_id: Optional[str] = None   # FK to image_generations if generated

    # Licence and attribution (populated for all sources)
    licence_status: LicenceStatus = LicenceStatus.AI_GENERATED
    attribution_text: Optional[str] = None    # must display if licence_status=open_attribution
    source_page_url: Optional[str] = None     # link to original for external images

    # External metadata (populated only when source=external)
    external_metadata: Optional[ExternalImageMetadata] = None
```

### 5.2 Pipeline Flow (Happy Path)

```
WORKFLOW (Step 6) or FRONTEND REQUEST
         │
         ▼
ImageContextBuilder (Area 2)
  Assembles ImageSearchRequest from workflow state OR frontend payload
         │
         ▼
┌─────────────────────────────────────────────┐
│  TIER 1: Internal Library Search (Area 1)    │
│  Stage 1: metadata filter                    │
│  Stage 2: pgvector cosine similarity         │
│           (skipped in MVP)                   │
└──────────────────┬──────────────────────────┘
    ┌──────────────┴──────────────┐
    │ HIT                         │ MISS
    ▼                             ▼
  Return                ┌─────────────────────────────────────────┐
  existing              │  TIER 2: External Provider Lookup        │
  ImageResult           │  Searches configured external providers  │
  (source=library)      │  (open-licence image banks, museums,     │
                        │  national libraries)                     │
                        │  Provider-agnostic — pluggable via       │
                        │  BaseExternalProvider                    │
                        └──────────────────┬──────────────────────┘
                            ┌──────────────┴──────────┐
                            │ HIT                      │ MISS
                            ▼                          ▼
                          Store metadata        ImagePromptBuilder (Area 2)
                          + embed reference       • Type 1: LLM agent constructs prompt
                          Return ImageResult      • Type 2: string substitution
                          (source=external)       • Type 3: no prompt (rendering)
                          with licence_status               │
                          + attribution                     ▼
                                              ImageGenerationGateway (Area 3)
                                                Selects provider + API key
                                                Calls provider.generate(prompt)
                                                Stores file via ImageStorage
                                                Writes image_generations audit row
                                                          │
                                                          ▼
                                              ImageLibraryService (Area 1)
                 Writes image record to images table
                 Returns ImageResult
         │
         ▼
Area 2 embeds image_id into activity sections array
  { "type": "image", "image_id": "...", "status": "pending", ... }
```

### 5.3 Search — Metadata Filter (Stage 1)

All conditions are AND. The candidate set feeds into the similarity search (Stage 2):

| Filter | Logic | Rationale |
|---|---|---|
| `image_type` | Exact match | Never return a thinking routine when a content image is needed |
| `curriculum_type_id` | Exact match | Australian curriculum images are not interchangeable |
| `subject` | Exact match | A Science image is not substitutable for English |
| `year_band` | Exact match | Year 3-4 visual complexity differs from Year 7-8 |
| `status` | `IN ('approved', 'pending')` | Never return rejected images |

For thinking routines, an additional filter on `thinking_routine_id` is applied. If this yields
an approved match, return immediately — no vector search needed. This is the expected fast path
for 90%+ of thinking routine requests.

### 5.4 Search — Similarity (Stage 2, post-MVP)

On the filtered candidate set, compute cosine similarity between the request embedding and each
candidate's `search_vector`. The embedding input is:

```
{subject} | {grade} | {curriculum_descriptors_text} | {activity_content_snapshot} | {teacher_request}
```

Pipe-separated to give the embedding model clear field boundaries. Same composite used at index
time and query time.

Threshold: `>= 0.85` (configurable via `settings.IMAGE_SIMILARITY_THRESHOLD`). Educational
content has high specificity — a threshold of 0.85 ensures a genuine match, not topical adjacency.

**MVP note:** Ship Stage 1 (metadata filter) only. Stage 2 (pgvector) is enabled once the library
is large enough for similarity search to be meaningful.

### 5.5 Prompt Construction (Type 1)

When no library match is found, the `image_prompt_builder` Agno agent constructs a generation
prompt. This is an LLM call using `get_step_model("image_prompt_builder", temperature=0.4)`.

The agent receives the full `ImageSearchRequest` educational context and produces:

```python
class ImagePromptOutput(BaseModel):
    generation_prompt: str   # max 2000 chars — sent directly to image LLM
    style_notes: str         # rationale for style choices (audit only)
```

Key agent rules (in `IA/agents/image_prompt_builder/prompts/instructions.md`):
- Match visual complexity to grade level (Year 4: cartoon, friendly, simple labels / Year 9: technical, detailed)
- Align style to teaching approach (explicit instruction = clean labelled diagrams / inquiry-based = open exploratory scenes)
- No significant embedded text — max 5 words per label (prevents misspellings that destroy teacher trust)
- Image must directly illustrate the curriculum descriptor concepts, not generic stock imagery

Example output for "Formal vs informal language, Year 4 English":
```
A clean educational illustration for Year 4 students (ages 9-10) showing the difference
between formal and informal language. Split the image into two halves: left side shows a
student writing a letter to a principal (formal), right side shows the same student texting
a friend (informal). Use speech bubbles with simple example phrases. Bright, friendly
colours. Cartoon style appropriate for primary school. No complex text labels.
```

### 5.6 Thinking Routine Parameterisation (Type 2)

No LLM call. The `ThinkingRoutineDefinition.generation_prompt_template` contains placeholders
substituted at generation time:

```python
prompt = definition.generation_prompt_template.format(
    name=definition.name,
    year_band=request.year_band,
    year_level=request.grade,
    section_count=len(definition.metadata.get("sections", [])),
    section_labels=", ".join(definition.metadata.get("section_labels", [])),
)
```

### 5.7 Whole Activity Rendering (Type 3)

No image LLM involved. Pipeline:
1. Load Jinja2 template from `IA/templates/activity_renders/{template_id}/{variant_id}.html`
2. Render activity JSON into template
3. Capture via Playwright headless browser at 1024px width
4. Store and return PNG bytes

CSS is embedded in the template for consistent cross-environment rendering.

---

## 6. Image Modification Flow

### Trigger

Teacher views an activity with a pending or approved image and wants a change. They provide
natural language: "Make the diagram simpler" or "Add labels to the food web arrows".

### Flow

```
Teacher types modification request
        │
        ▼
POST /api/images/{image_id}/modify
  { "modification_request": "Add labels to the arrows" }
        │
        ▼
System loads original image record
  → retrieves original generation_prompt from image_generations table
        │
        ▼
image_prompt_builder agent — modification mode
  Input:  original_generation_prompt + modification_request + ImageSearchRequest context
  Output: revised generation_prompt (maintains grade-appropriateness constraints)
        │
        ▼
ImageGenerationGateway (Area 3) generates new image
        │
        ▼
New image stored as NEW row in images table
  parent_image_id = original image ID
  version         = original.version + 1
  status          = 'pending'
        │
        ▼
Frontend updates image block to reference new image_id
  Status returns to 'pending' — teacher must re-approve
```

### Versioning

Modified images are new rows, never updates to the original. The `parent_image_id` column creates
a version chain. Why:
- The original may be approved and referenced by other activities (especially thinking routines).
- Full audit trail — every prompt and model version is permanently recorded.
- Rollback — teacher can revert by re-referencing any previous `image_id`.

### Modification for Thinking Routines

Thinking routine modifications create a variant, not a replacement. A modification may produce a
new `thinking_routine_variant_id` (e.g., `"see_think_wonder_cartoon_style"`). *(Open question: PM
to confirm variant scoping.)*

---

## 7. Backend Architecture

The system has three areas with hard boundaries between them.

```
┌─────────────────────────────────────────────────────────────────────┐
│                      EXISTING WORKFLOW (untouched)                   │
│  Step 0 → Step 0.5 → Step 1 → Step 2 → Step 3 → Step 4 → Step 5   │
│  [CAG]    [Focus]   [Meta]  [EdCtx]  [Select] [Prompt] [Generate]  │
└──────────────────────────────────┬──────────────────────────────────┘
                                   │ GeneratedActivities
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│  AREA 2 — Workflow Integration (Developer 2)                          │
│  Step 6: Image Post-Processor                                         │
│  IA/workflows/educational_workflow/image_post_processor/             │
│                                                                       │
│  • ImageContextBuilder — workflow state → ImageSearchRequest          │
│  • image_prompt_builder agent — educational context → gen prompt      │
│  • Step 6 Agno Step — orchestrates search → generate → embed          │
└──────────────────────┬───────────────────────────────────────────────┘
                       │ ImageSearchRequest + generation_prompt
                       ▼
┌──────────────────────────────────────────────────────────────────────┐
│  AREA 3 — Image Generation Gateway (Shared)                           │
│  IA/services/image_generation/                                        │
│                                                                       │
│  • Accepts requests from workflow (internal) AND frontend (external)  │
│  • generate_many() — concurrent asyncio dispatch                      │
│  • APIKeyPool — multiple keys per provider, per-key semaphores        │
│  • Multi-provider factory: OpenAI DALL-E 3, Google Imagen 3           │
│  • Writes: image_generations audit table + file storage               │
└──────────────────────┬───────────────────────────────────────────────┘
                       │ ImageResult
          ┌────────────┴────────────┐
          ▼                         ▼
┌──────────────────┐    ┌──────────────────────────────────────────────┐
│   AREA 2 cont.   │    │  AREA 1 — Image Library (Developer 1)         │
│  Embeds image_id │    │  IA/services/image_library/                   │
│  into sections   │    │                                               │
│  array and       │    │  • ImageSearchService — search before gen     │
│  streams to      │    │  • ImageLibraryService — write/read records   │
│  frontend        │    │  • ImageApprovalService — approve / reject    │
└──────────────────┘    │  • ImageStorage — file storage abstraction    │
                        │  • IA/routes/images.py — all image routes     │
                        └──────────────────────────────────────────────┘
```

### 7.1 Shared Contract (Neither Developer Owns This)

```
IA/services/image_contracts.py   ← ImageSearchRequest, ImageResult, enums
```

Define and agree on this file first. Any change requires both developers.

### 7.2 Area 1 — Image Library Service

**Developer 1 (new developer) owns everything in this area.**

```
IA/
├── services/
│   └── image_library/
│       ├── __init__.py          # Exports public API
│       ├── library.py           # ImageLibraryService  (write / read / soft delete)
│       ├── search.py            # ImageSearchService   (metadata + vector search)
│       ├── approval.py          # ImageApprovalService (approve / reject / audit)
│       └── storage.py           # ImageStorage ABC + LocalImageStorage + GCSImageStorage
│
└── routes/
    └── images.py                # All /api/images/* and /api/admin/images/* routes
```

**ImageLibraryService** (library.py):
```python
def add_image(result, search_request, storage_path, content_type,
              width, height, file_size_bytes, search_vector, session) -> Image
def get_image(image_id, session) -> Image                    # raises 404 if missing
def soft_delete(image_id, session) -> None                   # status → 'deleted'
def list_images(image_type, subject, year_band, status,
                page, per_page, session) -> tuple[list[Image], int]
```

**ImageSearchService** (search.py):
```python
def search(request: ImageSearchRequest, session, threshold=settings.IMAGE_SIMILARITY_THRESHOLD) -> Optional[Image]
    # Stage 1: metadata filter (always)
    # Stage 2: pgvector cosine similarity (post-MVP)
    # Thinking routine shortcut: exact match on (thinking_routine_id, year_band) → skip Stage 2

def compute_search_vector(request: ImageSearchRequest) -> list[float]
    # Embedding input: "{subject} | {grade} | {curriculum_descriptors_text} |
    #                   {activity_content_snapshot} | {teacher_request}"
```

**ImageApprovalService** (approval.py):
```python
def approve(image_id, approved_by, session) -> None           # status → 'approved', writes audit row
def reject(image_id, rejected_by, reason, session) -> None    # status → 'rejected', writes audit row
def get_approval_history(image_id, session) -> list[ImageApproval]
```

**ImageStorage** (storage.py):
```python
class ImageStorage(ABC):
    def store(image_id, data: bytes, content_type) -> str    # returns storage path/key
    def retrieve(image_id) -> tuple[bytes, str]              # bytes + content_type
    def delete(image_id) -> None

class LocalImageStorage(ImageStorage): ...    # dev: settings.IMAGE_STORAGE_PATH/{id}.png
class GCSImageStorage(ImageStorage): ...      # prod: settings.IMAGE_GCS_BUCKET

def get_image_storage() -> ImageStorage:      # factory — reads settings.IMAGE_STORAGE_BACKEND
```

### 7.3 Area 2 — Workflow Integration

**Developer 2 (experienced developer) owns everything in this area.**

```
IA/
├── workflows/
│   └── educational_workflow/
│       ├── workflow.py                    # MODIFIED: add Step 6 import + registration
│       ├── models.py                      # MODIFIED: GeneratedActivity.sections, ImageBlock
│       └── image_post_processor/          # NEW
│           ├── __init__.py
│           ├── step.py                    # Agno Step definition for Step 6
│           └── context_builder.py         # ImageContextBuilder
│
└── agents/
    └── image_prompt_builder/              # NEW Agno agent
        ├── __init__.py
        ├── agent.py                       # get_image_prompt_builder_agent()
        └── prompts/
            └── instructions.md
```

**Step 6 — Image Post-Processor** (step.py):

Added after Step 5 in `workflow.py`. For each `GeneratedActivity` in the output:
1. Check `ActivityType.image_required` (new DB column). Skip if False.
2. Call `ImageContextBuilder.build()` to assemble `ImageSearchRequest`.
3. Call `ImageSearchService.search()` (Area 1).
4. On hit: embed returned `ImageResult.image_id` into activity sections. Done.
5. On miss: call `image_prompt_builder` agent to get `generation_prompt`.
6. Call `ImageGenerationGateway.generate()` (Area 3).
7. Embed returned `ImageResult.image_id` into activity sections.

For maximum throughput, when multiple activities miss the library simultaneously,
Step 6 calls `ImageGenerationGateway.generate_many()` to dispatch all generation
requests concurrently before writing any results back.

**ImageContextBuilder** (context_builder.py):

All data needed for `ImageSearchRequest` is already in workflow state from Steps 1–5.
No new DB reads or LLM calls required.

```python
class ImageContextBuilder:
    def build(
        self,
        workflow_input: WorkflowInput,            # Step 0 input
        meta_prompt_output: MetaPromptStepOutput, # Step 1 output
        generated_activity: GeneratedActivity,    # Step 5 output (one activity)
        image_type: ImageType,
        generation_run_id: str,
    ) -> ImageSearchRequest:
        # Field mapping:
        # subject              ← meta_prompt_output.meta_data.subject
        # grade                ← meta_prompt_output.meta_data.grade
        # year_band            ← derived from grade ("Year 4" → "3-4")
        # curriculum_type_id   ← meta_prompt_output.meta_data.curriculum_type_id
        # curriculum_codes     ← meta_prompt_output.meta_data.curriculum_codes
        # curriculum_descriptors_text ← meta_prompt_output.curriculum_context_text
        # teaching_approach    ← workflow_input.cohortTeachingApproach
        # teacher_request      ← workflow_input.rawTeacherRequest
        # activity_type_id     ← generated_activity.activity_type_id
        # activity_content_snapshot ← generated_activity.content[:500]

    def needs_image(self, activity_type_id: str) -> bool:
        # Reads ActivityType.image_required (new column — see Section 9.5)

    def determine_image_type(self, activity_type_id: str) -> ImageType:
        # Reads ActivityType.default_image_type (new column)
        # e.g. "worked_example" → ImageType.CONTENT
        #      "vocabulary_matrix" → ImageType.THINKING_ROUTINE
```

**Modification prompt** (in agent.py):

```python
def build_modification_prompt(
    original_generation_prompt: str,   # loaded from image_generations table
    modification_request: str,
    context: ImageSearchRequest,       # for educational constraints
) -> str:
    # LLM revises the original prompt while maintaining grade-level appropriateness
```

**Models changes** (models.py):

```python
class GeneratedActivity(BaseModel):
    activity_type_id: str
    activity_name: str
    title: str
    description: str
    sections: list[dict] = Field(description="Block array replacing flat markdown")
    content: str = ""   # kept temporarily during block model migration

class ImageBlock(BaseModel):
    type: str = "image"
    image_id: str
    kind: str           # "content" | "thinking_routine" | "whole_activity"
    status: str = "pending"
    width: str = "full" # "full" | "half" | "third"
    image_url: str
    alt_text: str
    caption: Optional[str] = None
```

### 7.4 Area 3 — Image Generation Gateway (Shared)

**Both developers contribute. No dependency on Area 1 or Area 2 completion.**

```
IA/
└── services/
    └── image_generation/
        ├── __init__.py              # Exports: ImageGenerationGateway, get_provider
        ├── gateway.py               # ImageGenerationGateway
        ├── key_pool.py              # APIKeyPool
        └── providers/
            ├── __init__.py          # get_provider() factory
            ├── base.py              # BaseImageProvider ABC + ProviderResult
            ├── openai.py            # OpenAIImageProvider (DALL-E 3)
            └── google.py            # GoogleImageProvider (Imagen 3)
```

**ImageGenerationGateway** (gateway.py):

```python
class ImageGenerationGateway:

    async def generate(
        self,
        request: ImageSearchRequest,
        generation_prompt: str,
        session: AsyncSession,
    ) -> ImageResult:
        # 1. Select provider + key from APIKeyPool
        # 2. Acquire per-key semaphore (blocks if key is at max concurrency)
        # 3. Call provider.generate(prompt)
        # 4. Store file via ImageStorage
        # 5. Write image_generations audit row
        # 6. Return ImageResult

    async def generate_many(
        self,
        requests: list[tuple[ImageSearchRequest, str]],  # (request, prompt)
        session: AsyncSession,
    ) -> list[ImageResult]:
        # Dispatches all as concurrent asyncio Tasks.
        # Tasks are distributed across available API keys automatically.
        # Results preserve input order.
        # Example: 5 activities → 5 concurrent Tasks → distributed across 3 keys × 3 concurrency = 9 slots
        tasks = [asyncio.create_task(self.generate(req, prompt, session))
                 for req, prompt in requests]
        return await asyncio.gather(*tasks, return_exceptions=False)
```

**APIKeyPool** (key_pool.py):

```python
class APIKeyPool:
    """
    Manages multiple API keys per provider.
    Each key has an asyncio.Semaphore to enforce per-key concurrency limits.
    Key selection: pick the least-busy key (most available semaphore slots).

    Config:
      OPENAI_IMAGE_KEYS=sk-key1,sk-key2,sk-key3
      GOOGLE_IMAGE_KEYS=AIza-key1,AIza-key2
      IMAGE_KEY_MAX_CONCURRENCY=3    # slots per key

    Capacity: 3 keys × 3 concurrency = 9 simultaneous image generations.
    Add more keys to scale without code changes.
    """
    async def acquire(self) -> _KeyEntry  # picks least-busy key + acquires semaphore
    def release(self, key_entry: _KeyEntry) -> None
```

**BaseImageProvider** (providers/base.py):

```python
class BaseImageProvider(ABC):
    @abstractmethod
    async def generate(self, prompt: str, api_key: str, size: str = "1024x1024") -> ProviderResult:
        # Returns raw image bytes + metadata
        # Raises ImageFilteredError if provider content filter refuses
        # Raises ImageGenerationError on timeout, rate limit, API error

@dataclass
class ProviderResult:
    image_bytes: bytes
    content_type: str          # "image/png"
    width: int
    height: int
    model_used: str            # "dall-e-3"
    estimated_cost_usd: float
```

**Provider factory** (providers/\_\_init\_\_.py):

```python
_PROVIDER_REGISTRY = {
    "openai": OpenAIImageProvider,
    "google": GoogleImageProvider,
}

def get_provider(provider_name: str | None = None) -> BaseImageProvider:
    # Mirrors get_model() in IA/models/factory.py
    # Reads settings.IMAGE_PROVIDER if provider_name not given
```

---

## 8. API Endpoints

All routes live in `IA/routes/images.py` (Area 1 developer owns this file).
Modification business logic (loading original prompt, calling prompt builder, calling gateway)
is implemented as a service method by Developer 2 and called from the route handler.

### 8.1 Image Search / Generate

Used by Step 6 workflow integration and by frontend-initiated standalone requests.

```
POST /api/images/search
```

**Request (ImageSearchRequest):**
```json
{
  "image_type": "content",
  "request_source": "workflow",
  "activity_type_id": "reading",
  "activity_content_snapshot": "Compare formal and informal language...",
  "subject": "English",
  "grade": "Year 4",
  "year_band": "3-4",
  "curriculum_type_id": "australian",
  "curriculum_codes": ["AC9EFLA01", "AC9EFLA02"],
  "curriculum_descriptors_text": "Understand that Standard Australian English...",
  "teaching_approach": "CSP-Explicit",
  "teacher_request": "Teach formal vs informal language",
  "thinking_routine_id": null,
  "generation_run_id": "uuid"
}
```

**Response 200 (ImageResult):**
```json
{
  "image_id": "550e8400-e29b-41d4-a716-446655440000",
  "image_url": "/api/images/550e8400-e29b-41d4-a716-446655440000/file",
  "status": "pending",
  "source": "generated",
  "kind": "content",
  "width_hint": "full",
  "match_score": null,
  "generation_id": "uuid-of-generation-record"
}
```

When `source` is `"library"`, `match_score` contains the cosine similarity value and
`generation_id` is null.

**Errors:** `422` invalid request; `500` generation failed (logged server-side, generic message returned)

### 8.2 Standalone Generation

Teacher-initiated image creation outside the workflow.

```
POST /api/images/generate
```

**Request:**
```json
{
  "image_type": "content",
  "activity_id": "uuid-of-activity",
  "custom_prompt": null,
  "context_override": {
    "subject": "English",
    "grade": "Year 4",
    "curriculum_codes": ["AC9EFLA01"]
  }
}
```

If `custom_prompt` is provided, it bypasses the prompt builder agent and goes directly to the
image gateway. If null, the system constructs the prompt from activity context.

**Response 200:** Same shape as `/api/images/search`.

### 8.3 Image Modification

```
POST /api/images/{image_id}/modify
```

**Request:**
```json
{ "modification_request": "Add labels to the arrows in the diagram" }
```

**Response 200:**
```json
{
  "image_id": "new-uuid",
  "image_url": "/api/images/new-uuid/file",
  "status": "pending",
  "source": "generated",
  "parent_image_id": "original-uuid",
  "version": 2,
  "generation_id": "uuid-of-generation-record"
}
```

**Errors:** `404` original not found; `500` generation failed

### 8.4 Approve / Reject

```
POST /api/images/{image_id}/approve
Body: { "approved_by": "teacher-user-id" }

POST /api/images/{image_id}/reject
Body: { "rejected_by": "teacher-user-id", "reason": "Image doesn't match the content" }
```

### 8.5 Image File Delivery

```
GET /api/images/{image_id}/file
```

Returns binary with `Content-Type` header. Supports `ETag` / `If-None-Match` for caching.

### 8.6 Image Metadata

```
GET /api/images/{image_id}
```

Returns full metadata (image_type, status, educational context, versioning, file info).

### 8.7 Admin Routes

```
GET    /api/admin/images/                  # Paginated list (?image_type&subject&year_band&status)
DELETE /api/admin/images/{image_id}        # Soft delete
GET    /api/admin/images/stats             # Reuse rate, cost totals
GET    /api/admin/thinking-routines/       # List routine definitions
POST   /api/admin/thinking-routines/       # Create / update routine definition
```

### 8.8 Whole Activity Render

```
POST /api/images/render-activity
```

**Request:**
```json
{
  "activity_json": { "sections": [...] },
  "template_id": "tiered_step_up",
  "variant_id": "year_3_4",
  "format": "png"
}
```

---

## 9. Data Model

### 9.1 `images` table (Area 1 migration)

```sql
CREATE TABLE images (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    -- Classification
    image_type      VARCHAR(30)  NOT NULL,  -- 'content' | 'thinking_routine' | 'whole_activity'
    kind            VARCHAR(30)  NOT NULL,  -- mirrors image_type (used in block model)
    status          VARCHAR(20)  NOT NULL DEFAULT 'pending',
                                           -- 'pending' | 'approved' | 'rejected' | 'deleted'

    -- Educational context (search + audit)
    subject                    VARCHAR(100),
    grade                      VARCHAR(20),
    year_band                  VARCHAR(10),
    curriculum_type_id         VARCHAR(50) REFERENCES curriculum_types(id),
    curriculum_codes           JSONB,
    curriculum_descriptors_text TEXT,
    teacher_request            TEXT,
    activity_content_snapshot  TEXT,
    activity_type_id           VARCHAR(50),
    teaching_approach          VARCHAR(50),

    -- Thinking routine
    thinking_routine_id VARCHAR(100),

    -- Versioning
    parent_image_id UUID REFERENCES images(id),
    version         INTEGER NOT NULL DEFAULT 1,

    -- Source type
    source          VARCHAR(20)  NOT NULL DEFAULT 'generated',
                                           -- 'library' | 'external' | 'generated' | 'rendered'

    -- Licence and copyright
    licence_status  VARCHAR(30)  NOT NULL DEFAULT 'ai_generated',
                                           -- 'open' | 'open_attribution' | 'educational_use' | 'unknown' | 'ai_generated'
    licence_code    VARCHAR(50),           -- raw from source: "CC0", "CC-BY-4.0", etc. (null for generated)
    attribution_text TEXT,                 -- pre-formatted attribution string (required when licence_status='open_attribution')

    -- External provider metadata (null for generated/rendered images)
    external_provider       VARCHAR(100),  -- provider key: "trove", "museums_victoria", etc.
    source_page_url         VARCHAR(2000), -- link to original page at institution
    embed_url               VARCHAR(2000), -- direct image URL or IIIF manifest
    embed_type              VARCHAR(20),   -- 'iiif' | 'direct_url' | 'stored_copy'
    external_metadata       JSONB,         -- full ExternalImageMetadata for future LLM retrieval

    -- File storage (null for embed_type='iiif' or 'direct_url' — image served from source)
    storage_path    VARCHAR(500),
    content_type    VARCHAR(50)  NOT NULL DEFAULT 'image/png',
    width           INTEGER,
    height          INTEGER,
    file_size_bytes INTEGER,

    -- Search
    search_vector   vector(1536),    -- pgvector IVFFlat index (post-MVP)
    metadata_tags   JSONB,

    -- Audit links
    generation_id   UUID,            -- FK to image_generations (null for external/imported images)
    generation_run_id UUID,          -- FK to generation_runs  (null for standalone)

    created_at      TIMESTAMP NOT NULL DEFAULT now(),
    updated_at      TIMESTAMP NOT NULL DEFAULT now()
);

CREATE INDEX idx_images_type_status       ON images(image_type, status);
CREATE INDEX idx_images_subject_grade     ON images(subject, year_band) WHERE status != 'deleted';
CREATE INDEX idx_images_thinking_routine  ON images(thinking_routine_id, year_band)
    WHERE thinking_routine_id IS NOT NULL;
CREATE INDEX idx_images_curriculum        ON images(curriculum_type_id, subject, year_band);
CREATE INDEX idx_images_parent            ON images(parent_image_id) WHERE parent_image_id IS NOT NULL;
CREATE INDEX idx_images_external          ON images(external_provider, source)
    WHERE source = 'external';
CREATE INDEX idx_images_licence           ON images(licence_status) WHERE licence_status != 'ai_generated';

-- Post-MVP: pgvector index (IVFFlat <100K rows; migrate to HNSW at >50K)
CREATE INDEX idx_images_vector ON images
    USING ivfflat (search_vector vector_cosine_ops) WITH (lists = 100);
```

### 9.2 `image_generations` table (Area 3 migration)

Audit log of every generation attempt. Immutable after creation.

```sql
CREATE TABLE image_generations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    image_id        UUID NOT NULL REFERENCES images(id),

    generation_prompt       TEXT NOT NULL,
    prompt_builder_output   TEXT,           -- full LLM output for debugging

    image_provider  VARCHAR(50)  NOT NULL,  -- 'openai' | 'google'
    image_model_id  VARCHAR(100) NOT NULL,  -- 'dall-e-3' | 'imagen-3'

    educational_context JSONB NOT NULL,     -- full ImageSearchRequest snapshot

    status          VARCHAR(20) NOT NULL,   -- 'success' | 'failed' | 'filtered'
    error_message   TEXT,
    duration_ms     INTEGER,
    estimated_cost_usd DECIMAL(10, 6),

    created_at      TIMESTAMP NOT NULL DEFAULT now()
);
```

### 9.3 `image_approvals` table (Area 1 migration)

```sql
CREATE TABLE image_approvals (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    image_id    UUID NOT NULL REFERENCES images(id),
    action      VARCHAR(20)  NOT NULL,   -- 'approved' | 'rejected'
    performed_by VARCHAR(255) NOT NULL,
    reason      TEXT,                    -- required for rejections
    created_at  TIMESTAMP NOT NULL DEFAULT now()
);
```

### 9.4 `thinking_routine_definitions` table (Area 1 migration)

Reference data for Type 2 templates. String PKs consistent with existing reference data pattern.

```sql
CREATE TABLE thinking_routine_definitions (
    id                         VARCHAR(100) PRIMARY KEY,  -- 'see_think_wonder'
    name                       VARCHAR(255) NOT NULL,
    description                TEXT,
    generation_prompt_template TEXT NOT NULL,              -- {year_band}, {year_level}, {section_labels}
    category                   VARCHAR(50),               -- 'visible_thinking', 'metacognitive'
    metadata                   JSONB,                     -- section_labels, section_count, etc.
    created_at                 TIMESTAMP NOT NULL DEFAULT now(),
    updated_at                 TIMESTAMP NOT NULL DEFAULT now()
);
```

### 9.5 `ActivityType` additions (Area 2 migration)

New columns on the existing `activity_types` table:

```sql
ALTER TABLE activity_types ADD COLUMN image_required           BOOLEAN NOT NULL DEFAULT false;
ALTER TABLE activity_types ADD COLUMN default_image_type       VARCHAR(30);
    -- 'content' | 'thinking_routine' | null
ALTER TABLE activity_types ADD COLUMN default_thinking_routine_id VARCHAR(100)
    REFERENCES thinking_routine_definitions(id);
    -- null unless default_image_type = 'thinking_routine'
```

### 9.6 SQLAlchemy Models

All four new tables are added to `IA/database/models.py`. `ThinkingRoutineDefinition` gets
`ReferenceDataMixin` (it is reference data managed via admin). The other three are operational.

---

## 10. Similarity Search Design

### Why pgvector (not a separate vector DB)

- Already in the stack — Agno uses pgvector for knowledge base vectors.
- No additional infrastructure. PostgreSQL extension, enabled with `CREATE EXTENSION vector`.
- Sufficient performance for expected library size (under 100K images for 2 years).
- Single query: metadata filter AND vector similarity — no round trips.
- Migrate to HNSW index or separate vector DB if scale ever demands it.

### The Search Query

```sql
SELECT
    id,
    1 - (search_vector <=> :query_vector) AS similarity
FROM images
WHERE image_type            = :image_type
  AND curriculum_type_id    = :curriculum_type_id
  AND subject               = :subject
  AND year_band             = :year_band
  AND status                IN ('approved', 'pending')
  AND (:thinking_routine_id IS NULL OR thinking_routine_id = :thinking_routine_id)
ORDER BY search_vector <=> :query_vector
LIMIT 1;
```

The `<=>` operator is pgvector cosine distance. `1 - distance = similarity`.

---

## 11. Configuration

New settings in `IA/config/settings.py`:

```python
# Image generation provider
IMAGE_PROVIDER              = os.getenv("IMAGE_PROVIDER", "openai")   # "openai" | "google"
IMAGE_MODEL_ID              = os.getenv("IMAGE_MODEL_ID", "dall-e-3")

# API key pools — comma-separated, one pool per provider
# Each key gets its own concurrency semaphore
OPENAI_IMAGE_KEYS           = os.getenv("OPENAI_IMAGE_KEYS", "")      # sk-key1,sk-key2,sk-key3
GOOGLE_IMAGE_KEYS           = os.getenv("GOOGLE_IMAGE_KEYS", "")
IMAGE_KEY_MAX_CONCURRENCY   = int(os.getenv("IMAGE_KEY_MAX_CONCURRENCY", "3"))
# Capacity = len(keys) × IMAGE_KEY_MAX_CONCURRENCY
# Default 1 key × 3 = 3 simultaneous; add keys to scale without code changes

# Embedding (for search vectors)
IMAGE_EMBEDDING_MODEL       = os.getenv("IMAGE_EMBEDDING_MODEL", "text-embedding-3-small")
OPENAI_EMBEDDING_KEY        = os.getenv("OPENAI_EMBEDDING_KEY", "")   # can differ from gen keys

# Search
IMAGE_SIMILARITY_THRESHOLD  = float(os.getenv("IMAGE_SIMILARITY_THRESHOLD", "0.85"))

# Storage
IMAGE_STORAGE_BACKEND       = os.getenv("IMAGE_STORAGE_BACKEND", "local")  # "local" | "gcs"
IMAGE_STORAGE_PATH          = os.getenv("IMAGE_STORAGE_PATH", "data/images")
IMAGE_GCS_BUCKET            = os.getenv("IMAGE_GCS_BUCKET", "")

# Limits
IMAGE_MAX_FILE_SIZE_BYTES   = int(os.getenv("IMAGE_MAX_FILE_SIZE_BYTES", str(10 * 1024 * 1024)))
IMAGE_RATE_LIMIT_PER_HOUR   = int(os.getenv("IMAGE_RATE_LIMIT_PER_HOUR", "20"))
```

---

## 12. Approval Workflow

### States

```
          ┌─────────────┐
          │   pending    │  ← Initial state for all new/modified images
          └──────┬───────┘
                 │
         ┌───────┴────────┐
         ▼                ▼
  ┌────────────┐   ┌────────────┐
  │  approved   │   │  rejected  │
  └────────────┘   └─────┬──────┘
                         │  teacher requests modification
                         ▼
                  ┌─────────────┐
                  │   pending    │  ← New image version (chain via parent_image_id)
                  └─────────────┘
```

### Rules

1. **No image appears in any export without `status = 'approved'`.** No exceptions.
2. **Rejected images excluded from search.** Remain in DB for audit only.
3. **Only teachers (or admin) can approve.** `approved_by` must be a valid user ID.
4. **Approval is per-image, not per-activity.** An approved image stays approved across activities.
5. **Modification resets status.** New version starts as `pending`. Original retains its status.
6. **Thinking routine library images.** Even an approved library image starts as `pending` when
   placed in a new activity — the teacher must approve it in their specific resource context.

### Audit Trail

Every approve/reject action creates a row in `image_approvals`. `images.status` is current state;
`image_approvals` is the full history.

### Export Behaviour

| Status | PDF / Word | Rendering |
|---|---|---|
| `approved` | Embedded at block `width` setting | Full image |
| `pending` | Grey placeholder rectangle | "Image pending approval" text |
| `rejected` | Block omitted, content reflows | — |

Export endpoint returns `X-Pending-Images: {count}` header when any images are pending.

---

## 13. Frontend Integration Contract

### Image Block Shape

```typescript
interface ImageBlock {
  type: "image";
  image_id: string;
  kind: "content" | "thinking_routine" | "whole_activity";
  source: "library" | "external" | "generated" | "rendered";
  status: "pending" | "approved" | "rejected";
  width: "full" | "half" | "third";
  image_url: string;     // "/api/images/{id}/file" or external embed URL
  alt_text: string;
  caption: string | null;
  licence_status: "open" | "open_attribution" | "educational_use" | "unknown" | "ai_generated";
  attribution_text: string | null;   // must display when licence_status = "open_attribution"
  source_page_url: string | null;    // link to original for external images
}
```

### Display States

| Status | Behaviour |
|---|---|
| `pending` | Display image with amber overlay/badge "Pending Approval". Show approve/reject/modify buttons. |
| `approved` | Display image normally. Show subtle modify button. |
| `rejected` | Placeholder with "Image rejected" and modify/regenerate button. |

### Licence Display States

| Licence Status | Behaviour |
|---|---|
| `ai_generated` | No licence badge. Standard display. |
| `open` | Small "Open licence" badge. No restrictions. |
| `open_attribution` | Attribution text displayed below image (mandatory). "Source: {institution}" link. |
| `educational_use` | "Educational use only" badge. Export may carry restrictions. |
| `unknown` | **Warning badge: "Licence unverified"**. Teacher must explicitly acknowledge before approving for export. |

### Modification UI

Teacher clicks "Modify" → text input appears (inline or modal) → calls
`POST /api/images/{image_id}/modify` → image block updates to new `image_id` in pending state.

### TypeScript Types

```typescript
interface ImageResult {
  image_id: string;
  image_url: string;
  status: "pending" | "approved";
  source: "library" | "external" | "generated" | "rendered";
  kind: string;
  width_hint: "full" | "half" | "third";
  match_score: number | null;
  generation_id: string | null;
  licence_status: "open" | "open_attribution" | "educational_use" | "unknown" | "ai_generated";
  attribution_text: string | null;
  source_page_url: string | null;
  external_metadata: ExternalImageMetadata | null;
}

interface ExternalImageMetadata {
  external_provider: string;
  source_page_url: string;
  embed_url: string;
  embed_type: "iiif" | "direct_url" | "stored_copy";
  licence_code: string | null;
  licence_status: string;
  attribution_text: string | null;
  title: string | null;
  creator: string | null;
  date_description: string | null;
  description: string | null;
  subject_tags: string[];
  institution: string | null;
  thumbnail_url: string | null;
  dimensions: string | null;
  content_type: string | null;
}

interface ImageMetadata {
  image_id: string;
  image_type: "content" | "thinking_routine" | "whole_activity";
  source: "library" | "external" | "generated" | "rendered";
  status: "pending" | "approved" | "rejected" | "deleted";
  licence_status: "open" | "open_attribution" | "educational_use" | "unknown" | "ai_generated";
  licence_code: string | null;
  attribution_text: string | null;
  source_page_url: string | null;
  external_provider: string | null;
  institution: string | null;
  subject: string | null;
  grade: string | null;
  year_band: string | null;
  curriculum_type_id: string | null;
  curriculum_codes: string[] | null;
  thinking_routine_id: string | null;
  parent_image_id: string | null;
  version: number;
  image_url: string;
  width: number | null;
  height: number | null;
  file_size_bytes: number | null;
  content_type: string;
  created_at: string;
}
```

---

## 14. MVP vs Full Feature

| Capability | MVP | Full Feature |
|---|---|---|
| **Type 1 — Content images** | Search + generate + approve | Yes |
| **Type 2 — Thinking routines** | Library search + reuse only (pre-seeded) | Full generation + variant creation |
| **Type 3 — Whole activity** | No | Yes (requires Playwright infra) |
| **Internal library search** | Metadata filter only (Stage 1) | Hybrid: metadata + pgvector Stage 2 |
| **External provider lookup** | Provider abstraction + 1 AU-focused provider (TBD) | Multiple providers, LLM-assisted selection |
| **Licence & copyright** | `licence_status` on all images, `unknown` warning badge, attribution display | Full copyright workflow per licence type, export restrictions |
| **Prompt builder (LLM)** | Yes — single-shot | Yes + iterative refinement |
| **Image modification** | Yes — single round | Multi-round with conversation history |
| **Approval workflow** | Full approve/reject cycle | Yes + bulk approval |
| **Concurrent generation** | Yes — `generate_many()` from Day 1 | Yes |
| **Multi-key support** | Yes — `APIKeyPool` from Day 1 | Yes |
| **Multi-provider (gen)** | OpenAI DALL-E 3 only | OpenAI + Google Imagen |
| **Storage** | Local filesystem | Local + GCS |
| **Export: PDF** | Approved embedded, pending placeholder | Full export behaviour with licence-aware restrictions |
| **Export: Word** | Deferred | Full export behaviour |
| **Admin: library** | List + filter + delete | Full CRUD + statistics + routine editor |
| **Cost tracking** | Log per generation | Dashboard with spend analytics |
| **Image size options** | 1024×1024 only | Multiple sizes per type |
| **Version history UI** | Current version only | Full history with rollback |
| **LLM-assisted retrieval** | No — keyword/metadata matching only | LLM reasons over external metadata to select best match |

**MVP delivers:** Type 1 content images with metadata-only search, external provider lookup
(1 provider — likely AU-focused), licence tracking with `unknown` warnings, LLM prompt building,
DALL-E 3 generation via multi-key pool, concurrent `generate_many()`, single-round modification,
full approval workflow, PDF export with pending placeholders, basic admin library management, and
workflow integration as Step 6.

---

## 15. Constraints and Rules

1. **Approval required.** No image appears in any exported resource without `status = 'approved'`.

2. **Content safety.** If a generation is refused by the provider's content filter, log in
   `image_generations` with `status = 'filtered'` and return an error. Do not retry automatically.

3. **No text in images.** The prompt builder must not request significant embedded text. Max 5
   words per label. This prevents misspellings that undermine teacher trust.

4. **Attribution and provenance.** Every image must have clear provenance:
   - **Generated images:** must link to `generation_id` (exact prompt and model recorded).
   - **External images:** must store `licence_code`, `licence_status`, `attribution_text`,
     `source_page_url`, and `institution`. Attribution text must be displayed alongside
     `open_attribution` images in the frontend and in exports.
   - Non-negotiable for IP and licensing compliance.

5. **Licence status drives export behaviour.**
   - `open` / `open_attribution` → safe to embed and export. Attribution displayed for `open_attribution`.
   - `educational_use` → embed OK within platform; export may need restrictions (flag in export metadata).
   - `unknown` → **flag to teacher** with a visible warning. Display but warn. Require explicit
     approval before export. Teacher must acknowledge the licence uncertainty.
   - `ai_generated` → standard approval flow, no external copyright concerns.

6. **Copyright acknowledgement.** The system does not assume any external image is freely usable.
   When an external provider does not return clear licence metadata, the image is stored with
   `licence_status = 'unknown'`. The frontend must display a warning badge for `unknown` licence
   images. *(Full copyright handling rules per licence type to be finalised.)*

7. **External provider abstraction.** External image providers are pluggable. The
   `BaseExternalProvider` ABC defines the interface. Specific providers are registered via
   configuration. No provider is hardcoded in the pipeline. *(Which providers ship first is not
   yet decided — likely Australian-focused.)*

8. **Embed by reference preferred.** External images should be embedded by reference (direct URL
   or IIIF manifest) rather than copied into our storage, unless the source requires it or
   reliability concerns dictate a stored copy. The `embed_type` field tracks the strategy per image.

9. **File size limit.** Maximum 10 MB per image. Reject at storage time if exceeded.

10. **Zone placement.** One image block per template zone. The template validator enforces this.
    The activity generator must not place two image blocks in the same zone.

11. **No automatic approval for library reuse.** Even pre-approved thinking routine images start as
    `pending` in each new activity. Teachers see and approve every image in their resource context.

12. **Error sanitisation.** Never return provider error details, API key fragments, or storage paths
    in HTTP responses. Log server-side with `logger.error(f"Context: {e}")`, return generic HTTP 500.

---

## 16. Build Order

```
Week 1 — All
  ├─ Agree and merge image_contracts.py (ImageSearchRequest, ImageResult)
  └─ Write and merge all DB migrations (Area 1, 2, 3 in parallel)

Weeks 1–2 — Parallel
  Developer 1:  ImageStorage (local + GCS) + ImageLibraryService (write/read)
  Developer 2:  ImageContextBuilder (pure mapping, no external deps)
  Both:         APIKeyPool + BaseImageProvider (no external deps)

Weeks 2–3 — Parallel
  Developer 1:  ImageSearchService (Stage 1 metadata only)
                API routes: file delivery, approve, reject, metadata
  Developer 2:  image_prompt_builder agent + prompts/instructions.md
                Step 6 skeleton (calls stubbed Area 3 via interface)
  Both:         OpenAIImageProvider + ImageGenerationGateway.generate()

Weeks 3–4 — Integration
  Developer 2:  Wire Step 6 to real Area 1 search + Area 3 gateway
  Developer 1:  Wire search miss → Area 3 → library write
  Both:         ImageGenerationGateway.generate_many() (concurrent dispatch)

Week 4 — Modification + Export
  Developer 2:  Modification prompt builder (build_modification_prompt)
  Developer 1:  Modification route + export behaviour (pending placeholders)
```
