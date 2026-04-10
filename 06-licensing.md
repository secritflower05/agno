# 06 — Licensing

**Dependencies:** [03-stock-apis.md](./03-stock-apis.md)

---

## Purpose

Clarify that images sourced from stock APIs can be legally used in a commercial SaaS product that generates educational PDFs sold to teachers via subscription.

The answer is straightforward: **yes, with the correct license tier per provider.**

---

## Our Use Case

1. SaaS platform generates educational activities for teachers
2. Images from stock APIs are embedded into generated activities
3. Teachers view activities in the browser and export as PDFs
4. The SaaS company charges a subscription fee
5. Images are components of educational content, not sold as standalone photos

---

## Legal Classification

The key question: is embedding a stock image in a generated educational PDF...

| Classification | Description | Applies to us? |
|---------------|-------------|---------------|
| **(a) Using the image in a product** | Image enhances your app/website/document | Partially — the image is in our app UI |
| **(b) Item for resale** | Image is delivered as part of a product sold to customers | **Yes — the PDF is a deliverable** |
| **(c) Primary value is the image** | The image itself is the product being sold | No — educational content is the value |

Our case is **(b)**. The image is embedded in a deliverable (PDF) distributed to paying customers. This means:

- **Free providers (Pixabay, Pexels):** Their licenses explicitly allow this. Commercial use in larger works is permitted.
- **Paid providers (iStock):** Standard license is NOT sufficient. **Enhanced license required** because the PDF is an "item for resale."

---

## Per-Provider Licensing

### Pixabay — Free, Commercial Use OK

**License:** Pixabay Content License
**URL:** https://pixabay.com/service/license-summary/

| Question | Answer |
|----------|--------|
| Embed in commercial product? | Yes |
| Embed in PDFs sold to customers? | Yes — image is part of a larger work |
| Attribution required? | No (appreciated but not required) |
| Restrictions | Cannot sell image as standalone stock photo. Cannot use to train AI models. |

**API terms:** Must show "Images provided by Pixabay" in the UI where teachers search/select images. Attribution in exported PDFs is NOT required.

**Verdict:** Fully compliant for our use case. No per-image cost.

---

### Pexels — Free, Commercial Use OK

**License:** Pexels License
**URL:** https://www.pexels.com/license/

| Question | Answer |
|----------|--------|
| Embed in commercial product? | Yes |
| Embed in PDFs sold to customers? | Yes |
| Attribution required? | No (show "Photos provided by Pexels" in search UI) |
| Restrictions | Cannot sell unmodified photos as stock. Cannot imply endorsement by people in photos. |

**API terms:** Must display "Photos provided by Pexels" attribution in the search/selection UI within the app. Not required in exported PDFs.

**Verdict:** Fully compliant. Same as Pixabay.

---

### iStock / Getty — Paid, Enhanced License Required

**License:** Getty Images Royalty Free — Enhanced
**URL:** https://www.istockphoto.com/legal/license-agreement

| Question | Answer |
|----------|--------|
| Embed in commercial product? | Yes (Standard license) |
| Embed in PDFs sold to customers? | **Enhanced license required** |
| Attribution required? | Per license agreement terms |
| Restrictions | Standard license: up to 500,000 reproductions, NOT for items for resale. Enhanced: removes these restrictions. |

**Why Enhanced:** iStock's Standard license covers use in YOUR marketing, website, or app. But a PDF worksheet delivered to a paying customer is an "item for resale." The Enhanced license explicitly covers this.

**Cost implication:** Enhanced license is ~2-3x the Standard price. At scale, negotiate a Platform/SaaS agreement with Getty's enterprise sales team.

**Verdict:** Compliant with Enhanced license. Budget accordingly.

---

### Wikimedia Commons — Free, Per-Image License Check (if used)

Wikimedia is not a confirmed provider for MVP, but if added in the future:

**License:** Varies per image (CC0, CC-BY, CC-BY-SA, Public Domain)
**URL:** https://commons.wikimedia.org/wiki/Commons:Licensing

| Question | Answer |
|----------|--------|
| Embed in commercial product? | Yes for CC0, CC-BY, Public Domain. CC-BY-SA requires share-alike. |
| Attribution required? | Depends on license. CC-BY and CC-BY-SA require attribution. CC0 and PD do not. |
| Restrictions | CC-BY-SA: derivative work must use compatible license. Check per image. |

**Implementation:** Store the specific license code (e.g., `"cc0"`, `"cc-by-4.0"`) from the API response. Display attribution for CC-BY images. Avoid CC-BY-SA (share-alike adds complexity).

---

### LLM-Generated (Nano Banana Pro 2) — Full Ownership

| Question | Answer |
|----------|--------|
| Embed in commercial product? | Yes — you own generated images |
| Attribution required? | No |
| Restrictions | Subject to the generation provider's terms of service |

**Verdict:** No licensing concerns. Generated images are fully owned.

---

### Curated Sources (Trove, Museums Victoria) — Future Idea, Per-Source

| Source | Typical License | Notes |
|--------|----------------|-------|
| **Trove (NLA)** | Mostly public domain, some CC | Check per item. NLA provides license metadata in API. |
| **Museums Victoria** | Mixed — all rights reserved to CC | Must check per item. Many are educational use only. |

**If implemented:** Ingestion pipeline must store license metadata per image. Images with unclear licensing should be excluded from search results.

**Verdict:** Viable but requires per-image license tracking (unlike stock APIs where license is per-provider). Not planned for MVP.

---

## Implementation

### Per-Provider License (not per-image)

For stock APIs (MVP), license is determined by `source_api`:

```python
LICENCE_MAP = {
    "pixabay": "Pixabay License — free commercial use",
    "pexels": "Pexels License — free commercial use",
    "istock": "Enhanced RF — paid commercial distribution",
    "wikimedia": None,  # per-image, stored separately
    "nano_banana_pro_2": "AI-generated — full ownership",
}
```

No per-image license tracking needed for Pixabay, Pexels, or iStock. The license is a property of the source, not the image.

### Non-Stock Sources — Per-Image (future)

If Wikimedia or curated sources are added, store `licence_code` per image in both PostgreSQL and vector payload. Not needed for MVP (stock APIs have per-provider licensing).

### PDF Export Footer

Add a generic attribution line to exported PDFs:

```
Images sourced from licensed stock providers.
```

For Wikimedia CC-BY images, append specific attribution:

```
"Food chain diagram" by [Author] via Wikimedia Commons, CC-BY 4.0
```

This is the export renderer's responsibility, not the image system's. The image system provides `source_api`, `photographer`, and `licence_code` in the image metadata — the export renderer formats the attribution.

---

## Summary

| Provider | License OK? | Cost | Attribution in PDF? | Status |
|----------|------------|------|---------------------|--------|
| Pixabay | Yes (free) | $0 | Generic footer only | Candidate (MVP) |
| Pexels | Yes (free) | $0 | Generic footer only | Candidate (MVP) |
| iStock | Yes (Enhanced RF) | ~$5-12/img | Per agreement | Candidate (MVP) |
| Wikimedia | Yes (CC0/CC-BY only) | $0 | CC-BY needs specific attribution | If needed later |
| Nano Banana Pro 2 | Yes (full ownership) | Generation cost | None | Designed for |
| Curated sources | Per-image check | $0 | Per-source | Future idea |

**Bottom line:** Free providers (Pixabay, Pexels) are fully compliant out of the box. iStock requires Enhanced license (budget for it). Provider choice for MVP is pending evaluation — see [03-stock-apis.md](./03-stock-apis.md). No complex license tracking system needed — `source_api` field covers the licensing.
