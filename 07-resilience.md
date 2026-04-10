# 07 — Resilience & Error Handling

**Dependencies:** [01-architecture.md](./01-architecture.md)

---

## Purpose

Every failure mode must degrade gracefully. The teacher always gets their activities. When image resolution fails, a **placeholder image** is embedded so the activity layout remains intact — the teacher can trigger a re-search later.

---

## Design Principle

```
Activity generation must NEVER fail because of the image system.
Activity generation must NEVER be delayed because of the image system.
```

This is enforced at every layer through Agno-native resilience features and defensive async patterns.

---

## Resilience Layers

Four layers, from outermost to innermost:

```
Layer 1: Agno Step         — skip_on_failure, max_retries
  Layer 2: Model            — retries on 429/5xx, exponential backoff
    Layer 3: Per-image      — asyncio.gather(return_exceptions=True)
      Layer 4: Per-API call — httpx timeout, try/except per provider
```

---

### Layer 1: Agno Step — `image_resolution`

```python
Step(
    name="image_resolution",
    executor=resolve_images_for_activities,
    max_retries=3,
    skip_on_failure=True,
    on_error=OnError.skip,
)
```

| Param | Value | Meaning |
|-------|-------|---------|
| `max_retries` | `3` | 4 total attempts (1 initial + 3 retries). Retries are immediate (no delay at step level). |
| `skip_on_failure` | `True` | After all retries exhausted → return empty `StepOutput(success=False)` instead of raising. |
| `on_error` | `OnError.skip` | Workflow continues — activities delivered with placeholder images. |

**Result:** If the entire image resolution step crashes 4 times, the `Parallel()` block still completes. Activities from Step 5a are delivered with placeholder images. Teacher can trigger a re-search for any activity later.

---

### Layer 2: Model — Search Term LLM

```python
model = get_step_model(
    "image_search_terms",
    retries=2,
    delay_between_retries=1,
    exponential_backoff=True,
)
```

| Param | Value | Meaning |
|-------|-------|---------|
| `retries` | `2` | 3 total attempts for the LLM call |
| `delay_between_retries` | `1` | 1 second initial delay |
| `exponential_backoff` | `True` | Delays: 1s, 2s |

**What's retried:** Transient errors — HTTP 429 (rate limit), 500, 502, 503, 504.

**What's NOT retried:** Non-transient errors — 400 (bad request), 401 (auth), 413 (context too long). These fail immediately.

**Result:** If the LLM provider is temporarily overloaded, the search term generation retries transparently. If the model is fundamentally broken (auth expired, context overflow), it fails fast and Layer 1 catches it.

---

### Layer 3: Per-Image — Independent Resolution

```python
results = await asyncio.gather(
    *[resolve_single_image(terms) for terms in search_terms_batch],
    return_exceptions=True,
)

resolved = [r for r in results if not isinstance(r, Exception)]
failed = [r for r in results if isinstance(r, Exception)]
```

**Result:** If 5 activities need images and 1 fails (e.g., Pixabay timeout for that specific query), the other 4 succeed. The failed activity gets no image. No cascade failure.

---

### Layer 4: Per-API Call — HTTP Client

```python
async def pixabay_search(terms: ImageSearchTerms) -> list[StockImageResult]:
    try:
        async with httpx.AsyncClient(timeout=10.0) as client:
            response = await client.get(PIXABAY_URL, params=params)
            response.raise_for_status()
            return _parse_pixabay_response(response.json())
    except httpx.TimeoutException:
        logger.warning(f"Pixabay timeout for: {terms.search_terms}")
        return []
    except httpx.HTTPStatusError as e:
        logger.warning(f"Pixabay HTTP {e.response.status_code}: {terms.search_terms}")
        return []
    except Exception as e:
        logger.error(f"Pixabay unexpected error: {e}")
        return []
```

**Result:** Each stock API call has a 10-second timeout. On any failure, returns empty list. The search router then tries the fallback tier (e.g., Pixabay fails → iStock).

---

## Failure Scenarios

| Scenario | Layer | Outcome |
|----------|-------|---------|
| Search term LLM provider down | Layer 2: model retries (3 attempts) → Layer 1: step retries (4 attempts) → skip | Activities delivered with placeholder images |
| Pixabay API down | Layer 4: returns empty → search router tries iStock | Images from iStock |
| Pixabay AND iStock down | Layer 4: both return empty → Layer 3: `resolve_single_image` returns empty set | Activities delivered with placeholder images |
| One image download fails | Layer 3: that image is an exception, others succeed | 4 of 5 alternatives delivered |
| All image downloads fail | Layer 3: all exceptions → empty `ResolvedImageSet` | Activity delivered with placeholder image |
| Blob Storage upload fails | Layer 3: that image is an exception | Remaining images still delivered |
| Qdrant down (cache check) | Layer 4: cache returns None → proceeds to stock API | Images from stock API (cache bypassed) |
| Qdrant down (approval write) | Background task fails silently (logged) | Image approved in PostgreSQL but not cached. Next similar approval will populate cache. |
| Network completely down | Layer 1: all retries fail → skip | Activities delivered with placeholder images |
| Search terms LLM returns invalid JSON | `parse_llm_json` fallback → if fails, empty list | Activities delivered with placeholder images |

---

## Timeouts

| Component | Timeout | Rationale |
|-----------|---------|-----------|
| Search term LLM call | Model provider default (~30s) | Light model should be fast, but allow for cold starts |
| Stock API HTTP request | 10s | Stock APIs typically respond in 1-3s; 10s catches slow responses |
| Image download (per image) | 15s | Large images from iStock can be slow |
| Blob upload (per image) | 15s | Azure Blob is fast but network varies |
| Qdrant query | 5s | Local/sidecar, should be <100ms |
| Total `image_resolution` step | Bounded by `Parallel()` | If Step 5a (activity generation) finishes first, `Parallel()` waits for 5b. If 5b hangs beyond step retries, `skip_on_failure` ends it. |

---

## Logging

Every failure is logged with enough context to diagnose without reproducing:

```python
# Search term generation failure
logger.error(
    f"Search term LLM failed for {len(prompts)} activities: {type(e).__name__}: {e}"
)

# Per-image resolution failure
logger.warning(
    f"Image resolution failed for {terms.activity_type_id}: "
    f"search_terms={terms.search_terms}, style={terms.image_style}, "
    f"error={type(e).__name__}: {e}"
)

# Stock API failure
logger.warning(
    f"Pixabay search failed: terms={terms.search_terms}, "
    f"status={response.status_code}"
)

# Successful resolution summary
logger.info(
    f"Image resolution complete: "
    f"{len(resolved)} resolved, {len(failed)} failed, "
    f"{cache_hits} from cache, {api_fetches} from API"
)
```

No `str(e)` in HTTP responses. All errors logged server-side. Generic messages to client.

---

## Monitoring (Post-MVP)

Metrics to track once the system is in production:

| Metric | Source | Alert threshold |
|--------|--------|----------------|
| Image resolution success rate | PostgreSQL: `COUNT(approved IS NOT NULL) / COUNT(*)` | < 80% |
| Cache hit rate | Qdrant query logs | Informational (grows over time) |
| Stock API error rate | Application logs | > 10% over 5 minutes |
| Average resolution time | Application logs (step timing) | > 5s (should be 1-3s) |
| Cost per week | PostgreSQL: `SUM(cost_usd) WHERE created_at > now() - 7 days` | Budget threshold |
