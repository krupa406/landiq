# M3 — Suitability Scoring (user surface)

## Purpose

User-facing slice of the scoring engine. Wraps `05-scoring-engine.md` from the user's POV: live re-score on brief change, transparent "show the working" panel, persona-aware weight defaults that the user can override. PRD §M3.

The math is in `05-scoring-engine.md`; this doc is about how the user *experiences* it.

## User Stories

- As **any user**, I want the map to repaint instantly when I change a filter, so that I see the consequence of each decision.
- As **any user**, I want to see *why* an area is green or red, so that I trust the score.
- As an **investor**, I want value signals (V) to dominate, so that the map reflects what I care about.
- As **any user**, I want to override the default weights, so that I can tune the map to my actual priorities.

## UX Surface

Three places this module shows up:

### 1. Weight tuner (inside brief panel + co-pilot drawer)

```
Weights for this brief                           Reset to default
┌─────────────────────────────────────────────────────────────────┐
│ Affordability      ████████░░░░░░░░░░░ 0.35    "$ vs budget"    │
│ Preferences        ████░░░░░░░░░░░░░░░ 0.20    "what you want"  │
│ Lifestyle          ██████░░░░░░░░░░░░░ 0.30    "where you live" │
│ Risk               ██░░░░░░░░░░░░░░░░░ 0.10    "what to avoid"  │
│ Value signals      █░░░░░░░░░░░░░░░░░░ 0.05    "future-looking" │
└─────────────────────────────────────────────────────────────────┘
Sum 1.00  (auto-normalises as you drag)
```

### 2. "Show the working" panel (inline beneath area / cell)

```
Marrickville — Score 78                                       ✕
──────────────────────────────────────────────────────────────
Why green here:
  ▸ Under budget by 18%        (A) +30.8
  ▸ 9-min walk to Marrickville (L) +14.1
  ▸ Inside Inner West growth   (V)  +3.5
Outside heat:
  ▸ Heritage conservation area (R) –1.5
Data updated: A 28-May  L 15-May  R 30-Apr  V 28-May
```

### 3. Heatmap legend (on map)

```
0 ━━━━━━━━━━━━━━━━━━━━━━ 100
   Less fit       Strong fit
```

Stitch frames:
- `// stitch:WeightTuner`
- `// stitch:ShowTheWorking`
- `// stitch:HeatmapLegend`

## Data Inputs

This module *consumes* component scores precomputed from many sources (every layer in `data-sources.md` feeds something). See `05-scoring-engine.md` § Component Detail for the per-component source list.

Live data the user sees:
- Score values per cell/area.
- Decomposition (per-component contribution).
- Layer recency timestamps (which data was last refreshed).
- Coverage % (proportion of cells with all components scored).

## Pydantic Models

```python
# backend/app/models/scoring.py
class ScoreComponentType(str, Enum):
    A = "A"; P = "P"; L = "L"; R = "R"; V = "V"

class ComponentExplanation(BaseModel):
    value: float                       # 0-100 raw component
    contribution: float                # weighted contribution to final
    drivers: list[str]                 # top 3 plain-English drivers

class ScoreExplain(BaseModel):
    scope: Literal["cell", "area", "listing"]
    ref: str                           # h3 index | boundary code | listing id
    score: float
    gated: bool
    weights: dict[ScoreComponentType, float]
    components: dict[ScoreComponentType, ComponentExplanation]
    layer_recency: dict[ScoreComponentType, datetime]

class WeightOverride(BaseModel):
    A: float = Field(ge=0, le=1)
    P: float = Field(ge=0, le=1)
    L: float = Field(ge=0, le=1)
    R: float = Field(ge=0, le=1)
    V: float = Field(ge=0, le=1)

    @model_validator(mode="after")
    def normalise(self):
        s = self.A + self.P + self.L + self.R + self.V
        if s == 0: raise ValueError("Sum of weights must be > 0")
        if abs(s - 1) > 0.001:
            self.A, self.P, self.L, self.R, self.V = (w / s for w in [self.A, self.P, self.L, self.R, self.V])
        return self
```

## SQLite Schema (additions)

None new. M3 reads from `ScoreComponent` + `SuitabilityScore` + `H3Cell` + `AdminBoundary` (all in `02-database-schema.md`).

Writes via `PATCH /briefs/{id}` updating `Brief.scoring_weights`. Brief revision bumps; downstream score cache invalidates.

## API Surface

| Operation | Method | Path | Returns |
|---|---|---|---|
| `computeScore` | POST | `/briefs/{id}/score` | `ScoreResponse` (top areas, tile URL, coverage_pct) |
| `listScoreCells` | GET | `/briefs/{id}/score/cells` | Paged cell scores for FE list / accessible fallback |
| `explainScore` | GET | `/briefs/{id}/score/explain?scope=cell&ref=…` | `ScoreExplain` |
| `scoreTile` | GET | `/tiles/score/{briefId}/{rev}/{z}/{x}/{y}.pbf` | MVT |

Weight override is a `PATCH /briefs/{id}` with `{ scoring_weights: { ... } }`; route is M1.

## Frontend Integration

Components:
- `components/map/HeatmapLayer.tsx` — fed by `useBriefScore(briefId)`.
- `components/map/ScoreLegend.tsx` — static.
- `components/scoring/WeightTuner.tsx` — wraps `// stitch:WeightTuner`; drives `useBrief.patch({ scoring_weights })`.
- `components/scoring/ShowTheWorking.tsx` — wraps `// stitch:ShowTheWorking`; reads `useScoreExplain(scope, ref)`.

Hooks:
- `useBriefScore(briefId)` — TanStack query; subscribes to brief revision; invalidates on PATCH.
- `useScoreExplain(scope, ref)` — TanStack query; cached per (scope, ref, brief.revision).

State:
- Brief weights live in Zustand `useBrief` (PRD: "filters and chat are two views of the same state").

## Performance — User-Facing Targets

- Brief change → first frame of re-rendered map: <2s (NFR-02).
- WeightTuner slider drag → debounced 200ms → score recompute call.
- Optimistic UI: legend updates immediately; map heatmap may show "rebuilding tiles…" overlay for up to 2s, falling back to the previous tile if the new tile is not ready yet.

Implementation note: when the user is *dragging* a slider, we don't generate new tile pyramids per frame. We extrapolate by recolouring the existing tile client-side using a runtime expression on cell properties, then commit and rebuild tiles when the slider settles.

## Edge Cases

| Case | Behaviour |
|---|---|
| User sets a single weight to 1.0 and rest to 0 | Allowed; "show the working" makes the dominance obvious |
| User pushes weights so all areas score equally | Show heatmap as monochrome; flag in legend "low score variance" |
| Layer recency stale (>7 days) | Display "stale" badge next to layer name in show-the-working |
| Component unavailable for this brief | Excluded from sum; weights renormalised; flagged in panel |
| Brief partial (e.g. no anchors yet) | Score still computed with available components; UI prompts to complete brief for a more meaningful map |
| Persona override (user toggles "I'm an investor") | Weight defaults swap; user's manual overrides preserved if any |

## Scoring Contribution

This is the consumer of the engine. No new components added here.

## Verification

```bash
# Round-trip: weight change → score change is deterministic + reproducible
pytest backend/tests/test_score_weight_override.py -v

# Explain payload sums to score
pytest backend/tests/test_score_explain_sum.py -v

# Sliders → recompute happens once per settle (debounce verified)
pnpm test frontend/components/scoring/WeightTuner.test.tsx
```

Manual e2e:

```ts
test("drop affordability weight to 0.1, value to 0.5 — investor view", async ({ page }) => {
  await openMap(page);
  await page.click("text=Weights");
  await page.locator('[aria-label="Affordability"]').dragTo({ x: 30 });
  await page.locator('[aria-label="Value signals"]').dragTo({ x: 70 });
  await page.locator('[data-test="apply-weights"]').click();
  await expect(page.locator("[data-test=heatmap]")).toHaveAttribute("data-revision", /\d+/);
  // Investor lens highlights different suburbs than the owner-occupier default
});
```

## Open Questions

- Should weights be persisted across briefs for the same user (a "lens preset")? Defer to M8.
- Animated transitions between heatmap states (lerp colours) — nice but optional; gate on FPS budget.
- Per-component minimums (e.g. "R must be ≥ 0.05") to avoid users silently turning off risk and being surprised. Decision: no hard floor; risk tolerance is captured separately on the brief and can hard-gate independently.
