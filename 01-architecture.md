# 01 — Architecture & Pipeline

**Dependencies:** None (start here)

---

## Problem

Activities are generated as text-only. Teachers spend 10-30 minutes per resource finding, licensing, and formatting images manually.

## Design Principle

Images are resolved **in parallel** with activity generation — not as a post-processing step. The existing workflow (Steps 0-4) is unchanged. A new parallel branch runs alongside Step 5 (activity generation), adding zero latency to the teacher's wait time.

If image resolution fails, activities are still delivered — with a placeholder image so the layout remains intact. Image failures never block the teacher from getting their content.

---

## Pipeline

```
Steps 0-4 (existing, unchanged)
              ↓
    Step 4 output: MasterPromptCollection
              ↓
    ┌───────────────────────────────────────────────┐
    │              Parallel()                       │
    │                                               │
    │  Step 5a: activity_generation                 │
    │  (existing, unchanged)                        │
    │  Heavy LLM — 10-30s                           │
    │  Generates activity content                   │
    │                                               │
    │  Step 5b: image_resolution                    │
    │  (new, custom function executor)              │
    │  Light LLM (search terms) — 1-3s             │
    │  Stock API fetch + download — 1-3s            │
    │  Upload to Blob Storage                       │
    │                                               │
    │  max_retries=3                                │
    │  skip_on_failure=True                         │
    │  on_error=OnError.skip                        │
    └───────────────────────────────────────────────┘
              ↓
    Frontend receives activities + resolved images
    in a single response (both branches complete)
```

Step 5b finishes in ~3-5s. Step 5a takes 10-30s. The `Parallel()` waits for both — so total time equals Step 5a time. **Zero added latency.**

---

## Data Flow

```
1. MasterPromptCollection (Step 4 output)
   Contains per-activity: activity_type_id, activity_name, subject,
   grade, strand, sub_strand, teacher_request, curriculum_descriptors

2. Search Term Generation (light LLM, single batch call)
   MasterPrompt context → light LLM → ImageSearchTerms per activity
   Fields: search_terms[], image_style, alt_text

3. Stock API Search
   search_terms + image_style hint → chosen stock API
   (provider not yet finalised — see 03-stock-apis.md for evaluation criteria)
   image_style used as a filtering hint, not a routing signal between APIs

4. Qdrant Cache Check (threshold 0.92+)
   embed(search_terms + context) vs stored approved images
     → hit:  return cached blob_url (zero external API call)
     → miss: proceed to stock API

5. Stock API Fetch
   Query with search_terms → 5 results per activity
   Download all 5 → upload to Azure Blob Storage

6. Response Assembly
   Return resolved images alongside activities
   Each activity gets: [5 image alternatives with blob_urls]
   Teacher sees default (first), can cycle through others

7. Teacher Review (async, after delivery)
   Approve → embed image (Gemini Embedding 2) → store in Qdrant
   Reject  → discard, optionally re-search
```

---

## Image Lifecycle: From Stock API to Curated Cache

This is the full journey of an image through the system. Understanding this flow is essential — it explains **why** we embed only on approval, and how the cache builds itself over time.

### Phase 1: Fetch (during workflow, automatic)

```
Stock API returns 5 images → downloaded → stored in Azure Blob Storage
```

At this point the images are just files in Blob. They are **not** embedded, **not** in the vector cache, **not** searchable. They're temporary candidates waiting for teacher evaluation.

**Why not embed now?** Embedding costs compute (Gemini Embedding 2 API call per image). If we embed all 5 and the teacher rejects 4, we wasted 80% of the embedding budget. Worse — rejected images would pollute the cache with bad matches.

### Phase 2: Teacher Review (after delivery, manual)

```
Teacher sees the image → keeps it (approve) or rejects it
```

This happens in the frontend after the activity is delivered. The teacher cycles through up to 5 alternatives and picks one — or rejects all and triggers a re-search.

### Phase 3: Embed (on approval only, async)

```
Teacher approves → image bytes downloaded from Blob
                 → embedded with Gemini Embedding 2 (image + educational context)
                 → vector stored in Qdrant with metadata (subject, grade, source_api, etc.)
```

**Only approved images enter the cache.** This means:

- Every image in the vector cache has been validated by a teacher
- The cache starts empty and grows organically through teacher usage
- Cache quality is high from day 1 — no junk, no rejected images
- Over time, common searches (Year 4 fractions, Year 6 food chains) get instant cache hits

### Phase 4: Reuse (future queries, automatic)

```
New query → search_terms embedded as text
         → compared against cached image vectors (cosine similarity)
         → match above 0.92 threshold? → return cached image instantly
         → no match? → fetch from stock API (back to Phase 1)
```

The cache acts as a **learning layer**. The more teachers use the system, the better it gets — without any manual curation.

### Why this order matters

| Alternative | Problem |
|-------------|---------|
| Embed everything on fetch | Wastes compute on rejected images. Pollutes cache with bad matches. |
| Never embed, always fetch | Stock API cost grows linearly forever. No learning. Repeated queries hit external API every time. |
| Manual curation by admin | Doesn't scale. Requires dedicated person. Bottleneck. |
| Embed on fetch, delete on reject | Complex. Race condition between embedding and rejection. Cache cleanup is hard. |

The approve-then-embed flow is the simplest approach that produces a high-quality, self-growing cache.

### Same lifecycle for LLM-generated images (post-MVP)

When LLM image generation (Nano Banana Pro 2) ships, the lifecycle is identical — only the source changes:

```
Stock image:         Stock API → Blob → teacher approves → embed → images_stock collection
LLM-generated image: Nano Banana Pro 2 → Blob → teacher approves → embed → images_generated collection
```

Same Blob storage, same teacher review, same embedding process. The only difference is which vector collection the approved image ends up in. This keeps stock photos and generated images separated — they have different quality characteristics and should never be mixed in search results.

---

## Future: Structured JSON Output

Once the structured JSON output feature ships (activities as `sections: list[Section]` instead of `content: str`), the activity generator will emit `{type: "image", search_terms: [...]}` directly in its output. At that point, Step 5b simplifies to image resolution only (no search term LLM needed — the terms come from the activity itself).

The current parallel approach works now and transitions cleanly to that model.

---

## Agno Workflow Integration

```python
from agno.workflow.parallel import Parallel
from agno.workflow.step import Step, OnError

# Existing step — unchanged
activity_generation_step = Step(
    name="activity_generation",
    description="[async, llm] Generate activities in parallel using master prompts",
    executor=generate_activities_async,
)

# New step — image resolution
image_resolution_step = Step(
    name="image_resolution",
    description="[async, I/O] Resolve images for activities via stock API",
    executor=resolve_images_for_activities,
    max_retries=3,
    skip_on_failure=True,
    on_error=OnError.skip,
)

# In get_workflow():
workflow = Workflow(
    steps=[
        # ... Steps 0-4 unchanged ...
        Parallel(
            activity_generation_step,
            image_resolution_step,
            name="generation_with_images",
        ),
    ],
)
```

### Image Resolution Executor

```python
async def resolve_images_for_activities(step_input: StepInput) -> StepOutput:
    """
    Custom function step. Runs in Parallel() with activity_generation.
    Reads MasterPrompts from Step 4, generates search terms, resolves images.
    """
    # 1. Read master prompts from Step 4
    mp_step = step_input.get_step_output("master_prompt_builder")
    prompts = parse_master_prompts(mp_step.content)

    # 2. Generate search terms (light LLM, single batch call)
    search_terms_batch = await generate_search_terms_batch(prompts)

    # 3. Resolve each image independently (Qdrant cache → stock API)
    results = await asyncio.gather(
        *[resolve_single_image(terms) for terms in search_terms_batch],
        return_exceptions=True,  # one failure doesn't kill others
    )

    # 4. Filter: keep resolved, log failed
    resolved = [r for r in results if not isinstance(r, Exception)]
    failed = [r for r in results if isinstance(r, Exception)]
    if failed:
        logger.warning(
            f"Image resolution: {len(failed)} failed, {len(resolved)} succeeded"
        )

    return StepOutput(content=resolved)
```

---

## Image Sources (3 categories)

| Source | Pipeline | Qdrant Collection | MVP? |
|--------|----------|-------------------|------|
| **Stock API** (Pixabay, iStock) | Request-time: search terms → API → Blob | `images_stock` | Yes |
| **LLM Generated** (Nano Banana Pro 2) | Request-time: specific cases needing custom visuals | `images_generated` | Designed for |
| **LLM Generated** (Nano Banana Pro 2) and **Curated Sources** are separate categories for post-MVP. |

Stock and LLM-generated images are **never mixed** in search results. Each gets its own vector collection.

### Future Idea: Curated Source Ingestion

Some educational contexts benefit from images sourced from specific institutions — e.g., Australian history activities could use images from Trove (National Library of Australia) or Museums Victoria.

The idea is a **batch ingestion pipeline** (not request-time) that scrapes specific sites, downloads images, embeds them, and stores them in a dedicated vector collection. This collection would be searched **in addition to** the default stock image collection — giving that context access to curated, domain-specific images that stock APIs don't have.

This is just a future idea, not part of the MVP.

---

## Response Strategy

Agno's `Parallel()` waits for **all** parallel steps to complete before yielding the final output. Since image resolution (~3-5s) finishes well before activity generation (~10-30s), the teacher receives everything together.

No two-phase SSE streaming. No placeholder loading states. Activities arrive with images already resolved.

If image resolution is the slower branch (edge case — very slow stock API), `skip_on_failure` ensures the workflow doesn't hang. After `max_retries=3`, images are skipped and activities are delivered alone.
