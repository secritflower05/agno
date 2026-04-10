# 05 — Teacher Review Flow

**Dependencies:** [03-stock-apis.md](./03-stock-apis.md), [04-storage.md](./04-storage.md)

---

## Purpose

Teachers approve or reject images with a single action. Approved images feed the vector cache. Rejected images are discarded.

---

## UX Flow

```
Activity arrives with 5 image alternatives
              ↓
Teacher sees default image (first)
              ↓
    ┌─────────────────────────────────┐
    │                                 │
    │  👍 Keep      → approve         │
    │  ◀ ▶ Cycle   → browse 4 more   │
    │  👎 Reject    → options:        │
    │      ├── Remove image entirely  │
    │      └── Search again           │
    │                                 │
    └─────────────────────────────────┘
```

### Actions

| Action | What happens | Backend |
|--------|-------------|---------|
| **Keep** (thumbs up) | Image stays in the activity. Marked approved. | PostgreSQL: `approved=true`. Embed image → Qdrant. |
| **Cycle** (arrows) | Browse through 4 other alternatives. All 5 already in Blob. | Frontend-only. No API call. No new search. |
| **Keep after cycle** | Teacher picks a different alternative. Same as Keep. | Same as Keep, for the selected image. |
| **Reject all** (thumbs down) | Two options presented: remove image or search again. | See below. |

### Reject → Remove

Teacher doesn't want any image for this activity.

1. PostgreSQL: `approved=false` for all 5 images
2. Image removed from activity (teacher's choice)
3. Blob storage: images remain (for analytics). Cleanup via scheduled job if needed.
4. Nothing stored in Qdrant

### Reject → Search Again

Teacher wants a different image. Triggers a new search.

1. PostgreSQL: `approved=false` for all 5 images
2. Frontend sends a re-search request with the original `activity_type_id`
3. Backend runs the same pipeline: search terms → stock API → 5 new results → Blob
4. Teacher sees 5 new alternatives
5. Optional: teacher can adjust the search terms before re-searching (frontend provides an editable field pre-filled with the original terms)

---

## Approval → Embedding Pipeline

When a teacher approves an image, the following happens asynchronously (does not block the UI):

```
Teacher clicks Keep
        ↓
    1. PostgreSQL: UPDATE image_usage_log SET approved=true, approved_at=now()
        ↓
    2. Download image bytes from Blob Storage
        ↓
    3. Embed via Gemini Embedding 2 (multimodal)
       Input: image_bytes + "{alt_text} | {subject} | {grade} | {search_terms}"
       Output: 3072-dim vector
        ↓
    4. Upsert to Qdrant (images_stock collection)
       Vector + payload (blob_url, subject, grade, source_api, etc.)
        ↓
    5. Image now available for future cache hits
```

Steps 2-5 run in the background. The teacher does not wait for embedding to complete.

### Multiple Approvals — Same Image

If the same blob image is approved by different teachers (for different activities), the Qdrant record is updated:

- `approval_count` incremented
- Payload enriched with additional context (more `activity_type_id` values, broader search terms)
- Vector is NOT re-computed (same image, same embedding)

Higher `approval_count` = stronger signal that this image works well across contexts.

---

## Rejection Rules

| Rule | Rationale |
|------|-----------|
| Rejected images are never stored in Qdrant | Cache only contains teacher-validated images |
| Rejected images remain in Blob (short-term) | Needed for analytics: "what are we fetching that teachers don't want?" |
| Blob cleanup is a scheduled job, not immediate | Avoid blocking the rejection action |
| Re-search uses the same search terms by default | The terms were good — the specific results weren't |
| Teacher can edit search terms on re-search | Gives control without requiring LLM understanding |

---

## API Endpoints

```
POST /api/images/{image_id}/approve
  Body: { "activity_type_id": "worked_example" }
  Response: 200 OK
  Side effect: PostgreSQL update + async Qdrant embed

POST /api/images/{image_id}/reject
  Body: { "activity_type_id": "worked_example" }
  Response: 200 OK
  Side effect: PostgreSQL update

POST /api/images/re-search
  Body: {
    "activity_type_id": "worked_example",
    "search_terms": ["pizza", "fractions", "slices"],  // editable by teacher
    "image_style": "photograph",
  }
  Response: {
    "images": [ ...5 new ResolvedImage objects... ]
  }
  Side effect: New stock API search + Blob upload + PostgreSQL log
```

---

## Image Modification — Stock vs LLM-Generated

Same teacher UX (reject → new options), different backend path:

| Source | On rejection | Re-search/re-generate |
|--------|-------------|----------------------|
| **Stock image** | Mark rejected in PostgreSQL | New stock API query with same or adjusted search terms → 5 new results |
| **LLM-generated** (post-MVP) | Mark rejected in PostgreSQL | Re-generate with adjusted prompt via Nano Banana Pro 2 → new image |

The frontend knows the `source_api` from the image metadata and can show appropriate UI:
- Stock: "Search again" button, editable search terms field
- LLM-generated: "Regenerate" button, editable prompt/description field

---

## Edge Cases

| Case | Behaviour |
|------|-----------|
| Teacher never approves or rejects | Image stays as-is in the activity. `approved=NULL` in PostgreSQL. Not embedded in Qdrant. |
| Same image served to multiple teachers | Each teacher's approval/rejection is independent. `approval_count` tracks across teachers. |
| Stock API returns 0 results | Activity delivered with placeholder image. Teacher can trigger re-search. |
| All 5 images fail to download | `ResolvedImageSet.images` is empty. Activity delivered with placeholder image. |
| Teacher approves, then later wants to change | Re-search flow. Original approval stands in Qdrant (valid for other contexts). |
| Blob storage unavailable during embedding | Embedding fails silently (logged). Image stays approved in PostgreSQL but not in Qdrant. Next approval of similar image will populate cache. |
