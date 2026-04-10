# 03 — Stock API Integration

**Dependencies:** [02-search-terms.md](./02-search-terms.md)

---

## Purpose

Receive `ImageSearchTerms` from the search term LLM, query a stock photo API, download the top 5 results, upload to Azure Blob Storage, and return resolved image URLs.

---

## Approach

**Pick 1-2 stock APIs for MVP and go deep on their filtering capabilities.** Don't spread across many providers — master one service's API params to maximise result quality for educational content.

The stock API choice is **not yet finalised**. It requires hands-on testing: search the same terms on each service's website, compare result quality, then test the API's filtering params to see how much we can improve results programmatically.

### What we're leaning towards

Based on initial research, **iStock** stood out for illustration quality (rich educational content, diagrams, vectors). For free-tier, **Pixabay** has the cleanest license and a simple API. But this needs validation by actually testing the search terms from [02-search-terms.md](./02-search-terms.md) on each platform.

### Candidates to evaluate

| Provider | Strengths | Concerns | Test URL |
|----------|-----------|----------|----------|
| **iStock** | Rich illustrations, educational vectors, mature API (Getty infrastructure) | Paid (Enhanced license ~$5-12/img) | https://www.istockphoto.com/search |
| **Pixabay** | Free, clean license, simple API, photos + some illustrations | Smaller library, fewer educational-specific results | https://pixabay.com/ |
| **Pexels** | Free, good photo quality | Almost no illustrations/diagrams | https://www.pexels.com/search/ |
| **Shutterstock** | Largest library, best multi-keyword search | Expensive, Enhanced license needed | https://www.shutterstock.com/search/ |
| **Freepik** | Outstanding worksheet-style illustrations | Less mature API | https://www.freepik.com/search |

### Evaluation criteria

1. **Search quality with our search terms** — do the first 5 results actually match what the teacher needs?
2. **Filtering capabilities** — can we filter by content type (photo/illustration/vector), orientation, safe search, category?
3. **Educational content depth** — does it have classroom scenes, diagrams, charts, age-appropriate content for Year 1 through Year 10?
4. **API maturity** — rate limits, response format, documentation quality
5. **Cost at scale** — free tier capacity, per-image pricing on paid tier

### Search term test cases (from [02-search-terms.md](./02-search-terms.md))

Use these to evaluate each provider:

```
pizza slices divided four equal parts children learning
Australian primary school students reading classroom discussion
food chain diagram Australian animals ecosystem educational
2D shapes educational poster circle triangle square rectangle children
```

---

## Generic Pipeline (provider-agnostic)

Regardless of which provider is chosen, the pipeline is the same:

```
Vector cache check (approved images, threshold 0.92+)
  → hit: return cached blob_url — zero external API call
  → miss: Stock API search ↓

Stock API search:
  search_terms → API query (with provider-specific filtering)
  → 5 results returned
  → download all 5 → upload to Azure Blob Storage
  → return 5 alternatives to frontend
```

### Search function interface

```python
# IA/services/image_search/stock_apis/__init__.py

async def search_stock_api(
    terms: ImageSearchTerms,
) -> list[StockImageResult]:
    """
    Query the configured stock API with search terms.
    Apply provider-specific filtering (safe search, content type,
    orientation, min resolution, etc.) to maximise result quality.
    Returns up to 5 results.
    """
```

The implementation wraps whichever provider is chosen. If we use two providers (e.g., free + paid fallback), the fallback logic is simple:

```python
results = await primary_search(terms)
if len(results) < 3:
    results += await fallback_search(terms)
return results[:5]
```

### `image_style` as a search hint (not a routing signal)

The `image_style` field (`"photograph"`, `"diagram"`, `"illustration"`) from the search term LLM is a **hint for the API query**, not a routing signal to different providers. How it's used depends on the chosen provider's capabilities:

- If the API has a content type filter (e.g., Pixabay's `image_type`, iStock's `graphical_styles`), map `image_style` to that filter
- If the API doesn't have that filter, append the style as an extra keyword in the search query (e.g., `"food chain diagram educational"`)
- Some providers may not distinguish photos from illustrations well — testing will reveal this

---

## API-Specific Filtering (to explore during implementation)

Each stock API has filtering params that can significantly improve result quality for educational content. These need hands-on testing:

| Filter | Why it matters for education |
|--------|------------------------------|
| **Content type** (photo/illustration/vector) | Diagrams need illustrations, not photos. Classroom scenes need photos, not clipart. |
| **Safe search** | Mandatory for K-12 content. |
| **Orientation** | Most worksheet layouts prefer landscape/horizontal images. |
| **Minimum resolution** | Images must look good in PDF export (~800px minimum width). |
| **Category/topic** | "Education", "Science", "People" categories narrow results significantly. |
| **Exclude keywords** | Remove noise (e.g., exclude "adult", "business" for primary school queries). |
| **Age of people** | Show age-appropriate children (Year 4 ≠ teenagers). Some APIs support this. |
| **Colour** | Match worksheet palette (bright, clean colours for younger years). |

**Action item:** During implementation, test each relevant filter with the 4 search term test cases and document which combination produces the best results.

---

## StockImageResult Model

```python
class StockImageResult(BaseModel):
    """Raw result from a stock API, before download/storage."""
    source_api: str                 # "pixabay", "istock", etc.
    source_id: str                  # API-specific image ID
    source_url: str                 # Original URL at the provider
    download_url: str               # Direct URL to download the image bytes
    title: str                      # Image title/description from provider
    width: int
    height: int
    content_type: str               # "image/jpeg", "image/png", "image/svg+xml"
    tags: list[str]                 # Provider tags/keywords
    photographer: str | None        # Attribution info
    licence_hint: str               # "pixabay_license", "enhanced_rf", etc.
```

---

## Download & Upload Flow

After the stock API returns up to 5 `StockImageResult`s per activity:

```python
async def resolve_single_image(
    terms: ImageSearchTerms,
) -> ResolvedImageSet:
    """
    Full resolution for one activity's images:
    1. Check vector cache
    2. Search stock API
    3. Download all results
    4. Upload to Blob Storage
    5. Return resolved set
    """
    # 1. Vector cache check (see 04-storage.md)
    cached = await vector_cache_search(terms)
    if cached:
        return ResolvedImageSet(
            activity_type_id=terms.activity_type_id,
            images=[cached],
            from_cache=True,
        )

    # 2. Stock API search
    stock_results = await search_stock_api(terms)
    if not stock_results:
        logger.warning(f"No images found for {terms.activity_type_id}")
        return ResolvedImageSet(
            activity_type_id=terms.activity_type_id,
            images=[],
            from_cache=False,
        )

    # 3. Download all concurrently
    downloaded = await asyncio.gather(
        *[download_image(result) for result in stock_results],
        return_exceptions=True,
    )

    # 4. Upload to Blob Storage concurrently
    resolved_images = []
    for result, image_bytes in zip(stock_results, downloaded):
        if isinstance(image_bytes, Exception):
            logger.warning(f"Failed to download {result.source_url}: {image_bytes}")
            continue

        blob_url = await upload_to_blob(
            image_id=str(uuid4()),
            data=image_bytes,
            content_type=result.content_type,
        )

        resolved_images.append(ResolvedImage(
            image_id=str(uuid4()),
            blob_url=blob_url,
            source_api=result.source_api,
            source_id=result.source_id,
            source_url=result.source_url,
            width=result.width,
            height=result.height,
            content_type=result.content_type,
            tags=result.tags,
            photographer=result.photographer,
            licence_hint=result.licence_hint,
            search_terms=terms.search_terms,
            alt_text=terms.alt_text,
            image_style=terms.image_style,
        ))

    return ResolvedImageSet(
        activity_type_id=terms.activity_type_id,
        images=resolved_images,
        from_cache=False,
    )
```

---

## Response Models

```python
class ResolvedImage(BaseModel):
    """Single resolved image, stored in Blob, ready for frontend."""
    image_id: str               # UUID — matches Blob path
    blob_url: str               # Azure Blob Storage URL
    source_api: str             # provider identifier
    source_id: str              # Provider's image ID
    source_url: str             # Original URL at provider
    width: int
    height: int
    content_type: str
    tags: list[str]
    photographer: str | None
    licence_hint: str
    search_terms: list[str]     # Terms that found this image
    alt_text: str               # From LLM — accessibility + embedding
    image_style: str            # "photograph", "diagram", "illustration"


class ResolvedImageSet(BaseModel):
    """All resolved images for one activity."""
    activity_type_id: str
    images: list[ResolvedImage]  # Up to 5 alternatives
    from_cache: bool             # True if served from vector cache
    current_image: int = 0       # Default selection (first)
```

---

## File Structure

```
IA/services/image_search/stock_apis/
├── __init__.py        # search_stock_api() + fallback logic
├── provider.py        # chosen provider client (rename to pixabay.py, istock.py, etc.)
└── models.py          # StockImageResult
```

Keep it simple — one provider file per integration. Add more only if a second provider is needed.
