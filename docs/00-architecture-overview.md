# 00 — Architecture Overview

## Purpose

Anchors every other doc. Anyone joining the project reads this first, then exactly one feature doc, and can build that feature without rereading anything else.

## Product in one paragraph

LandIQ collapses fragmented property research (listings + budget + commute + risk + planning + demographics) into one map. User describes brief → SQLite stores it → scoring engine paints Greater Sydney red→green against the brief → user interrogates clicks/radius → ranked live listings come back → conversational co-pilot mutates the brief in plain language with previewed tradeoffs.

## System Diagram

```
┌────────────────────────────────────────────────────────────────────┐
│  Frontend  (Next.js App Router, TypeScript, MapLibre GL JS)        │
│                                                                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐            │
│  │ Intake / │  │  Map +   │  │ Results  │  │ Co-pilot │            │
│  │  Brief   │  │ Heatmap  │  │  Panel   │  │   Chat   │            │
│  │ (Stitch) │  │          │  │          │  │          │            │
│  └────┬─────┘  └─────┬────┘  └─────┬────┘  └─────┬────┘            │
│       │              │             │             │                 │
│       └──────────────┴─── Zustand brief store ───┘                 │
│                            ↕  TanStack Query (typed via openapi-ts)│
└─────────────────────────┬──────────────────────────────────────────┘
                          │ HTTPS / JSON
                          │ + static PMTiles (suitability heatmap)
┌─────────────────────────▼──────────────────────────────────────────┐
│  Backend  (FastAPI, Python 3.12, uvicorn)                          │
│                                                                    │
│  /briefs   /financials   /score   /areas   /listings   /copilot    │
│      │          │           │        │         │           │       │
│      ▼          ▼           ▼        ▼         ▼           ▼       │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  SQLModel ORM  (Pydantic-native tables)                      │  │
│  └──────────────────────────────────────────────────────────────┘  │
│      │                                                             │
│      ▼                                                             │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  SQLite + SpatiaLite  (single file: data/landiq.sqlite)      │  │
│  │  R-tree indexes on every geometry column                     │  │
│  │  H3 res 8 compute grid for scoring                           │  │
│  └──────────────────────────────────────────────────────────────┘  │
│      ▲                                                             │
│      │ idempotent upserts                                          │
│  ┌───┴──────────────────────────────────────────────────────────┐  │
│  │  Ingestion  (Python requests + tenacity + Pydantic)          │  │
│  │  APScheduler in-process cron, cadence per sources.yaml       │  │
│  │  One connector module per source group                       │  │
│  └──┬──────────────────┬──────────────────┬───────────────────┬─┘  │
└─────┼──────────────────┼──────────────────┼───────────────────┼────┘
      ▼                  ▼                  ▼                   ▼
 NSW Spatial         ABS Data API      Domain API        Anthropic
 Services /          / SDMX            (OAuth2)          Claude API
 Planning Portal /                                       (co-pilot
 RFS / VG / etc.                                          tool use)
 (Bucket A/B)                                            (LLM
                                                          inference)
```

## Request Lifecycle — "brief change → new heatmap"

1. User edits filter or chats with co-pilot.
2. Frontend updates Zustand brief store.
3. TanStack Query `POST /briefs/{id}/score` with new brief revision.
4. Backend: scoring service loads precomputed component layers (A, P, L, R, V) for every H3 cell in Greater Sydney from SQLite. Applies user's weight vector. Emits decomposed contributions.
5. Backend returns top-N areas (suburb/SA2 aggregated) + cell-level scores as MVT for the map layer.
6. Frontend swaps the heatmap source; map re-paints. Right-panel "show the working" reads decomposition.
7. Target: <2s end-to-end on broadband.

## Request Lifecycle — "click area → ranked listings"

1. User clicks suburb/SA2 polygon (or draws radius).
2. Frontend sends region geometry to `POST /areas/query` with current brief ID.
3. Backend filters `listing` table by geometry + brief constraints (budget, beds, etc.). Computes per-listing fit score using same A/P/L/R/V formula at point level. Returns ranked list + summary stats.
4. Frontend right-panel renders cards; map shows pins.

## Request Lifecycle — "ingestion tick"

1. APScheduler fires (cadence per `sources.yaml`, e.g. `nsw_rfs_bfpl` weekly, `domain_residential_search` hourly).
2. Connector calls source via `requests` with tenacity retry.
3. Raw response → Pydantic model (validates shape, fails loud on schema drift).
4. Pydantic → SQLModel upsert into source-specific table (idempotent on natural key).
5. Score recomputation queue marks affected H3 cells dirty.
6. Background score recomputer writes new component values; MVT tiles regenerated for dirty bbox.

## Stack Rationale (decisions locked)

| Concern | Choice | Why not alternatives |
|---|---|---|
| Backend | **FastAPI** | Flask lacks Pydantic-native types; Django too heavy; Express wrong language for ingestion |
| ORM | **SQLModel** | Same class is the API schema + DB table → no duplication. Plain SQLAlchemy would force separate Pydantic models. |
| DB | **SQLite + SpatiaLite** | PostgreSQL/PostGIS is more powerful but adds ops. SQLite file ships with the app; SpatiaLite gives R-tree + geometry types. Scale fine for single-city compute grid (~30k H3 res-8 cells over Greater Sydney). |
| Map lib | **MapLibre GL JS** | Mapbox costs per session beyond free tier; MapLibre forked, OSS, identical API surface. |
| Tiles | **PMTiles** | Single-file, range-request hostable on any static server. No tile server to run. |
| FE | **Next.js App Router** | SSR shell for fast first paint; Stitch outputs React; `app/` directory groups routes naturally. |
| LLM | **Claude (claude-sonnet-4-6)** | Strong tool use, low latency, suits state-mutating chat. |

## Data Flow Boundaries

- **External feeds → ingestion**: HTTPS only, retry+backoff, no PII leaves AU.
- **Ingestion → DB**: idempotent upsert keyed on source natural ID + ingest timestamp.
- **DB → API**: all reads through SQLModel sessions; no raw SQL in route handlers.
- **API → FE**: typed via OpenAPI → `openapi-typescript`; FE never crafts unchecked URLs.
- **FE → user financials**: stored encrypted at rest, server-side only; never logged.
- **LLM → user**: co-pilot output never carries unverified figures; every number flows through the scoring/affordability service.

## Geographic Scope

PRD §14 calls for a Phase 0 slice. **Decision: ship full Greater Sydney GCCSA from day one.** Reasoning: scoring engine compute is dominated by precomputed component layers; doing all of Greater Sydney costs only marginally more than a slice (~30k vs ~3k H3 res-8 cells), and an honest demo needs suburbs the user actually cares about (their own). LGAs with patchy data (e.g. some flood study gaps) degrade gracefully per NFR-06.

## Performance Targets

| Operation | Target |
|---|---|
| Initial heatmap render | <3s broadband |
| Brief change → re-score | <2s |
| Area click → ranked listings | <2s |
| Ingestion tick (one source) | <30s typical, <5min worst case |

Architectural lever for re-score speed: components are precomputed, brief change is a vector dot product over precomputed columns → no external calls in the hot path.

## Compliance Stance (summary; see M2 for detail)

Indicative, never advice. Affordability copy frames everything as "indicative and educational only, not credit assistance." CDR (open banking) deferred until intermediary partner + legal review. Direct property is generally outside AFSL territory.

## Repo Layout (see plan file for full tree)

- `docs/` — these design docs
- `backend/app/` — FastAPI + SQLModel + ingestion + scoring + copilot
- `backend/alembic/` — migrations
- `frontend/app/` — Next.js App Router
- `frontend/components/` — Stitch-imported + custom

## Reading Order for New Contributors

1. This file (`00-architecture-overview.md`)
2. `data-sources.md` — what feeds the system
3. `02-database-schema.md` — what shape data takes
4. Feature doc for whatever you're building
5. The cross-cutting doc(s) the feature depends on

## Open Items

- Hosting: SQLite means single-node. Acceptable for MVP. Read replica via Litestream possible later.
- Backup: Litestream replication to S3/R2 for prod.
- Observability: add OpenTelemetry once API is stable; defer for MVP.
