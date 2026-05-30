# M4 — Map Experience

## Purpose

Render Greater Sydney as a live, personalised suitability heatmap with toggleable data layers. The map is the product. PRD §M4.

## User Stories

- As **any user**, I want to see the whole city scored against my brief, so that I find places I'd never have searched for.
- As **any user**, I want to toggle layers (zoning, flood, transit) on/off, so that I can interrogate why an area scores the way it does.
- As **any user**, I want to know how recent each layer's data is, so that I trust it.
- As a **mobile user**, I want to swipe between map and results, so that I'm not fighting a desktop layout.

## UX Surface

Single full-viewport `/map` route.

```
┌─────┬──────────────────────────────────────────────┬────────────────┐
│     │                                              │  Results /     │
│  L  │            MapLibre GL JS map                │  Area panel    │
│  a  │                                              │  / Dossier     │
│  y  │   (suitability heatmap fills viewport)       │  / Co-pilot    │
│  e  │                                              │                │
│  r  │                                              │  (right slot — │
│  s  │   ┌── score legend ──┐                       │   one of M5/M7 │
│     │   │ 0 ━━━━━━━━ 100   │                       │   /M6 active)  │
│     │   └──────────────────┘                       │                │
│     │                                              │                │
│     │                                              │                │
│     │   ┌── draw radius ──┐                        │                │
│     │   │ ⊙               │                        │                │
│     │   └─────────────────┘                        │                │
└─────┴──────────────────────────────────────────────┴────────────────┘
```

Left rail: layer toggles (collapsible).
Right slot: context-dependent (Results panel by default; opens to Dossier on area click; Co-pilot drawer overlays).

Stitch frames:
- `// stitch:MapShell`
- `// stitch:LayerPanel`
- `// stitch:LayerToggleRow` (per layer with source + recency)
- `// stitch:MapToolbar` (search, draw, share)
- `// stitch:ScoreLegend`

Mobile: map full-screen with a bottom sheet (3 snap points). Layer panel becomes a modal accessed from the toolbar. Co-pilot becomes a full-screen takeover.

## Data Inputs

Two kinds of map data:

1. **Personalised heatmap tile pyramid** (per brief revision) — built by the scoring engine (`05-scoring-engine.md`) served from `/tiles/score/{briefId}/{rev}/...`.
2. **Static / shared layer tiles** — built once per ingestion run for each public layer, shared across users. Served from `/tiles/layer/{layerId}/...`.

Layers and their sources (from `data-sources.md`):

| Layer ID | Source(s) | Cadence |
|---|---|---|
| `zoning` | `nsw_lep_principal` | monthly |
| `fsr` | `nsw_lep_principal` (FSR sub-layer) | monthly |
| `height` | `nsw_lep_principal` (height sub-layer) | monthly |
| `bushfire` | `nsw_rfs_bfpl` | weekly |
| `flood` | `nsw_planning_hazard` + `nsw_ses_flood_portal` | weekly |
| `heritage` | `nsw_state_heritage` + LEP heritage | monthly |
| `school_catchments_primary` | `nsw_school_catchments` | nightly |
| `school_catchments_secondary` | `nsw_school_catchments` | nightly |
| `transit_stops` | `tfnsw_gtfs_static` (point) | daily |
| `transit_isochrone_15m` | `tfnsw_trip_planner` (derived per anchor) | daily refresh |
| `parks` | `nsw_npws_estate` + council parks | monthly |
| `recent_sales` | `nsw_vg_psi` (last 12 mo points) | weekly |
| `dwelling_approvals` | `abs_building_approvals` (chloropleth by SA2) | monthly |
| `seifa_irsad` | `abs_seifa_sa2` | annual |
| `da_active` | `nsw_online_da` (last 6 mo) | daily |
| `airport_anef` | `sydney_airport_anef` | annual |
| `contamination` | `epa_contaminated_land` | quarterly |

Each layer carries attribution + `source_version` shown in the legend.

## Pydantic Models

```python
# backend/app/models/layers.py
class LayerMeta(BaseModel):
    id: str
    name: str
    category: Literal["planning", "hazard", "amenity", "transit", "market", "demographic"]
    description: str
    sources: list[str]          # source IDs from data-sources.md
    last_updated: datetime
    license: str
    tile_url: str
    style_id: str               # references a paint preset in style.json

class LayerListResponse(BaseModel):
    items: list[LayerMeta]
    score_layer: LayerMeta      # the personalised heatmap as a "layer" too
```

## SQLite Schema (additions)

None new. Tile metadata derived at build time from ingestion + schema timestamps. Style presets ship in `frontend/public/styles/landiq.json`.

## API Surface

| Operation | Method | Path |
|---|---|---|
| `listLayers` | GET | `/layers` |
| `layerTile` | GET | `/tiles/layer/{layerId}/{z}/{x}/{y}.pbf` |
| `scoreTile` | GET | `/tiles/score/{briefId}/{rev}/{z}/{x}/{y}.pbf` |

`listLayers` returns metadata for the legend + layer panel. The FE never hard-codes layer IDs except for the score layer.

## Frontend Integration

Components:
- `components/map/MapShell.tsx` — initialises MapLibre, adds PMTiles protocol.
- `components/map/HeatmapLayer.tsx` — score tile source + paint.
- `components/map/Layer.tsx` — generic wrapper; reads `LayerMeta` and adds source + layer to the map.
- `components/map/LayerPanel.tsx` — wraps `// stitch:LayerPanel`; lists `useLayers()`.
- `components/map/ScoreLegend.tsx` — uses `useBriefScore` for the active scale + recency.
- `components/map/DrawTools.tsx` — MapLibre GL Draw; emits geometry to results panel.
- `components/map/SearchBar.tsx` — address/suburb search; uses `nsw_point` autocomplete; flies map to result.

Hooks:
- `useLayers()` — TanStack query (`["layers"]`); long stale time.
- `useBriefScore(briefId)` — for the heatmap.
- `useMapViewport()` — Zustand UI state (lng/lat/zoom).
- `useSelectedArea()` — Zustand UI state.

State touched in `useUI`:
- `viewport` (lng, lat, zoom).
- `activeLayers: string[]` — set of visible layer IDs.
- `selectedFeature` — `{kind, ref}` for area or cell or listing.

Interactions:
- Pan/zoom → throttled `viewport` save (1s after settle) for URL sharing.
- Hover cell → tooltip with score + top driver.
- Click cell → load `useScoreExplain("cell", h3)`; opens "show the working".
- Click suburb polygon → load `useAreaDossier(boundaryCode)`; opens M7.
- Click draw button → enter draw mode; on polygon complete, post to M5 query.

URL state: `/map?brief=42&v=11&lng=151.21&lat=-33.87&layers=zoning,bushfire`. Shareable / bookmarkable.

## Scoring Contribution

None directly. Renders the score; doesn't compute it.

## Performance

- Map shell SSR-able shell; client-side hydration loads MapLibre lazily.
- Tile responses cacheable. Score tiles immutable per `(briefId, rev)`; layer tiles cacheable for 24h.
- Layer toggle: layers added/removed on map; tile source kept in source cache for fast re-toggle.
- Mobile: cap to 3 simultaneous overlay layers; warn beyond.

Targets:
- Initial heatmap render <3s (NFR-01).
- Layer toggle perceptible response <100ms; tile load <500ms typical.
- Smooth pan/zoom at 60fps on a mid-range Android.

## Accessibility (NFR-08)

- Map has an accessible list fallback at `/areas?brief={id}` showing top-N ranked areas in a sortable table with scores + drivers.
- Layer panel keyboard navigable.
- Colour-blind toggle: red→green palette replaced with a perceptually uniform palette (viridis) + a hatching pattern for hard-gated areas.

## Edge Cases

| Case | Behaviour |
|---|---|
| Heatmap tiles still building | Show low-res placeholder + skeleton; auto-refresh on completion notification |
| Layer source down | Show layer in panel as "data temporarily unavailable" with grey state |
| User opens dozens of layers | Soft-warn at 5, cap at 8; UI explains why |
| User drags map far outside Greater Sydney | Layers fade; banner: "LandIQ covers Greater Sydney only — drag back" |
| Sharing URL with stale brief revision | Backend returns 410 Gone; FE prompts to re-score |

## Verification

```bash
# Map shell renders without runtime errors
pnpm test:e2e tests/e2e/map-shell.spec.ts

# Layer add/remove cycle
pnpm test frontend/components/map/Layer.test.tsx

# Tile route caching
curl -sI http://localhost:8000/api/tiles/layer/zoning/12/3779/2486.pbf | grep -i cache-control

# Score tile route 404 on empty cell
curl -o /dev/null -w '%{http_code}\n' http://localhost:8000/api/tiles/score/1/1/14/16000/0.pbf
# expect 404
```

## Open Questions

- Style.json colour direction: start neutral (OSM Bright) and pop the heatmap; reconsider after Stitch design lands.
- 3D buildings layer at MVP? Defer — depends on Geoscape Buildings (paid).
- Transit isochrone for the user's actual anchors as a draggable overlay — promising, parked behind perf check.
