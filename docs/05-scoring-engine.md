# 05 — Scoring Engine

The analytical core. Turns a brief into a personalised heatmap of Greater Sydney with decomposable, defensible scores.

PRD §9 is the spec; this doc implements it.

## Principles (from PRD)

- **The map is the product** — every score resolves to a place.
- **Show the working** — every score expands into top contributors.
- **One brief, many lenses** — same data, different weights per persona.
- **Live re-weight** — brief change is a vector dot product, no external calls.

## Components

Score is composed of five components, each normalised 0–100 per H3 cell:

| Code | Component | Drivers |
|---|---|---|
| **A** | Affordability fit | Brief budget vs cell entry price for the brief's dwelling type. Hard gate when far over budget. |
| **P** | Preference match | Cell's listing stock that matches brief dwelling type + must-have features (graded by must vs nice). |
| **L** | Lifestyle / amenity | Weighted proximity & density of amenities aligned to brief lifestyle weights; commute time to each anchor. |
| **R** | Risk | Penalty for hazard overlays the brief is intolerant of (flood, bushfire, heritage, planned density). Can hard-gate. |
| **V** | Value signals | Forward-looking composite (price growth, yield, supply/demand, catalysts, liquidity). Purchasers only. |

## Aggregate Score

```
gates = gate(A_hard, R_hard)                # 0 if hard-excluded
raw   = wA*A + wP*P + wL*L + wR*R + wV*V    # weights sum to 1
score = gates * normalise(raw)              # 0–100
```

`normalise` is min-max over the brief's score range so the user always sees a 0–100 distribution, not crowded into a sliver.

`gate` returns 0 if **either** affordability is far out of range (cell entry > 1.25 × max sustainable price) **or** a zero-tolerance risk overlay covers the cell.

## Persona Default Weights

Starting weights (user-overridable from the UI or via co-pilot tool calls):

| Component | First-home | Upgrader | Renter | Investor | Developer |
|---|---|---|---|---|---|
| A | 0.35 | 0.25 | 0.40 | 0.20 | 0.20 |
| P | 0.20 | 0.25 | 0.20 | 0.10 | 0.15 |
| L | 0.30 | 0.35 | 0.35 | 0.10 | 0.05 |
| R | 0.10 | 0.10 | 0.05 | 0.15 | 0.20 |
| V | 0.05 | 0.05 | 0.00 | 0.45 | 0.40 |

Stored as `Brief.scoring_weights` (`02-database-schema.md`). Persona stored on `Brief.purpose` + persona detection from intake; user can flip persona without losing other brief state.

## Compute Strategy

The trick that makes re-score fast: **components are precomputed per H3 cell per persona; only the weight vector is applied at request time**.

```
Per cell h, per persona p:
  ScoreComponent(h, p, A) = f_A(h, persona_p_defaults)
  ScoreComponent(h, p, P) = f_P(h, persona_p_defaults)
  ScoreComponent(h, p, L) = f_L(h, persona_p_defaults)
  ScoreComponent(h, p, R) = f_R(h, persona_p_defaults)
  ScoreComponent(h, p, V) = f_V(h, persona_p_defaults)

Per brief request:
  score(h) = gate(...) * Σ w_c * ScoreComponent(h, persona(brief), c)
```

Brief-dependent inputs (budget, anchors, features) are folded into A and P at request time using a closed-form composition over the precomputed sub-features. So the hot path is still a dot product over ~30k cells — fits comfortably under 2s.

When a brief mutates:
1. Determine persona unchanged → reuse cached component layers.
2. Apply new weights + brief-derived A/P closed-form → re-score.
3. Emit new tile pyramid (background) or update vector-tile source by `rev` bump.

When a *data layer* changes (ingestion tick):
1. Mark affected H3 cells dirty in `score_dirty`.
2. Background job recomputes `ScoreComponent` for those cells + affected component.
3. Briefs with active sessions get a "fresh data available — re-score?" notice.

## Component Detail

### A — Affordability fit

Inputs:
- Cell entry price = 25th percentile of `listing.price_low` for the brief's dwelling type in the cell, fallback to suburb-level if cell has <5 listings.
- Brief max sustainable price = `FinancialProfile.derived_max_purchase` (buy) or weekly rent band (rent).
- Brief comfort price = max sustainable × 0.85 (15% headroom).

Score:

```
if entry > 1.25 * max_sustainable: A = 0, A_hard = TRUE
elif entry > max_sustainable: A = linspace(40 → 20)
elif entry > comfort:          A = linspace(70 → 40)
elif entry > 0.6 * comfort:    A = linspace(100 → 70)
else:                          A = 100 - (comfort - entry) / comfort * 20   # too cheap = mild penalty (caveat suspect quality)
```

Stored sub-features per cell:
- `cell_entry_price_house`, `cell_entry_price_unit`, `cell_entry_price_townhouse` (precomputed).
- At brief time: pick the row matching dwelling type + apply budget.

### P — Preference match

Inputs:
- Brief must-have features set: `{yard, study, pool, parking, pets, AC, solar, NBN, lift, balcony, accessibility}` (subset).
- Brief nice-to-have features set.
- Cell listing stock feature prevalence: per feature, % of cell's listings advertising it.

Score:

```
P = 100 * (Σ must_have prevalence(f) / |must_have|) * 0.7
  + 100 * (Σ nice_have prevalence(f) / |nice_have|) * 0.3
```

Dwelling-type fit overlays as a multiplier: if cell has 0 listings of brief's dwelling type, P = 0.

### L — Lifestyle / amenity

Inputs (all precomputed per cell):
- Distance to each anchor (chosen mode), via TfNSW trip planner for transit anchors, network distance for walk/drive.
- Density of: cafes, restaurants, supermarkets, parks, schools, train/metro/light-rail/ferry stops, beach (via NPWS + OSM).
- Walkability score: edge count + intersection density from OSM (custom).
- School catchment match: cell's primary + secondary catchment school's "quality proxy" (using NSW master + bursaries, fallback to ICSEA when ACARA approval lands).

Score:

```
L = Σ_amenity user_lifestyle_weight[a] * normalised_amenity_score[a]
  + commute_score(anchors)
```

`commute_score(anchors)` = mean across anchors of `linspace(100 at 0min → 0 at max_minutes brief allows)`.

User lifestyle weights default to flat 1.0 per dimension; user adjusts via UI or co-pilot.

### R — Risk

Inputs:
- Hazard intersections per cell from `hazard_polygon`: bushfire (BAL category), flood (level), coastal, contamination, biodiversity.
- Heritage conservation area presence.
- Planned high-density development nearby (DAs of multi-dwelling building type within 1km).

Score:

```
penalties = []
for hazard, level in cell_hazards:
  if brief.risk_tolerance[hazard] == "none":
      R_hard = TRUE
      penalties.append(100)
  elif brief.risk_tolerance[hazard] == "low":
      penalties.append({minor: 10, moderate: 40, major: 80}[level])
  elif brief.risk_tolerance[hazard] == "medium":
      penalties.append({minor: 0,  moderate: 15, major: 50}[level])
  else: # "high" tolerance
      penalties.append(0)
R = max(0, 100 - max(penalties))
```

### V — Value signals (purchasers only; renters get V=0, wV=0)

Inputs:
- 12-month price growth rate (median sale price suburb-level from `vg_sale`).
- 12-month rental yield (`rental_bond` median weekly / `vg_sale` median price).
- Days-on-market (Domain).
- Auction clearance rate (Domain `sales_results`).
- Supply pipeline: net new dwellings approved minus demolitions in catchment SA2 (ABS approvals).
- Demographic momentum: % change in ERP over 5y (ABS population proj for forward signal).
- Infrastructure catalysts: presence of major transport project (Sydney Metro stations, TfNSW infrastructure) within 1.5 km, with scoring decay by distance.
- Rezoning catalysts: cell inside an active SEPP Precinct or LSPS strategic growth area.

Each normalised to 0–100; V is a weighted mean with persona-specific sub-weights (investor leans yield + demand; developer leans rezoning + supply gap).

## Stored Sub-Features

`ScoreComponent.contributors` is a JSON dict capturing the *drivers*, used by "show the working":

```json
{
  "top3": [
    { "label": "Under budget by 12%", "weight_contribution": 18.3 },
    { "label": "9-min walk to Marrickville station", "weight_contribution": 14.1 },
    { "label": "Inside Inner West LSPS growth corridor", "weight_contribution": 8.7 }
  ],
  "raw_inputs": { "cell_entry_price_house": 1180000, "max_sustainable": 1340000, ... }
}
```

## Aggregation for Display

Map renders three levels by zoom:

| Zoom | Unit | Source |
|---|---|---|
| 9–11 | SA2 / suburb polygon | `AdminBoundary.suburb` joined with mean cell score |
| 12 | H3 res 7 (parent) hex | `h3.cell_to_parent(h, 7)` aggregated |
| 13–14 | H3 res 8 cell | direct |

Aggregation is mean of `score`, weighted by cell area (uniform in H3 so plain mean works).

Top-N list (right panel) ranks SA2s by mean score. Within SA2, the area dossier (M7) shows the cell distribution to flag uneven areas ("south end of Marrickville scores 78, north end 62").

## Tile Pipeline (recap from `06-spatial-strategy.md`)

Per (brief, revision):
1. Read `SuitabilityScore` rows for all cells.
2. Emit GeoJSON-lines, one feature per cell with score + decomposition + drivers as properties.
3. `tippecanoe` → MBTiles (zoom 9–14, drop densest as needed).
4. `pmtiles convert` → static PMTiles file in `backend/data/tiles/`.
5. `/tiles/score/{briefId}/{rev}/...` serves byte-range requests from PMTiles.

Build time: ~3–8s for full Greater Sydney → fits within the 2s re-score target if done in background with a "tiles building…" placeholder for the first 2s, falling back to a low-res preview tile.

## Re-Score Algorithm (hot path)

```python
def compute_score(brief: Brief) -> ScoreResponse:
    persona = derive_persona(brief)
    weights = brief.scoring_weights or PERSONA_DEFAULTS[persona]
    fp = brief.financial_profile

    # Precomputed components (one row per cell per component per persona)
    components = load_components(persona)          # ~30k * 5 = 150k rows; one IN-memory pull

    # Brief-derived overlays for A and P
    a_overrides = derive_a_inputs(brief, fp)       # dict[cell] → A score using brief budget + dwelling
    p_overrides = derive_p_inputs(brief)           # dict[cell] → P score using feature sets

    rows = []
    for cell in components.cells:
        A = a_overrides[cell]
        P = p_overrides[cell]
        L = components[cell, "L"]
        R = components[cell, "R"]
        V = components[cell, "V"]
        gated = is_gated(A, R, brief)
        raw = weights.A*A + weights.P*P + weights.L*L + weights.R*R + weights.V*V
        rows.append((cell, 0 if gated else raw, decompose(weights, A, P, L, R, V)))

    rows = normalise(rows)
    persist(brief.id, brief.revision, rows)
    enqueue_tile_build(brief.id, brief.revision)
    return top_areas(rows), weights_applied=weights, layer_recency=...
```

In-process; ~30k cells × ~10 float ops × Python overhead ≈ 200–600 ms. NumPy vectorisation can drive that to <50 ms when it becomes a bottleneck.

## Recompute on Data Change

```
Ingestion connector finishes
  → emits ChangedRegion(bbox, source_id)
  → ScoreDirtyQueue.enqueue(bbox, affected_component)
  → worker.tick():
      cells = h3_cells_in(bbox)
      recompute affected_component for cells (per persona)
      invalidate brief scores referencing these cells
      notify FE via brief subscription channel
```

`affected_component` mapping:
- listings/sales → A, V
- zoning / DA / planning → V
- hazard → R
- transit, schools, POI → L
- demographics → L (commute proxy), V (demand)
- planning catalysts (SEPP, LSPS) → V

## Show the Working (explanation API)

`GET /briefs/{id}/score/explain?cell=8828308281fffff`

```json
{
  "score": 78,
  "weights": { "A": 0.35, "P": 0.20, "L": 0.30, "R": 0.10, "V": 0.05 },
  "components": {
    "A": { "value": 88, "contribution": 30.8, "drivers": ["Under budget by 18%", "Median house here $1.18m vs your $1.45m comfort"] },
    "P": { "value": 64, "contribution": 12.8, "drivers": ["72% of listings here have a yard (must-have)", "Only 14% have study (nice-to-have)"] },
    "L": { "value": 81, "contribution": 24.3, "drivers": ["9-min walk to Marrickville station", "Park within 400m", "12 cafes/restaurants within 800m"] },
    "R": { "value": 95, "contribution":  9.5, "drivers": ["Outside flood-prone area", "Low bushfire risk"] },
    "V": { "value": 70, "contribution":  3.5, "drivers": ["Median price up 4.2% YoY", "Within Inner West LSPS corridor"] }
  },
  "gated": false,
  "layer_recency": { "A": "2026-05-28", "L": "2026-05-15", "R": "2026-04-30" }
}
```

Co-pilot reads this via the `explain_score` tool (see `07-copilot.md`).

## Edge Cases

| Case | Behaviour |
|---|---|
| Cell with no listings | A and P fall back to suburb-level stats; flagged in drivers as "low listing volume" |
| Layer ingest failed | Component excluded from sum; weights renormalised; coverage_pct in response < 100 |
| Brief with no anchors | L drops commute term; weights renormalised |
| Investor brief on renter persona by mistake | Persona detection runs on brief; user can override |
| All cells gated (zero results) | Co-pilot diagnose route triggers (see M6) |

## Verification

```bash
# Component values produced for every cell
sqlite3 data/landiq.sqlite "SELECT component, COUNT(*) FROM scorecomponent GROUP BY component;"

# Hot path benchmark
pytest backend/tests/test_score_perf.py -v   # asserts <2s end-to-end on Greater Sydney

# Explain decomposition adds up
python -m app.scoring.verify --brief-id 1
# asserts: score == sum(component.contribution) within 0.5

# Persona swap re-uses cache
pytest backend/tests/test_score_persona_swap.py -v
```

## Open Items

- V component is the most data-hungry. Phase 1 ships A/P/L/R only with V as a flat "0" + label "value signals coming soon" for the developer persona until the supply pipeline + comparables pipelines are stable.
- Persona inference from brief: simple rule layer at MVP (purpose=invest → investor; purpose=occupy + income_band low + first time → first_home_buyer). Defer ML.
- Configurable cell granularity: H3 res 9 (~0.1 km²) for dense inner suburbs, res 7 (~5 km²) for outer fringe. Parked.
