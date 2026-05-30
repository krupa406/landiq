# M1 — Intake and Brief

## Purpose

Capture a complete property brief from a non-expert user in under 10 minutes via either a conversational AI assistant or a structured filter form. Both write to the same `Brief` object. PRD §M1 / §6 step 1.

## User Stories

- As a **first-home buyer**, I describe what I want in plain English, so that I don't have to learn property jargon.
- As an **upgrader**, I prefer structured filters, so that I can be precise about beds/baths/area.
- As an **investor**, I want yield + tenant-demand inputs to appear when I choose "invest", so that the brief actually fits my purpose.
- As **any user**, I want to edit my brief at any time without restarting, so that my session survives interruptions.

## UX Surface

Single `/brief` route with a dual-pane layout:

```
┌──────────────────────────────────────────────────────────────────────┐
│  ◄ LandIQ                                              Save brief    │
├──────────────────────────────────────────────────────────────────────┤
│  [Filter mode] [Chat mode]            ┌── Live brief preview ──┐     │
│                                       │ Transaction: Buy        │     │
│  Filter mode shows form sections:     │ Purpose: Owner-occupy   │     │
│   1. Transaction + purpose            │ Beds: 3+                │     │
│   2. Anchors (work/school/family)     │ Anchors: Work @ Pyrmont │     │
│   3. Dwelling type, beds, baths       │ Lifestyle: cafes, parks │     │
│   4. Must-haves / nice-to-haves       │ Risk: no flood          │     │
│   5. Lifestyle weights (sliders)      │                         │     │
│   6. Risk tolerance                   │ [Continue → financials] │     │
│   7. Investor / developer extras      │                         │     │
│                                       └─────────────────────────┘     │
│  Chat mode replaces sections 1–7      Brief preview stays sticky      │
│  with a single Claude-driven chat.    on the right; updates live as   │
│                                       fields fill in.                 │
└──────────────────────────────────────────────────────────────────────┘
```

Stitch frames (placeholders until exported):
- `// stitch:BriefIntakeShell`
- `// stitch:BriefFilterForm`
- `// stitch:BriefChatPanel`
- `// stitch:BriefPreviewSidebar`

Mobile: chat takes the full surface; filter mode collapses to an accordion; brief preview is a bottom drawer.

## Data Inputs

None from external sources — this module *creates* the brief that downstream modules use.

But the chat path uses Claude to interpret free text. So:

- **Co-pilot** (`07-copilot.md`) calls `seedBriefFromChat` operation which is a single-turn (non-streaming) variant of the chat tool surface, producing a structured brief from free-form description.
- **Address geocoding** for anchors via `nsw_point` (Bucket B, `data-sources.md`) with G-NAF fallback.
- **Suburb / postcode autocomplete** via `domain_locations` (Bucket C) or static AdminBoundary lookup.

## Pydantic Models

```python
# backend/app/models/brief.py
class TransactionType(str, Enum):
    RENT = "rent"
    BUY = "buy"

class Purpose(str, Enum):
    OCCUPY = "occupy"
    INVEST = "invest"
    DEVELOP = "develop"

class Anchor(BaseModel):
    label: str
    lat: float
    lon: float
    address: str
    mode: Literal["walk", "transit", "drive"]
    max_minutes: int = Field(ge=1, le=120)

class Dwelling(BaseModel):
    types: list[Literal["house", "townhouse", "apartment", "unit", "land", "acreage"]]
    beds_min: int | None = Field(ge=0, le=10, default=None)
    baths_min: int | None = Field(ge=0, le=10, default=None)
    car_spaces_min: int | None = Field(ge=0, le=10, default=None)
    min_land_sqm: float | None = None
    min_internal_sqm: float | None = None

class Features(BaseModel):
    must_have: list[str] = []      # constrained to a known feature vocabulary
    nice_to_have: list[str] = []

class LifestyleWeights(BaseModel):
    cafes_dining: float = Field(ge=0, le=1, default=0.5)
    parks_green: float = Field(ge=0, le=1, default=0.5)
    nightlife: float = Field(ge=0, le=1, default=0.3)
    quietness: float = Field(ge=0, le=1, default=0.5)
    schools: float = Field(ge=0, le=1, default=0.5)
    transit: float = Field(ge=0, le=1, default=0.6)
    walkability: float = Field(ge=0, le=1, default=0.5)
    water_proximity: float = Field(ge=0, le=1, default=0.3)

class RiskTolerance(BaseModel):
    flood: Literal["none", "low", "medium", "high"] = "low"
    bushfire: Literal["none", "low", "medium", "high"] = "low"
    heritage: Literal["none", "low", "medium", "high"] = "medium"
    high_density_nearby: Literal["none", "low", "medium", "high"] = "medium"

class InvestorExtras(BaseModel):
    min_gross_yield_pct: float | None = None
    max_vacancy_rate_pct: float | None = None
    horizon_years: int = 7

class DeveloperExtras(BaseModel):
    target_zones: list[str] = []      # e.g. R2, R3, B4
    min_lot_size_sqm: float | None = None
    fsr_min: float | None = None

class BriefCreate(BaseModel):
    transaction: TransactionType
    purpose: Purpose | None = None
    seed_from_chat: str | None = None

class BriefRead(BaseModel):
    id: int
    revision: int
    transaction: TransactionType
    purpose: Purpose | None
    dwelling: Dwelling | None
    features: Features | None
    anchors: list[Anchor] = []
    lifestyle: LifestyleWeights | None
    risk_tolerance: RiskTolerance | None
    investor: InvestorExtras | None
    developer: DeveloperExtras | None
    scoring_weights: dict[str, float] | None    # set by M3
    persona: Literal["first_home", "upgrader", "renter", "investor", "developer"] | None
```

Feature vocabulary (so the chat path can map "I want a yard" to a known feature):

```python
FEATURE_VOCAB = {
    "yard", "garden", "balcony", "pool", "study", "lift",
    "parking_garage", "parking_carport", "parking_street",
    "pets_allowed", "aircon", "solar", "nbn", "gas",
    "accessibility", "wheelchair", "ensuite", "dishwasher",
}
```

## SQLite Schema (additions)

See `02-database-schema.md` for the `Brief` table. M1 introduces no new tables.

Persona inferred at brief save:

```python
def derive_persona(brief: Brief, fp: FinancialProfile | None) -> Persona:
    if brief.transaction == "rent":
        return Persona.RENTER
    if brief.purpose == "invest":
        return Persona.INVESTOR
    if brief.purpose == "develop":
        return Persona.DEVELOPER
    if fp and fp.derived_max_purchase and fp.derived_max_purchase < 1_500_000 and is_first_purchase(brief):
        return Persona.FIRST_HOME
    return Persona.UPGRADER
```

Stored on `Brief` as a derived column (recomputed on every PATCH).

## API Surface

From `03-backend-api.md`:

| Operation | Method | Path |
|---|---|---|
| `createBrief` | POST | `/briefs` |
| `getBrief` | GET | `/briefs/{id}` |
| `patchBrief` | PATCH | `/briefs/{id}` |
| `seedBriefFromChat` | POST | `/briefs/{id}/from-chat` |

`seedBriefFromChat` calls a single-shot Claude invocation with the same brief-update tool surface (`07-copilot.md`'s `propose_mutation`), but auto-confirms; returns the populated brief.

Optimistic concurrency: every `PATCH /briefs/{id}` sends `If-Match: <revision>`; mismatch → 409 (FE re-fetches + retries).

## Frontend Integration

Components:
- `components/brief/IntakeShell.tsx` — wraps `// stitch:BriefIntakeShell`.
- `components/brief/FilterForm.tsx` — orchestrates section-by-section filter mode.
- `components/brief/ChatPanel.tsx` — wraps `// stitch:BriefChatPanel`, posts to `/api/briefs/{id}/from-chat`.
- `components/brief/PreviewSidebar.tsx` — sticky brief summary, reads `useBrief()`.

Hooks:
- `useBrief()` (Zustand) — sole source of brief state.
- `useMutation(["brief", id, "patch"], …)` — TanStack mutation, optimistic update.

Form library: React Hook Form + Zod schemas mirroring the Pydantic shapes (generate Zod schemas from OpenAPI via `openapi-zod-client`).

Anchor capture flow:
1. User types address; FE calls `nsw_point` autocomplete.
2. On select, anchor object materialised (lat/lon, address, mode, max_minutes).
3. Persisted via `patchBrief`.

## Scoring Contribution

Brief is the *input* to every component (A/P/L/R/V). Specifically:

- Brief budget (from `FinancialProfile`) → A.
- Brief dwelling + features → P.
- Brief anchors + lifestyle weights → L.
- Brief risk tolerance → R (and hard gates).
- Brief purpose → V weight (renters get 0, investors/developers get higher).

## Edge Cases

| Case | Behaviour |
|---|---|
| Chat-seeded brief missing required field | Brief saved as partial; `BriefRead.persona` null; UI prompts in preview sidebar |
| Multiple anchors with contradicting max_minutes | All retained; L uses min(max_minutes - actual) per anchor; if zero anchors are reachable, FE warns |
| User flips transaction rent ↔ buy mid-session | Investor/developer extras retained but hidden; can be restored |
| Feature in chat text not in vocabulary | Stored under `nice_to_have` as free-form tag; flagged in preview as "interpreted as" |
| Persona inference disagrees with user | Persona is overridable from brief preview ("I'm an investor" toggle) |
| Brief saved with no anchors | Allowed; L component drops commute term and re-normalises weights |
| Concurrent edits (chat + filter) | Server enforces If-Match revision; FE merges on conflict by refetching |

## Verification

```bash
# Pydantic round-trip
pytest backend/tests/test_brief_models.py -v

# Chat seed produces structured brief
pytest backend/tests/test_brief_from_chat.py -v   # uses recorded Claude responses

# Optimistic concurrency
pytest backend/tests/test_brief_concurrency.py -v

# Persona inference matrix
pytest backend/tests/test_persona_inference.py -v
```

Manual e2e (Playwright):

```ts
test("filter brief then switch to chat", async ({ page }) => {
  await page.goto("/brief");
  await page.click("text=Buy");
  await page.click("text=Owner-occupy");
  await page.fill('[name="beds_min"]', "3");
  await expect(page.locator("[data-test=brief-preview] >> text=3+ beds")).toBeVisible();
  await page.click("text=Chat mode");
  await page.fill("[data-test=chat-input]", "I'm looking inner west, quiet, with a yard");
  await page.click("text=Send");
  await expect(page.locator("[data-test=brief-preview] >> text=yard")).toBeVisible();
});
```

## Open Questions

- Feature vocabulary expansion: how many features to support at MVP? Start with the 24-item list above.
- Should the chat path expose tool-call previews like the in-map co-pilot (M6)? Decision: no — first-time intake is single-shot apply for speed; preview UX is for refinements.
- Should investor extras be required if purpose=invest? Decision: optional; defaults reasonable.
