# M7 — Area Dossier (Purchaser Deep-Dive)

## Purpose

Per-area deep dive: demand and demographic trends, supply pipeline, comparable sales, growth signals, council and government initiatives, risk overlays, investor cashflow estimate. PRD §M7.

The page a property developer would build before any decision. Surfaced to the consumer.

## User Stories

- As an **investor**, I want to see net dwelling supply, demographic momentum, and gross yield at a glance, so that I can rank suburbs by opportunity.
- As an **owner-occupier**, I want to see school catchments, transit access, and price trend, so that I assess long-term hold.
- As a **developer**, I want to see active rezoning, FSR uplift, and comparable site sales, so that I evaluate land arbitrage.
- As **any user**, I want every figure to cite its source + last update, so that the dossier earns trust.

## UX Surface

Loaded into the right slot of `/map` when a suburb / SA2 is selected, or full-page at `/areas/{boundary_code}`.

```
┌── Marrickville (SA2 117031326)                          ✕ ─┐
│                                                            │
│  Score (your brief): 78        Persona: Owner-occupy       │
│                                                            │
│  Snapshot                                                  │
│  ▸ Median house price $1.21m (↑4.2% YoY)                  │
│  ▸ Median unit price $760k (↑1.1% YoY)                    │
│  ▸ Gross yield (house) 3.1%   (units 4.4%)                 │
│  ▸ Days on market 27d                                      │
│                                                            │
│  Demographics                                              │
│  ▸ Population 28,400 (+1.8% YoY)                          │
│  ▸ Median household income $2,140/wk                       │
│  ▸ Owner-occupied 41%   Renters 59%                       │
│  ▸ Median age 34   Family households 38%                  │
│                                                            │
│  Supply pipeline                                           │
│  ▸ DAs lodged last 12 mo: 84                              │
│  ▸ Net new dwellings approved: +312                        │
│  ▸ State-led precincts active: none                       │
│                                                            │
│  Risk                                                      │
│  ▸ Bushfire: low (no BFPL coverage)                       │
│  ▸ Flood: 6% of area in Planning Portal flood layer        │
│  ▸ Heritage: 12 conservation areas; 4 state-listed items   │
│                                                            │
│  Catalysts                                                 │
│  ▸ Sydney Metro West (Marrickville stop ~2 km)             │
│  ▸ Inner West LSPS growth corridor (active)                │
│                                                            │
│  Estimated cashflow (your inputs)                          │
│  ▸ Median rent $720/wk → $37,440/yr gross                  │
│  ▸ Outgoings (rates+strata+insurance+vacancy 4%): $6,300   │
│  ▸ Loan at 6.2% on $968k (80% LVR): $71,200/yr P&I         │
│  ▸ Net cashflow: –$40,060/yr (negatively geared)           │
│                                                            │
│  Comparables (last 12 mo, 800m radius)                     │
│  ┌──────────────────────────────────────────────┐          │
│  │ 14 Sample St  House 3/1/1  420 sqm           │          │
│  │ Sold $1.45m  · 18 Aug 2025  (45 d on market) │          │
│  └──────────────────────────────────────────────┘          │
│  …                                                         │
│                                                            │
│  Source attribution: Domain, NSW VG (1990–), ABS Census    │
│  2021, NSW Planning Portal, TfNSW, BOCSAR. Last data       │
│  refresh: 28 May 2026.                                     │
└────────────────────────────────────────────────────────────┘
```

Stitch frames:
- `// stitch:DossierShell`
- `// stitch:DossierSnapshot`
- `// stitch:DossierDemographics`
- `// stitch:DossierSupply`
- `// stitch:DossierRisk`
- `// stitch:DossierCatalysts`
- `// stitch:DossierCashflow`
- `// stitch:DossierComparables`

## Data Inputs

| Domain | Sources |
|---|---|
| Snapshot prices + yield | `nsw_vg_psi`, `domain_residential_search`, `nsw_rental_bond` |
| Days on market / clearance | `domain_sales_results` |
| Demographics | `abs_data_api`, `abs_seifa_sa2` |
| Population momentum | `abs_regional_population`, `tfnsw_tzp24` |
| Supply pipeline | `abs_building_approvals`, `nsw_online_da` |
| Catalysts | `nsw_sepp_precincts_regional_2021`, `nsw_lep_principal`, `tfnsw_*` (major infrastructure routes), planning district boundaries |
| Risk | `nsw_rfs_bfpl`, `nsw_planning_hazard`, `nsw_state_heritage`, LEP heritage |
| Crime | `bocsar_lga` (chloropleth context, not headline) |
| Comparables | `nsw_vg_psi` (last 12 mo, ranked by similarity) |
| Cashflow inputs | `cdr_prd_*` (current rates), `RatesConfig` (outgoings) |

All from `data-sources.md`; no new sources.

## Pydantic Models

```python
# backend/app/models/dossier.py
class DossierSnapshot(BaseModel):
    median_price_house: float | None
    median_price_unit: float | None
    growth_12mo_house_pct: float | None
    growth_12mo_unit_pct: float | None
    yield_gross_house_pct: float | None
    yield_gross_unit_pct: float | None
    median_dom_days: float | None
    auction_clearance_pct: float | None

class DossierDemographics(BaseModel):
    population: int | None
    population_growth_12mo_pct: float | None
    median_household_income_weekly: float | None
    owner_occupied_pct: float | None
    renter_pct: float | None
    median_age: float | None
    family_household_pct: float | None
    seifa_irsad_decile: int | None

class DossierSupply(BaseModel):
    das_lodged_12mo: int
    net_new_dwellings_approved_12mo: int
    state_precincts_active: list[str]   # named precincts overlapping the area
    pipeline_per_1000_dwellings: float | None

class DossierRisk(BaseModel):
    bushfire_summary: str               # "low", "moderate share", etc.
    bushfire_share_pct: float
    flood_share_pct: float
    heritage_state_count: int
    heritage_local_count: int
    contamination_sites: int

class Catalyst(BaseModel):
    name: str
    type: Literal["transport", "rezoning", "precinct", "infrastructure"]
    status: Literal["proposed", "approved", "under_construction", "complete"]
    distance_m: float
    source_id: str

class DossierCashflow(BaseModel):
    rent_weekly_median: float | None
    annual_rent: float | None
    outgoings_annual: float
    loan_principal_assumed: float
    rate_pct: float
    annual_repayment: float
    net_cashflow_annual: float
    is_negatively_geared: bool
    assumptions: list[str]

class DossierComparable(BaseModel):
    address: str
    dwelling_type: str
    beds: int | None
    baths: int | None
    car_spaces: int | None
    land_sqm: float | None
    sale_price: float
    sale_date: date
    days_on_market: int | None
    distance_m: float

class AreaDossier(BaseModel):
    boundary_code: str
    boundary_type: str          # sa2 | suburb | lga
    name: str
    user_brief_score: float | None
    snapshot: DossierSnapshot
    demographics: DossierDemographics
    supply: DossierSupply
    risk: DossierRisk
    catalysts: list[Catalyst]
    cashflow: DossierCashflow | None     # purchasers only
    comparables: list[DossierComparable]
    sources_used: list[SourceAttribution]
    layer_recency: dict[str, datetime]
```

## SQLite Schema (additions)

No new tables. Dossier is a *read* combining many tables. Denormalised view via SQL CTEs or, where perf matters, a precomputed materialised view per boundary refreshed nightly:

```sql
-- migration: dossier_snapshot_mat
CREATE TABLE dossier_snapshot_cache (
  boundary_code TEXT PRIMARY KEY,
  payload JSON NOT NULL,
  computed_at TEXT NOT NULL
);
```

Refresh job runs nightly + on relevant ingestion completion (sales, demographics, approvals).

## API Surface

| Operation | Method | Path |
|---|---|---|
| `getAreaDossier` | GET | `/areas/{boundary_code}/dossier?brief_id={id}` |
| `getComparables` | GET | `/areas/{boundary_code}/comparables?radius_m=…` |

`brief_id` optional. When provided, dossier includes `user_brief_score` + cashflow estimate using brief financials. When absent, returns generic dossier.

## Frontend Integration

Components:
- `components/dossier/Shell.tsx` — wraps `// stitch:DossierShell`; tabs for sections on mobile.
- One sub-component per section, all data-driven from `useAreaDossier`.
- `components/dossier/Cashflow.tsx` — exposes a small calculator: user can tweak rate/deposit/vacancy locally and see net cashflow update.

Hooks:
- `useAreaDossier(boundaryCode, briefId)` — TanStack query; cached per (boundary, brief.revision).
- `useComparables(boundaryCode, params)` — separate query (large payloads).

Map integration:
- Selecting a suburb polygon → opens dossier in right slot.
- Heatmap stays visible; dossier panel is scrollable.
- "Compare" button adds the boundary to a comparison set (M8).

## Scoring Contribution

None directly. Dossier *displays* the same component decomposition the scoring engine already produces.

## Edge Cases

| Case | Behaviour |
|---|---|
| No recent sales in area | Snapshot shows "Insufficient data" for that figure with explanation |
| New suburb / amalgamation | Boundary missing in `admin_boundary`; dossier returns 404 |
| Cashflow needs financials but brief lacks them | Cashflow section shows "Add financials to see cashflow" link to M2 |
| Source outage for a section | That section renders with grey state + retry chip |
| Heritage data conflict (state vs local) | Both counts shown; tooltip distinguishes |
| Pipeline data lag (ABS approvals quarterly) | Recency label notes "as of Q1 2026" |

## Verification

```bash
# Dossier composes from real tables
pytest backend/tests/test_dossier_compose.py -v

# Cashflow math correct vs golden inputs
pytest backend/tests/test_dossier_cashflow.py -v

# Source attribution complete
pytest backend/tests/test_dossier_attribution.py -v

# Materialised view stale-after triggers
pytest backend/tests/test_dossier_cache_refresh.py -v
```

Manual e2e:

```ts
test("dossier loads for Marrickville with brief", async ({ page }) => {
  await openMap(page, { briefId: 1 });
  await page.click("[data-suburb='Marrickville']");
  await expect(page.locator("[data-test=dossier-shell]")).toBeVisible();
  await expect(page.locator("text=Median household income")).toBeVisible();
  await expect(page.locator("[data-test=cashflow]")).toContainText(/\$[\d,]+/);
});
```

## Open Questions

- Comparable selection algorithm: at MVP, rank by (radius distance, dwelling type match, beds match, recency). Defer ML similarity.
- ANEF / aircraft noise integration: pull from `sydney_airport_anef` PDF parse at first; investigate Airservices spatial data on request later.
- Section ordering — investor vs owner-occupier should see different default orderings of sections. Cashflow before risk for investor; school catchments before cashflow for owner-occupier.
