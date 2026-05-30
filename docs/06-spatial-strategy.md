# 06 — Spatial Strategy

How geometry is stored, queried, reprojected, indexed, tiled, and served. Cross-cutting; consumed by ingestion, scoring, and the map.

## Decisions

| Concern | Decision |
|---|---|
| DB extension | **SpatiaLite** (4.x) loaded on every connection |
| Storage CRS | **WGS84 / EPSG:4326** for all geometry columns |
| Wire CRS | EPSG:4326 (GeoJSON + MVT) |
| Source CRS | NSW services are mostly **GDA2020 / EPSG:7844** or **GDA94 / EPSG:4283**; always reproject at ingestion |
| Geometry serialisation | **WKB** in DB; **GeoJSON** on the wire to FE; **MVT** for tiles |
| Spatial index | **R-tree** via `CreateSpatialIndex` on every geometry column |
| Compute grid | **H3 resolution 8** hexagons (~0.74 km², edge ~460m), ~30k cells over Greater Sydney |
| Python geometry | **Shapely 2.x** |
| Reprojection | **`pyproj`** |
| H3 binding | **`h3-py`** |
| Tile generation | **`tippecanoe`** → MBTiles → **PMTiles** convert |
| Tile serving | **PMTiles HTTP range requests** (static) at MVP; **`martin`** dynamic for prod if needed |
| Map lib | **MapLibre GL JS** |

## CRS Strategy

NSW spatial services advertise `outSR=4326` but several silently return GDA2020 coords. Difference between GDA2020 and WGS84 is small (~1.7m today) but grows with time — enough to misalign cadastre with addresses on close inspection.

Policy:
1. Always pass `outSR=4326` to ArcGIS REST.
2. Inspect the first feature's `spatialReference.wkid` — if 7844 or 4283, log + reproject manually.
3. Store WGS84.
4. Keep a `source_crs` column only on debug tables; production tables assume EPSG:4326.

Reprojection helpers:

```python
# backend/app/spatial/crs.py
from pyproj import Transformer

GDA2020_TO_WGS84 = Transformer.from_crs(7844, 4326, always_xy=True).transform
GDA94_TO_WGS84   = Transformer.from_crs(4283, 4326, always_xy=True).transform

def ensure_wgs84(geom: BaseGeometry, src_srid: int) -> BaseGeometry:
    if src_srid in (4326,):
        return geom
    if src_srid in (7844,):
        return shapely_transform(GDA2020_TO_WGS84, geom)
    if src_srid in (4283,):
        return shapely_transform(GDA94_TO_WGS84, geom)
    raise ValueError(f"Unsupported source CRS {src_srid}")
```

For area / distance calculations we project to **GDA2020 / MGA Zone 56 (EPSG:7856)** since Greater Sydney sits in MGA56 — gives metres without distortion.

## SpatiaLite Setup

Per `02-database-schema.md`, every connection loads `mod_spatialite` and calls `InitSpatialMetaData(1)` once at DB creation. Geometry columns declared with explicit SRID:

```sql
SELECT AddGeometryColumn('cadastre_parcel', 'geom', 4326, 'MULTIPOLYGON', 'XY');
SELECT CreateSpatialIndex('cadastre_parcel', 'geom');
```

In Alembic migrations these run as plain `op.execute(...)` after table creation.

R-tree shadow tables: SpatiaLite creates `idx_cadastre_parcel_geom_node`, `_parent`, `_rowid` automatically. Use them via SpatiaLite spatial functions:

```sql
SELECT cp.id FROM cadastre_parcel cp
WHERE cp.ROWID IN (
  SELECT pkid FROM idx_cadastre_parcel_geom
  WHERE xmin <= 151.20 AND xmax >= 151.18
    AND ymin <= -33.86 AND ymax >= -33.88
)
AND ST_Intersects(cp.geom, ST_GeomFromText(:wkt, 4326));
```

The R-tree filters by bbox first; `ST_Intersects` confirms precise overlap.

## H3 Compute Grid

Why H3:
- Uniform-area hexagons → unbiased aggregation.
- Built-in parent/child relationship → zoom-friendly aggregation up to SA2 / suburb without re-binning.
- Fast neighbour lookup for amenity-density scoring.
- Library support in Python, JS, SQL.

Resolution choice:
- **Res 8** (avg area 0.74 km², edge 460m) — matches the granularity at which "this corner is good, that corner is bad" actually makes sense in Sydney; 30k cells over Greater Sydney is comfortably tractable in SQLite.
- Display aggregates to SA2 (res 6/7 equivalent) for suburb-level heatmap labels.

Seeding the grid (one-time migration):

```python
import h3
from shapely.geometry import shape
gs_polygon = load_greater_sydney_gccsa_geom()
cells = h3.polygon_to_cells(h3.LatLngPoly([(lat, lon) for lon, lat in gs_polygon.exterior.coords]), res=8)
for h in cells:
    boundary = h3.cell_to_boundary(h)
    hex_poly = Polygon([(lon, lat) for lat, lon in boundary])
    insert H3Cell(h3_index=h, resolution=8, geom=hex_poly.wkb, ...)
```

Lookups:
- Cell containing a point: `h3.latlng_to_cell(lat, lon, 8)` (no DB hit needed).
- Cells within k rings of an anchor: `h3.grid_disk(centre, k)`.
- Parent (e.g. for SA2 aggregation): `h3.cell_to_parent(h, 6)`.

## Geometry Operations Used

| Operation | Where | How |
|---|---|---|
| Point-in-polygon (which suburb/zoning/hazard cell?) | ingestion enrichment + scoring | `ST_Within` + R-tree |
| Polygon intersect (which cells does a flood layer cover?) | scoring | `ST_Intersects` |
| Distance to nearest amenity (school, station) | scoring | project to MGA56 + `ST_Distance`; or H3 disk lookup if good enough |
| Drive-time / walk-time isochrone | M1 anchors | TfNSW trip planner API (no GIS compute in DB) |
| Area inside radius circle | M5 area query | `ST_Buffer` on point, MGA56 metres |
| Polygon area | dwelling land-size | `ST_Area` in MGA56 |
| Hexbin aggregation | scoring | H3 res 6 parent of res 8 |

## ArcGIS REST Pagination Quirks (recap from `01-data-ingestion.md`)

- Default `maxRecordCount` varies per service (200, 1000, 2000, 5000).
- `exceededTransferLimit: true` in response → keep paging by `resultOffset`.
- Some services need `where=1=1` (`OBJECTID > {last}` for stable paging).
- Polygon services return rings as `[[[lon,lat], ...]]` arrays; convert with `shape({"type":"Polygon", "coordinates": rings})`.
- "Polygon" with multiple outer rings is actually MultiPolygon; detect by orientation.

## Vector Tile Pipeline (suitability heatmap)

Goal: serve the personalised heatmap for any brief without re-rasterising on every pan/zoom.

Flow:

```
H3 cell scores (DB)
   │ (per brief revision)
   ▼
GeoJSONL of cells with score property
   │
   ▼ tippecanoe
score_{briefId}_{rev}.mbtiles  (zoom 9-14)
   │
   ▼ pmtiles convert
score_{briefId}_{rev}.pmtiles  (single-file, range-request)
   │
   ▼ served at /tiles/score/{briefId}/{rev}/{z}/{x}/{y}.pbf
```

Build command:

```bash
tippecanoe \
  -o score_42_3.mbtiles \
  -l score \
  -Z 9 -z 14 \
  --drop-densest-as-needed \
  --extend-zooms-if-still-dropping \
  --no-feature-limit --no-tile-size-limit \
  cells.geojsonl
pmtiles convert score_42_3.mbtiles score_42_3.pmtiles
```

A new brief revision triggers regeneration. Tile pyramid is small (single-city, single-property-per-cell): typically under 20MB.

Static layer tiles (zoning, hazard, transit) built once per ingestion run and shared across users:

```
/tiles/layer/{layerId}/{z}/{x}/{y}.pbf
```

Layer IDs: `zoning`, `bushfire`, `flood`, `heritage`, `school_catchments`, `transit_isochrone`, etc.

## MapLibre Integration (FE preview)

Map sources:

```ts
map.addSource("score", {
  type: "vector",
  tiles: [`/api/tiles/score/${briefId}/${rev}/{z}/{x}/{y}.pbf`],
  minzoom: 9, maxzoom: 14,
});
map.addLayer({
  id: "score-fill",
  type: "fill",
  source: "score",
  "source-layer": "score",
  paint: {
    "fill-color": ["interpolate", ["linear"], ["get", "score"],
      0, "#b91c1c", 50, "#eab308", 100, "#16a34a"],
    "fill-opacity": 0.55,
  },
});
```

Hover tooltip reads `feature.properties` directly; click → fetch `/areas/.../dossier`.

PMTiles served as static range-request file:

```ts
import { Protocol } from "pmtiles";
maplibregl.addProtocol("pmtiles", new Protocol().tile);
```

## Performance Notes

- R-tree bbox filter is the cheapest geometry op; never call `ST_Intersects` directly on a non-indexed table.
- H3 cell-of-point lookup is O(1) in-process, no DB round-trip — prefer it for anchor proximity checks.
- Cell area aggregation (H3 res 8 → res 6) is a string slice + groupby — no spatial query needed.
- Avoid SpatiaLite functions in `SELECT` lists at scale; precompute and persist (e.g. parcel area_sqm stored at ingest).

## Data Quality Guardrails

- Reject self-intersecting polygons (`is_valid` then `make_valid`).
- Reject zero-area polygons.
- Reject points outside Greater Sydney bbox (`(150.5, -34.2, 151.4, -33.5)` with slack).
- Log + skip invalid; never crash a connector run.

## Verification

```bash
# SpatiaLite loaded
sqlite3 data/landiq.sqlite "SELECT spatialite_version();"
sqlite3 data/landiq.sqlite "SELECT load_extension('mod_spatialite');"

# R-tree present
sqlite3 data/landiq.sqlite ".tables idx_*"

# H3 grid seeded
sqlite3 data/landiq.sqlite "SELECT COUNT(*) FROM h3cell WHERE resolution=8;"  # ≈ 30000

# Reprojection sanity
python -c "from app.spatial.crs import ensure_wgs84; from shapely.geometry import Point; p=ensure_wgs84(Point(331000, 6259000), 7856); print(p)"

# Tile pyramid build + serve
make tiles BRIEF=42 REV=3
curl -sI http://localhost:8000/api/tiles/score/42/3/10/943/620.pbf | head
```

## Open Items

- Tile cache eviction: keep last 3 revisions per brief; older are deleted by a cleanup job.
- Long-term: when the user base grows, swap PMTiles for `martin` dynamic server reading directly from SpatiaLite.
- Address geocoding for free-text user input: `nsw_point` API (Bucket B) primary; G-NAF (`data-sources.md`) fallback.
