# 02 — Search Term Generation

**Dependencies:** [01-architecture.md](./01-architecture.md)

---

## Purpose

A light LLM generates image search terms for each activity, using educational context already available from Step 4 (MasterPrompt). This runs as the first phase inside the `image_resolution` executor, before any stock API calls.

---

## Context Source: Step 4 (MasterPrompt)

The search term LLM does **not** wait for activity generation. It reads the MasterPrompt output, which already contains all necessary context assembled from prior steps:

| Field | Source Step | Example |
|-------|-----------|---------|
| `activity_name` | Step 3 (Activity Selection) | "Worked Example" |
| `activity_type_id` | Step 3 | "worked_example" |
| `subject` | Step 1 (MetaPrompt) → `meta_data.subject` | "Mathematics" |
| `grade` | Step 1 → `meta_data.grade` | "Year 4" |
| `strand` | Step 1 → `meta_data.strand` | "Number and Algebra" |
| `sub_strand` | Step 1 → `meta_data.sub_strand` | "Fractions and Decimals" |
| `teacher_request` | WorkflowInput → `rawTeacherRequest` | "Teach fractions using pizza examples" |
| `curriculum_descriptors` | Step 1 → `curriculum_context_text` | "Recognise and represent fractions..." |
| `objectives` | Step 2 (Educational Context) — if available | "Students will identify quarter fractions" |

All of this is packed into `MasterPrompt.user_message` and `MasterPrompt.dependencies`, which are already computed before the `Parallel()` block starts.

---

## Model

Configured via `get_step_model("image_search_terms")` — the same per-step model override system used by all other workflow steps.

- **Configurable in Admin UI** — model provider and model ID can be changed at runtime without redeploying
- Must work with at least **Google (Gemini)** and **OpenAI** providers
- Use a fast, lightweight model — this is a simple structured output task, not complex reasoning
- Single batch call for all activities (~1-3s)
- Model-level retries: `retries=2, delay_between_retries=1, exponential_backoff=True`

A new `StepModelConfig` row will be auto-created on first use (same as existing steps). The admin can then override the provider/model via the Admin UI.

---

## Prompt Template

```
You are an image search specialist for Australian educational resources.

For each activity below, generate search terms optimised for stock photo APIs.

## Activities

{activities_context}

## Rules
- Output 5-8 descriptive keywords per activity
- Keywords should be concrete visual nouns, not abstract concepts
  GOOD: "pizza, slices, divided, four, colourful, plate, table"
  BAD:  "fractions, mathematics, learning objectives, curriculum"
- Include age-appropriate context:
  Year 1-2: "young children", "early primary"
  Year 3-4: "primary school", "children aged 8-9"
  Year 5-6: "upper primary", "children aged 10-11"
  Year 7-10: "secondary school", "teenagers", "high school"
- Include "Australian" where relevant (classroom, school uniform, landscape)
- Choose image_style based on what fits the activity:
  "photograph" — real people, places, objects, classroom scenes
  "diagram" — educational charts, labelled visuals, process flows
  "illustration" — drawn/artistic, cartoon-style educational visuals
- Write alt_text as a natural language sentence describing the ideal image
  This is used for accessibility AND as embedding input for future RAG matching
```

### `{activities_context}` template (filled per activity)

```
### Activity {n}: {activity_name}
- Type: {activity_type_id}
- Subject: {subject}
- Grade: {grade}
- Topic: {strand} > {sub_strand}
- Teacher request: {teacher_request}
- Curriculum: {curriculum_descriptors}
- Objectives: {objectives}
```

---

## Output Schema

```python
from pydantic import BaseModel, Field
from typing import Literal


class ImageSearchTerms(BaseModel):
    """Search terms for one activity's image."""
    activity_type_id: str = Field(
        description="Which activity these terms are for"
    )
    search_terms: list[str] = Field(
        description="5-8 keywords optimised for stock photo API search"
    )
    image_style: Literal["photograph", "diagram", "illustration"] = Field(
        description="Hint for stock API filtering (photo vs illustration vs diagram)"
    )
    alt_text: str = Field(
        description="Natural language description of the ideal image. "
        "Used for accessibility and as embedding input for vector cache."
    )
    # Context fields (passed through from MasterPrompt, not LLM-generated)
    subject: str = Field(description="e.g. 'Mathematics'")
    grade: str = Field(description="e.g. 'Year 4'")


class ImageSearchTermsBatch(BaseModel):
    """Batch output: search terms for all activities in the workflow run."""
    items: list[ImageSearchTerms]
```

Single LLM call → one `ImageSearchTermsBatch` containing terms for all activities. One round-trip, not one call per activity.

The agent uses `output_schema=ImageSearchTermsBatch` + `use_json_mode=True` (per project convention — see MEMORY.md).

---

## `image_style` as a Search Hint

The `image_style` field helps the stock API return better results — it's a **filtering hint**, not a routing signal between providers.

| Style | What it means | How the stock API uses it |
|-------|--------------|--------------------------|
| `"photograph"` | Real photo of people, places, objects | Filter to photos only (if API supports content type filter), or append "photo" to query |
| `"diagram"` | Educational chart, labelled visual, process flow | Filter to illustrations/vectors, or append "diagram" to query |
| `"illustration"` | Drawn/artistic, cartoon-style educational visual | Filter to illustrations/vectors, or append "illustration" to query |

How this maps to specific API parameters depends on the chosen provider. See [03-stock-apis.md](./03-stock-apis.md).

---

## Test Cases

These represent expected LLM output given real workflow context. Use for prompt tuning and API testing.

### Test 1: Worked Example — Mathematics, Year 4

**Input context:**
- Activity: Worked Example (`worked_example`)
- Subject: Mathematics
- Grade: Year 4
- Strand: Number and Algebra > Fractions and Decimals
- Teacher request: "Teach fractions using pizza examples"
- Objectives: "Students will identify and represent quarter fractions"

**Expected output:**
```json
{
  "activity_type_id": "worked_example",
  "search_terms": ["pizza", "slices", "divided", "four equal parts", "children", "learning", "colourful"],
  "image_style": "photograph",
  "alt_text": "A colourful pizza divided into four equal slices showing quarter fractions"
}
```

**Expected image:** Photo of a pizza cut into 4 equal slices, clean background, bright colours, suitable for educational material.

---

### Test 2: Warm Up — English, Year 4

**Input context:**
- Activity: Warm Up (`warm_up`)
- Subject: English
- Grade: Year 4
- Strand: Language > Text structure
- Teacher request: "Teach formal vs informal language in Australian English"
- Objectives: "Students will distinguish formal and informal register"

**Expected output:**
```json
{
  "activity_type_id": "warm_up",
  "search_terms": ["Australian", "primary school", "students", "reading", "classroom", "discussion", "group work"],
  "image_style": "photograph",
  "alt_text": "Australian primary school students in uniform reading and discussing in a classroom"
}
```

**Expected image:** Photo of children (~9-10 years) in an Australian school classroom, wearing uniforms, engaged in reading or group discussion.

---

### Test 3: Investigation — Science, Year 6

**Input context:**
- Activity: Investigation (`investigation`)
- Subject: Science
- Grade: Year 6
- Strand: Biological Sciences > Living things
- Teacher request: "Explore food chains in Australian ecosystems"
- Objectives: "Students will construct and interpret simple food chains"

**Expected output:**
```json
{
  "activity_type_id": "investigation",
  "search_terms": ["food chain", "diagram", "Australian animals", "ecosystem", "educational", "arrows", "energy flow"],
  "image_style": "diagram",
  "alt_text": "Educational food chain diagram with Australian animals showing energy flow with arrows"
}
```

**Expected image:** Educational diagram of a food chain featuring Australian animals (koala, kookaburra, etc.), with arrows showing energy flow, worksheet style.

---

### Test 4: Vocabulary Matrix — Mathematics, Year 3

**Input context:**
- Activity: Vocabulary Matrix (`vocabulary_matrix`)
- Subject: Mathematics
- Grade: Year 3
- Strand: Measurement and Geometry > Shape
- Teacher request: "Introduce 2D shapes"
- Objectives: "Students will identify and classify 2D shapes"

**Expected output:**
```json
{
  "activity_type_id": "vocabulary_matrix",
  "search_terms": ["2D shapes", "educational poster", "circle", "triangle", "square", "rectangle", "children", "colourful"],
  "image_style": "illustration",
  "alt_text": "Colourful educational poster showing labelled 2D shapes for primary school students"
}
```

**Expected image:** Colourful illustration with labelled geometric 2D shapes, poster style, suitable for Year 3 classroom wall or worksheet.

---

## Implementation

```python
# IA/services/image_search/search_terms.py

async def generate_search_terms_batch(
    prompts: list[MasterPrompt],
    workflow_input: WorkflowInput,
    educational_context: dict | None,
) -> list[ImageSearchTerms]:
    """
    Generate image search terms for all activities in a single LLM call.

    Args:
        prompts: MasterPrompt collection from Step 4
        workflow_input: Original workflow input (for teacher_request, subject, grade)
        educational_context: Step 2 output if available (objectives, concepts)

    Returns:
        List of ImageSearchTerms, one per activity
    """
    # Build activities context from MasterPrompt data
    activities_context = _build_activities_context(
        prompts, workflow_input, educational_context
    )

    # Single batch LLM call
    agent = _get_search_terms_agent()
    response = await agent.arun(activities_context)

    # Parse output (use_json_mode=True → Pydantic model on success, str on failure)
    output = response.content
    if hasattr(output, "model_dump"):
        return output.items
    elif isinstance(output, str):
        from IA.utils.json_repair import parse_llm_json
        parsed = parse_llm_json(output)
        if parsed and "items" in parsed:
            return [ImageSearchTerms(**item) for item in parsed["items"]]

    logger.error("Search term generation failed — no images for this run")
    return []
```

### Fallback

If the search term LLM fails entirely (after model-level retries), `generate_search_terms_batch` returns an empty list. The `resolve_images_for_activities` executor returns an empty `StepOutput`. Activities are delivered with placeholder images. The teacher can trigger a re-search for any activity from the frontend.
