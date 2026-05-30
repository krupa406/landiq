# M5 — Area Query and Property Discovery

## Purpose

Click an area, draw a radius, or select a polygon → return ranked live listings matching the brief, plus a summary panel of stats about the selection. PRD §M5.

## User Stories

- As **any user**, I want to click a green suburb and immediately see what's for sale there, so that I don't have to context-switch to a portal.
- As **any user**, I want each listing to show *why* it matched, so that the scoring stays honest.
- As an **investor**, I want the panel summary to include total value, mean gross yield, and median DOM, so that I can size the opportunity.
- As a **renter**, I want the panel to show mean rental contract tenure and vacancy, so that I read tenant-side signals.
- As **any user**, I want to draw a custom radius, so that I can probe across suburb boundaries.

## UX Surface

Activated from the map (M4). Right panel becomes the Results panel.

```
┌──────── Results: Marrickville + 800m of Tempe ─────────────┐
│                                                            │
│  47 listings  ·  Median $1.21m  ·  Median yield 3.1%       │
│  Median DOM 27 d  ·  Auction clearance 64% (12 mo)         │
│  [↻ Refresh]                                               │
│                                                            │
│  Sort:  Best fit ▼  · Newest  · Price ↑  · Price ↓          │
│                                                            │
│  ┌────────────────────────────────────────────────────┐    │
│  │ 14 Sample St, Marrickville                         │    │
│  │ House · 3 / 1 / 1 · 420 sqm                        │    │
│  │ $1.45m – $1.55m  · Listed 8d ago                    │    │
│  │                                                    │    │
│  │ Fit 84 · "9m to station, under budget, yard"       │    │
│  │ Walk to anchor: Pyrmont 26m (transit)              │    │
│  │ [View on portal]   [Save]   [Compare]              │    │
│  └────────────────────────────────────────────────────┘    │
│                                                            │
│  ... (virtualised list, 47 cards)                          │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

Map shows pins for each listing, colour-coded by fit. Hover a card highlights its pin; click a pin highlights its card.

Stitch frames:
- `// stitch:ResultsPanel`
- `// stitch:ResultsSummaryBar`
- `// stitch:ListingCard`
- `// stitch:DrawHelper`

## Data Inputs

| Source | Bucket | Purpose |
|---|---|---|
| `domain_residential_search` | C | Live listings (primary) |
| `domain_sales_results` | C | Auction clearance for summary |
| `nsw_vg_psi` | A | Recent sales for median, DOM context |
| `nsw_rental_bond` | A | Vacancy + median rent for yield calc |
| `tfnsw_trip_planner` | B | Commute time to each anchor per listing |
| `abs_data_api` | A | SA2 context: median household, owner/renter split |

All listings stored in `listing` table (`02-database-schema.md`). Ingestion is hourly per `01-data-ingestion.md`.

## Pydantic Models

```python
# backend/app/models/area_query.py
class GeoJSONGeometry(BaseModel):
    type: Literal["Point", "Polygon", "MultiPolygon"]
    coordinates: list

class AreaQuery(BaseModel):
    brief_id: int
    geometry: GeoJSONGeometry
    radius_m: float | None = None    # only used when geometry.type == Point
    sort: Literal["fit_score", "price_asc", "price_desc", "newest", "yield_desc"] = "fit_score"
    limit: int = Field(default=50, le=200)
    cursor: str | None = None
    include_off_market: bool = False

class ListingResult(BaseModel):
    listing_id: str
    fit_score: float
    fit_drivers: list[str]              # top 3 explanations
    address: str
    suburb: str
    price_display: str
    price_low: float | None
    price_high: float | None
    bedrooms: int | None
    bathrooms: int | None
    car_spaces: int | None
    dwelling_type: str | None
    land_size_sqm: float | None
    listed_at: datetime
    images: list[str]
    portal_url: str
    distance_to_anchors_m: dict[str, float]
    commute_minutes: dict[str, int]     # per anchor with mode
    estimated_yield_pct: float | None   # for buy purpose

class AreaSummary(BaseModel):
    listing_count: int
    total_value_low: float
    total_value_high: float
    median_price: float | None
    median_yield_pct: float | None
    median_dom_days: float | None
    auction_clearance_12mo_pct: float | None
    mean_rental_tenure_months: float | None
    mean_household_income_weekly: float | None    # ABS SA2 weighted
    owner_occupier_pct: float | None
    coverage_note: str | None           # e.g. "based on 3 SA2s"

class AreaQueryResponse(BaseModel):
    items: list[ListingResult]
    summary: AreaSummary
    page: Page
```

## SQLite Schema (additions)

None new. Query touches `listing`, `vg_sale`, `rental_bond`, `abs_census_sa2`, `admin_boundary`, `score_component`.

Per-query work is geometry filter (R-tree on `listing.geom`) + brief constraints (price range, beds, dwelling_type, etc.) + fit_score computation (point-level scoring, same A/P/L/R/V).

## API Surface

| Operation | Method | Path |
|---|---|---|
| `queryArea` | POST | `/areas/query` |
| `getListing` | GET | `/listings/{listing_id}` |
| `scoreListing` | GET | `/listings/{listing_id}/score` |

`queryArea` body is `AreaQuery`. Response is `AreaQueryResponse`. Idempotent; safe to cache for ~60s.

Implementation:

```python
async def query_area(q: AreaQuery, brief: Brief) -> AreaQueryResponse:
    region = build_region(q)              # Point+radius → buffer; Polygon → as-is
    rows = await listings_in_region_matching_brief(region, brief)
    scored = [score_listing_against_brief(r, brief) for r in rows]
    scored = sort_and_paginate(scored, q.sort, q.limit, q.cursor)
    summary = compute_area_summary(region, brief)
    return AreaQueryResponse(items=scored, summary=summary, page=...)
```

`score_listing_against_brief` is the point-level reuse of the scoring formula in `05-scoring-engine.md`, using brief.weights but at point granularity (no aggregation).

## Frontend Integration

Components:
- `components/results/ResultsPanel.tsx` — wraps `// stitch:ResultsPanel`.
- `components/results/SummaryBar.tsx` — wraps `// stitch:ResultsSummaryBar`.
- `components/results/ListingCard.tsx` — wraps `// stitch:ListingCard`.
- `components/results/DrawHelper.tsx` — guides the draw flow.

Hooks:
- `useAreaQuery(query)` — TanStack query keyed by `["areas", "query", brief.revision, hash(query)]`.
- `useListing(id)` — `["listings", id]`.

State:
- Selected area / drawn geometry lives in `useUI`.
- Sort + pagination cursor live as URL params on `/map` for shareability.

Map↔panel sync:
- Pins layer source updates from `useAreaQuery` result.
- Hover card → emit `setHighlightedListing(id)`; pin layer paint updates via expression.

Mobile: results panel renders inside bottom sheet; tapping a card raises the sheet to 90% snap.

## Scoring Contribution

Per-listing fit score uses the same A/P/L/R/V formula at point level:
- A: listing.price_low vs brief.max_sustainable.
- P: listing.features vs brief.must_have / nice_to_have.
- L: precomputed component at the cell containing the listing point, refined by listing-level commute.
- R: hazard polygon intersection at the listing point.
- V: per-suburb component (purchasers only).

## Edge Cases

| Case | Behaviour |
|---|---|
| Empty result inside region | Trigger M6 co-pilot diagnose (binding constraint analysis) |
| Region spans hundreds of listings | Server paginates (limit 50 default, 200 max); summary computed over full region |
| Listing outside Greater Sydney bbox | Excluded |
| Listing price is a range (`$1.2m – $1.4m`) | Use midpoint for fit; surface range in card |
| Listing has no geometry | Excluded; logged |
| Brief absent | 400 with `error.code = "BRIEF_REQUIRED"` |
| Brief revision changes while user is paging | Return `409 STALE_REVISION`; FE re-queries with new revision |
| Listings stale (>24h since hourly tick failed) | Summary banner: "Showing listings as of <time>" |

## Verification

```bash
# Round-trip
http POST :8000/api/areas/query brief_id=1 geometry:='{"type":"Point","coordinates":[151.16,-33.91]}' radius_m=800

# Polygon path
http POST :8000/api/areas/query brief_id=1 geometry:='{"type":"Polygon","coordinates":[[[151,-34],[151.2,-34],[151.2,-33.8],[151,-33.8],[151,-34]]]}'

# Summary aggregates make sense
pytest backend/tests/test_area_summary.py -v

# Fit score deterministic per (listing, brief, revision)
pytest backend/tests/test_listing_score.py -v
```

Manual e2e:

```ts
test("click suburb → see listings", async ({ page }) => {
  await openMap(page, { briefId: 1, lng: 151.16, lat: -33.91, zoom: 13 });
  await page.click("[data-cell-id='8828308281fffff']");
  await expect(page.locator("[data-test=results-panel]")).toBeVisible();
  await expect(page.locator("[data-test=listing-card]").first()).toContainText("Fit");
});
```

## Open Questions

- **Listings source at MVP**: Domain dev tier vs seeded dataset. Decision: Domain dev tier for Greater Sydney; fall back to a seeded sample (manually exported once) for offline demo and tests.
- **Off-market / sold inclusion**: opt-in toggle; default off to keep the surface relevant.
- **Listing description NLP**: feature extraction quality at MVP is keyword-based; revisit with embeddings if precision is poor.
