# Image System — Specification Index

**Status:** Draft
**Date:** 2026-03-30
**Based on:** Original requirements from `docs/specs/image-system.md` (requirements spec)

---

## Overview

Automatic image resolution for generated educational activities. The system finds relevant stock photos for each activity in parallel with generation, adding zero latency. Teachers approve or reject with a single action, building a curated image cache over time.

**Read order:** Start at 01, each doc states its dependencies.

---

## Documents

| # | Document | Purpose | Depends on |
|---|----------|---------|-----------|
| 01 | [Architecture & Pipeline](./01-architecture.md) | How image resolution runs parallel to activity generation via Agno `Parallel()`. Data flow from MasterPrompt → search terms → stock API → Blob → frontend. | — |
| 02 | [Search Term Generation](./02-search-terms.md) | Light LLM prompt template, context variables from Step 4, output schema (`ImageSearchTerms`), batch strategy. | 01 |
| 03 | [Stock API Integration](./03-stock-apis.md) | Provider evaluation criteria, generic search pipeline, API filtering strategy, 5-results-per-query. Provider choice needs hands-on testing. | 02 |
| 04 | [Storage & Embedding](./04-storage.md) | Azure Blob Storage layout, Qdrant collections, Gemini Embedding 2 multimodal strategy, what gets embedded and when. | 01 |
| 05 | [Teacher Review Flow](./05-teacher-review.md) | Approve/reject UX, approval triggers embedding, rejection rules, image modification (re-search). | 03, 04 |
| 06 | [Licensing](./06-licensing.md) | Per-source-API licensing, commercial use in paid SaaS, Enhanced license for iStock, PDF footer strategy. | 03 |
| 07 | [Resilience & Error Handling](./07-resilience.md) | Agno `max_retries`, `skip_on_failure`, model-level retries, per-image `asyncio.gather(return_exceptions=True)`. | 01 |
| 08 | [Configuration & Dependencies](./08-config.md) | New settings, required API keys, infrastructure deps (Qdrant, Blob), blockers (structured JSON output feature). | All |
| 09 | [MVP Scope & Out-of-Scope](./09-scope.md) | What ships first vs what's designed for later. Explicit exclusions with rationale. | All |

---

## Dependency Graph

```
01-architecture (no deps)
  ├── 02-search-terms
  │     └── 03-stock-apis
  │           └── 06-licensing
  ├── 04-storage
  │     └── 05-teacher-review (also depends on 03)
  └── 07-resilience

08-config ← all
09-scope  ← all
```

---

## Image Sources

| Source | Vector Collection | MVP? |
|--------|-------------------|------|
| Stock API (provider TBD) | `images_stock` | Yes |
| LLM Generated (Nano Banana Pro 2) | `images_generated` | Designed for |

**Future idea:** Curated source ingestion (e.g., Trove, Museums Victoria) — batch pipeline to scrape specific sites and store in a dedicated collection, searched alongside the default collection for relevant contexts. Not planned, just an architectural possibility.

---

## Key Decisions Log

| Decision | Rationale |
|----------|-----------|
| Image resolution runs parallel to activity generation | No added wait time for teachers. Images resolve while activities generate. |
| Stock photo search as primary, Nano Banana Pro 2 for generation (post-MVP) | Cheaper, faster, real photos > AI illustrations for most educational contexts. LLM generation reserved for specific cases where no stock photo exists. |
| Qdrant as recommended vector store | Independent scaling, optimised for high-dim vectors (3072), doesn't compete with PostgreSQL for resources. **Alternative:** pgvector avoids a new infrastructure dependency — viable if the team prefers keeping everything in PostgreSQL. The architecture is vector-store-agnostic; swap the client in `qdrant_cache.py` without changing anything else. |
| Embed only on teacher approval | Don't waste compute on rejected images; cache quality is high from day 1 |
| 5 alternatives per query | Teacher choice > single "best guess"; aligns with proven competitor pattern |
| `skip_on_failure=True` | Image failures never block activity delivery. Fallback: embed a placeholder image so the activity layout remains intact. |
| Blob Storage only (no local filesystem) | Azure Container Apps has ephemeral disk; prod must use Blob |
| Separate vector collections per source type | Stock photos and AI-generated images have different quality signals; never cross-contaminate search results |

---

## File Structure (Proposed)

```
IA/
├── services/
│   └── image_search/
│       ├── __init__.py            # Exports: resolve_images_for_activities
│       ├── search_terms.py        # Light LLM search term generation
│       ├── resolver.py            # Qdrant cache → stock API → Blob upload
│       ├── stock_apis/
│       │   ├── __init__.py        # search_stock_api() + fallback logic
│       │   ├── pixabay.py         # Pixabay API client
│       │   └── istock.py          # iStock API client
│       ├── blob_storage.py        # Azure Blob upload/download
│       ├── qdrant_cache.py        # Qdrant read/write/embed
│       └── models.py             # ImageSearchTerms, ResolvedImage, etc.
├── config/
│   └── settings.py               # + IMAGE_* settings
└── database/
    └── models.py                 # + ImageUsageLog table
```
