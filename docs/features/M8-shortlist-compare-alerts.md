# M8 — Shortlist, Comparison, Alerts, Export

## Purpose

Let the user save areas and properties, compare them side-by-side, get alerts when new matching listings appear, and export a brief summary to share or hand off. PRD §M8.

This is the "what to do next" surface — turning insight into action.

## User Stories

- As **any user**, I want to save areas and properties to revisit, so that I don't have to re-find them.
- As **any user**, I want to compare 3 areas (or 3 listings) side-by-side on the same dimensions, so that I can make a tradeoff.
- As **any user**, I want to be alerted when a new matching listing appears in a saved area, so that I don't have to keep checking.
- As **any user**, I want to export my brief + shortlist as a one-page PDF, so that I can share with a partner or broker.

## UX Surface

`/shortlist` and `/compare/[id]` routes.

### Shortlist

```
┌── Saved ─────────────────────────────────────────────────┐
│  Areas (3)        Listings (5)                           │
│                                                          │
│  Marrickville  · score 78 · 47 active · ▲                │
│    "Walking to station, under budget"        Compare ☐  │
│                                                          │
│  Earlwood      · score 72 · 31 active · ─                │
│    "Quieter, deeper budget headroom"          Compare ☐  │
│                                                          │
│  Tempe         · score 70 · 18 active · ▼ flight noise   │
│    "Flooding cell south end"                  Compare ☐  │
│                                                          │
│  [ Compare 3 selected → ]   [ Set alerts ]   [ Export ]  │
└──────────────────────────────────────────────────────────┘
```

### Comparison

```
┌── Compare: Marrickville · Earlwood · Tempe ──────────────────────────┐
│                       Marrickville   Earlwood       Tempe            │
│  Score (you)          78             72             70               │
│  Median house price   $1.21m         $1.05m         $1.18m           │
│  Yield (house)        3.1%           3.4%           3.6%             │
│  Commute to Pyrmont   26m            32m            22m              │
│  Walk to station      9m             7m             5m               │
│  Flood share          1.5%           0.6%           14%   ▲          │
│  Bushfire             low            low            low              │
│  School catchment     yes            yes            n/a              │
│  Population growth    1.8%           1.2%           0.9%             │
│  Active listings      47             31             18               │
│                                                                      │
│  Driver split:                                                       │
│  Affordability                                                       │
│  Lifestyle                                                           │
│  Risk                                                                │
│  Value signals                                                       │
└──────────────────────────────────────────────────────────────────────┘
```

Stitch frames:
- `// stitch:ShortlistShell`
- `// stitch:ShortlistAreaCard`
- `// stitch:ShortlistListingCard`
- `// stitch:CompareTable`
- `// stitch:AlertsModal`
- `// stitch:ExportDialog`

## Data Inputs

| Need | Source |
|---|---|
| Saved area metadata | `admin_boundary`, `M7` dossier compose |
| Saved listing metadata | `listing` + score |
| Comparison metrics | Same sources as M7 dossier |
| Alert matches | hourly `domain_residential_search` ingestion + saved brief constraints |
| Export rendering | Server-side HTML → PDF (Playwright headless) |

No new external sources; reuses everything.

## Pydantic Models

```python
# backend/app/models/shortlist.py
class ShortlistType(str, Enum):
    AREA = "area"
    LISTING = "listing"

class ShortlistItemCreate(BaseModel):
    item_type: ShortlistType
    ref_id: str            # boundary code or listing id
    note: str | None = None

class ShortlistItemRead(BaseModel):
    id: int
    item_type: ShortlistType
    ref_id: str
    title: str             # human label (suburb name or address)
    note: str | None
    saved_at: datetime
    current_score: float | None
    score_trend: Literal["up", "flat", "down"] | None
    active_listings: int | None

class ComparisonCreate(BaseModel):
    name: str | None = None
    item_ids: list[int] = Field(min_length=2, max_length=4)

class ComparisonMetric(BaseModel):
    label: str
    values: list[str | float | None]   # one per item in declared order
    direction: Literal["higher_better", "lower_better", "neutral"]
    source_ids: list[str]

class ComparisonRead(BaseModel):
    id: int
    name: str | None
    items: list[ShortlistItemRead]
    metrics: list[ComparisonMetric]

class AlertCreate(BaseModel):
    brief_id: int
    boundary_code: str
    channels: list[Literal["in_app", "email"]] = ["in_app"]

class AlertMatch(BaseModel):
    listing_id: str
    address: str
    price_display: str
    fit_score: float
    listed_at: datetime
    matched_at: datetime
```

## SQLite Schema (additions)

`ShortlistItem`, `ComparisonSet`, `AlertSubscription` already in `02-database-schema.md`. No additions.

Alert worker reads `last_matched_listing_ids` to avoid duplicate notifications.

## API Surface

| Operation | Method | Path |
|---|---|---|
| `addShortlistItem` | POST | `/shortlist` |
| `listShortlist` | GET | `/shortlist` |
| `removeShortlistItem` | DELETE | `/shortlist/{id}` |
| `createComparison` | POST | `/comparisons` |
| `getComparison` | GET | `/comparisons/{id}` |
| `subscribeAlerts` | POST | `/alerts` |
| `listAlertMatches` | GET | `/alerts/{id}/matches` |

Export endpoint:

```
POST /briefs/{id}/export
```

Returns a presigned URL (for now, a local file path served from `/static/exports/`) to a PDF rendered server-side. Body chooses sections (brief summary, shortlist, comparisons, dossier per area, dossier per listing).

## Frontend Integration

Components:
- `components/shortlist/Shell.tsx` — wraps `// stitch:ShortlistShell`.
- `components/shortlist/AreaCard.tsx` — reads `useShortlist()`.
- `components/shortlist/ListingCard.tsx` — reads `useShortlist()`.
- `components/compare/Table.tsx` — wraps `// stitch:CompareTable`; rows are metrics, columns are items.
- `components/alerts/Modal.tsx` — wraps `// stitch:AlertsModal`.
- `components/export/Dialog.tsx` — wraps `// stitch:ExportDialog`.

Hooks:
- `useShortlist()` — TanStack query (`["shortlist"]`).
- `useAddShortlistItem()` — mutation; optimistic insert.
- `useComparison(id)` — TanStack query.
- `useAlertMatches(id)` — TanStack query, refetch every 60s when alerts modal open.

State:
- Saved selection for comparison persisted in URL params on `/shortlist`.
- Compare-in-progress kept in `useUI`.

## Alert Worker

```python
# backend/app/alerts/worker.py
def run_alert_tick():
    for sub in active_subscriptions():
        brief = load_brief(sub.brief_id)
        boundary = load_boundary(sub.boundary_code)
        matches = find_matches(boundary.geom, brief)
        new = [m for m in matches if m.id not in sub.last_matched_listing_ids]
        if new:
            persist_matches(sub.id, new)
            deliver(sub, new)        # in_app via DB row; email via SES (later)
        sub.last_matched_listing_ids = [m.id for m in matches]
        sub.last_checked_at = utcnow()
```

Scheduled by APScheduler hourly (matches listings ingestion cadence).

## Export Pipeline

1. Server renders an HTML page using a stripped-down template (Tailwind subset).
2. `playwright` headless Chromium prints to PDF.
3. PDF saved to `backend/data/exports/{user_id}/{brief_id}_{ts}.pdf`.
4. URL returned to FE.

Template sections:
- Brief summary (transaction, anchors, dwelling, weights).
- Affordability envelope (one decimal).
- Top 5 areas with score + 2 drivers each.
- Shortlist contents.
- Comparison snapshot (if comparison_id provided).

Always footer: "Indicative only. Not financial advice. Generated by LandIQ on {date}. Sources: …"

## Scoring Contribution

None directly. M8 *reuses* scores. Alerts watch for new listings whose computed `fit_score` exceeds a configurable threshold (default 60).

## Edge Cases

| Case | Behaviour |
|---|---|
| User saves an item twice | Idempotent; second POST returns the existing row |
| Comparison contains heterogeneous types (area + listing) | Metric set adapts; rows that don't apply show `—` |
| Listing in shortlist goes off-market | Card shows "no longer listed" badge; not removed; user choice |
| Alert match deluge (>20/hr) | Throttled to digest mode; UI summarises |
| Export PDF generation failure | Returns 502; surface "Export failed, try again" |
| Export request for a brief without financials | Section omitted with a "Connect financials to include affordability" note |

## Verification

```bash
# Shortlist round-trip + idempotency
pytest backend/tests/test_shortlist.py -v

# Comparison metric correctness
pytest backend/tests/test_comparison_metrics.py -v

# Alert worker emits new matches only
pytest backend/tests/test_alert_worker.py -v

# Export pipeline
pytest backend/tests/test_export.py -v   # asserts PDF non-zero size, contains "Indicative only"
```

Manual e2e:

```ts
test("save 3 areas, compare, export", async ({ page }) => {
  await openMap(page, { briefId: 1 });
  await page.click("[data-suburb='Marrickville']");
  await page.click("[data-test=save-area]");
  await page.click("[data-suburb='Earlwood']");
  await page.click("[data-test=save-area]");
  await page.click("[data-suburb='Tempe']");
  await page.click("[data-test=save-area]");
  await page.goto("/shortlist");
  await page.check("[data-test=compare-checkbox]");  // selects all 3
  await page.click("text=Compare 3 selected");
  await expect(page.locator("[data-test=compare-table]")).toBeVisible();
  await page.click("text=Export");
  const url = await page.locator("[data-test=export-url]").getAttribute("href");
  expect(url).toMatch(/\.pdf$/);
});
```

## Open Questions

- Email delivery for alerts at MVP — defer. In-app only. Add Postmark/SES post-MVP.
- Broker referral hand-off (PRD §6 step 9) — out of release per PRD §M8 priority W; flagged for v0.2 once compliance is sorted.
- "Save brief as preset" so the user can switch personas without losing tuning — promising, parked under M3 open questions.
