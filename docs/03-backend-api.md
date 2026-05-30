# 03 — Backend API

FastAPI surface. Canonical place for routes. Feature docs reference operation IDs only.

## Stack

- **FastAPI** (Python 3.12, `uvicorn` ASGI).
- Routers grouped by feature module.
- OpenAPI 3.1 spec auto-generated → consumed by `openapi-typescript` for FE types.
- Auth: deferred at MVP. Single-user mode with `X-User-Id` dev header. Slot for Clerk/Auth.js JWT later.
- All responses JSON, snake_case, ISO 8601 timestamps with timezone.

## App Bootstrap

```python
# backend/app/main.py
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.routers import (
    briefs, financials, score, areas, listings, copilot,
    shortlist, dossier, admin,
)

app = FastAPI(
    title="LandIQ API",
    version="0.1.0",
    openapi_url="/api/openapi.json",
    docs_url="/api/docs",
)
app.add_middleware(CORSMiddleware, allow_origins=["http://localhost:3000"], allow_methods=["*"], allow_headers=["*"])

for r in (briefs, financials, score, areas, listings, copilot, shortlist, dossier, admin):
    app.include_router(r.router, prefix="/api")
```

## Route Map

| Method | Path | Operation ID | Module | Summary |
|---|---|---|---|---|
| POST | `/briefs` | `createBrief` | M1 | Start a new brief (empty or from chat seed) |
| GET | `/briefs/{id}` | `getBrief` | M1 | Read current brief |
| PATCH | `/briefs/{id}` | `patchBrief` | M1 | Partial update; bumps revision |
| POST | `/briefs/{id}/from-chat` | `seedBriefFromChat` | M1, M6 | Claude parses free text → structured brief |
| POST | `/briefs/{id}/financials` | `upsertFinancials` | M2 | Manual entry; recomputes capacity |
| POST | `/briefs/{id}/financials/scenario` | `runFinancialScenario` | M2 | What-if (rate, deposit, term) without saving |
| GET | `/briefs/{id}/financials/explain` | `explainFinancials` | M2 | Decomposition: borrowing capacity sources |
| POST | `/briefs/{id}/score` | `computeScore` | M3 | Trigger/return suitability heatmap for brief |
| GET | `/briefs/{id}/score/cells` | `listScoreCells` | M3 | Aggregated cell scores for FE (MVT-friendly subset) |
| GET | `/briefs/{id}/score/explain` | `explainScore` | M3 | "Show the working" for a cell or area |
| GET | `/tiles/score/{briefId}/{rev}/{z}/{x}/{y}.pbf` | `scoreTile` | M3, M4 | Vector tile for heatmap |
| GET | `/tiles/layer/{layerId}/{z}/{x}/{y}.pbf` | `layerTile` | M4 | Static layer tiles (zoning, hazard, etc.) |
| GET | `/layers` | `listLayers` | M4 | Toggleable map layers with attribution + recency |
| POST | `/areas/query` | `queryArea` | M5 | Click/polygon/radius → matching listings + summary |
| GET | `/areas/{boundary_code}/dossier` | `getAreaDossier` | M7 | Demographics, supply, sales, growth, risk |
| GET | `/areas/{boundary_code}/comparables` | `getComparables` | M7 | Recent comparable sales |
| GET | `/listings/{listing_id}` | `getListing` | M5 | Listing detail + per-listing scoring |
| GET | `/listings/{listing_id}/score` | `scoreListing` | M5 | Same scoring decomposition as for areas |
| POST | `/copilot/messages` | `sendCopilotMessage` | M6 | Append user message; stream assistant reply |
| GET | `/copilot/{briefId}/messages` | `listCopilotMessages` | M6 | Conversation history |
| POST | `/copilot/preview` | `previewMutation` | M6 | Tool-use proposal before commit |
| POST | `/copilot/confirm` | `confirmMutation` | M6 | Apply proposed brief mutation |
| POST | `/shortlist` | `addShortlistItem` | M8 | Save area or listing |
| GET | `/shortlist` | `listShortlist` | M8 | All saved items |
| DELETE | `/shortlist/{id}` | `removeShortlistItem` | M8 | Unsave |
| POST | `/comparisons` | `createComparison` | M8 | Side-by-side set |
| GET | `/comparisons/{id}` | `getComparison` | M8 | Comparison payload |
| POST | `/alerts` | `subscribeAlerts` | M8 | New-listing alert for a saved area + brief |
| GET | `/alerts/{id}/matches` | `listAlertMatches` | M8 | New matches since last check |
| GET | `/admin/ingest/runs` | `listIngestRuns` | meta | Ingest health |
| POST | `/admin/ingest/{source_id}/run` | `triggerIngest` | meta | Manual kick (dev only) |

## Conventions

### Response envelope

Direct objects for single-resource GETs. Lists wrap:

```json
{
  "items": [...],
  "page": { "cursor": "opaque", "next_cursor": "opaque", "has_more": true },
  "meta": { "computed_at": "2026-05-30T03:14:00Z" }
}
```

### Cursor pagination

`?cursor=<opaque>&limit=50`. Opaque cursor is base64-encoded `{last_id, last_sort_value}`. Default limit 50, max 200.

### Error envelope

```json
{
  "error": {
    "code": "BRIEF_NOT_FOUND",
    "message": "Brief 42 not found",
    "details": { "brief_id": 42 }
  }
}
```

Standard codes:
- `400 BAD_REQUEST` — validation failed (Pydantic detail attached)
- `401 UNAUTHENTICATED` — auth header missing/invalid (future)
- `403 FORBIDDEN` — user lacks access
- `404 NOT_FOUND` — resource id unknown
- `409 STALE_REVISION` — brief revision mismatch (optimistic concurrency)
- `422 UNPROCESSABLE` — semantically invalid (e.g. negative deposit)
- `429 RATE_LIMITED` — over per-IP quota
- `502 UPSTREAM_FAILED` — external feed unavailable (e.g. Claude API)
- `503 DEGRADED` — required data layer missing; result partial

### Idempotency

`POST` routes that mutate accept `Idempotency-Key` header. Server stores key + response for 24h; replays return cached response.

### Optimistic concurrency

`PATCH /briefs/{id}` requires `If-Match: <revision>`. Mismatch → 409.

### Rate limit headers

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 47
X-RateLimit-Reset: 1717070000
```

## Request/Response Shapes (selected)

### `POST /briefs` request

```python
class BriefCreate(BaseModel):
    transaction: TransactionType
    purpose: Purpose | None = None
    seed_from_chat: str | None = None
```

### `POST /areas/query` request

```python
class AreaQuery(BaseModel):
    brief_id: int
    geometry: GeoJSONGeometry          # POLYGON or POINT+radius_m
    radius_m: float | None = None
    sort: Literal["fit_score", "price_asc", "newest"] = "fit_score"
    limit: int = Field(default=50, le=200)
    cursor: str | None = None
```

Response:

```python
class AreaQueryResponse(BaseModel):
    items: list[ListingResult]
    summary: AreaSummary                # count, total_value, mean_rent_tenure, median_yield, etc.
    page: Page

class ListingResult(BaseModel):
    listing_id: str
    fit_score: float
    fit_drivers: list[str]              # top 3 explanations
    address: str
    price_display: str
    bedrooms: int | None
    bathrooms: int | None
    car_spaces: int | None
    image_url: str | None
    distance_to_anchors_m: dict[str, float]
```

### `POST /briefs/{id}/score` response

```python
class ScoreResponse(BaseModel):
    brief_revision: int
    top_areas: list[AreaScore]          # top 20 SA2s
    weights_applied: dict[str, float]   # {wA, wP, wL, wR, wV}
    coverage_pct: float                 # share of GS cells scored (NFR-06)
    layer_recency: dict[str, datetime]  # per-component last-updated
    tile_url: str                       # /tiles/score/{id}/{rev}/{z}/{x}/{y}.pbf

class AreaScore(BaseModel):
    sa2_code: str
    suburb: str
    score: float
    decomposition: dict[ScoreComponentType, float]   # weighted contributions
    drivers: list[str]                  # top 3 in plain English
```

### `POST /copilot/messages` (streaming)

`Content-Type: application/json` body:

```python
class CopilotMessageIn(BaseModel):
    brief_id: int
    text: str
```

Streams SSE events:

```
event: token         data: {"text": "Dropping min land"}
event: tool_call     data: {"name": "mutate_brief", "args": {...}, "preview": {...}}
event: tool_result   data: {"result": {"matches_delta": +38, "lifestyle_avg_delta": -2.1}}
event: done          data: {"message_id": 123}
```

Frontend can render typewriter output + render the "Apply" / "Undo" buttons inline.

## Tile Routes

```
GET /tiles/score/{briefId}/{rev}/{z}/{x}/{y}.pbf
GET /tiles/layer/{layerId}/{z}/{x}/{y}.pbf
```

- `briefId` + `rev` form the cache key. New rev = new tile pyramid.
- `Cache-Control: public, max-age=3600, immutable` once `rev` is sealed (brief mutates again → new rev).
- 404 when tile is empty (saves bandwidth + lets MapLibre skip).
- Built ahead of time per brief revision into PMTiles file, served via range requests; route is a thin shim. See `05-scoring-engine.md`.

## OpenAPI → TypeScript Codegen

```bash
# backend
uvicorn app.main:app --reload
curl http://localhost:8000/api/openapi.json > ../frontend/lib/openapi.json

# frontend
pnpm dlx openapi-typescript ./lib/openapi.json -o ./lib/api-types.ts
```

Run codegen on every backend change in dev (file watcher hook); commit `api-types.ts` so FE typecheck is repeatable. Wrapper in `frontend/lib/api.ts` builds a typed `fetch` client.

## Auth (Deferred)

MVP: single demo user. `X-User-Id` header on every request, defaults to `1`. Brief/financials scoped by `user_id`.

Post-MVP plan (out of scope for this doc): Clerk JWT in `Authorization: Bearer …`; middleware extracts `user_id`; same scoping. CDR consents stored against `user_id` with separate audit table.

## Observability

- Structured logs (`structlog`) with `request_id`, `user_id`, `brief_id`.
- `/api/healthz` returns DB + ingestion freshness.
- `/api/readyz` returns 200 only if last ingest run for critical sources (cadastre, zoning, listings) succeeded within SLA window.

## Performance

- Hot reads (`getBrief`, `listScoreCells`, `queryArea`) targeted <200ms p95.
- `computeScore` is the heaviest synchronous op; offload heavy lifting to a background task that returns `202 Accepted` + `tile_url` placeholder if it takes >1s; FE polls `/score/cells` until ready. In practice the precomputed-components design keeps it under 1s.
- SQLite WAL mode + read connections from a pool.

## Verification

```bash
# OpenAPI valid
uvicorn app.main:app &
curl -s http://localhost:8000/api/openapi.json | python -m openapi_spec_validator -

# Round-trip
http POST :8000/api/briefs transaction=buy purpose=occupy
http PATCH :8000/api/briefs/1 If-Match:1 dwelling:='{"types":["house"],"beds":3}'

# Stale revision rejected
http PATCH :8000/api/briefs/1 If-Match:0 dwelling:='{}' # → 409

# OpenAPI → TS round-trip
pnpm dlx openapi-typescript ./lib/openapi.json -o ./lib/api-types.ts
pnpm tsc --noEmit

# Pytest contract tests
pytest backend/tests/test_routes_*.py -v
```

## Open Items

- Rate-limit backend: per-IP at MVP; per-user post-auth. Use `slowapi` middleware.
- Streaming framework: SSE for MVP simplicity; consider WebSocket if cancellation becomes important.
- `POST /copilot/messages` cost guardrail: per-brief daily Claude token budget; degrade to filter-only mode when exceeded.
