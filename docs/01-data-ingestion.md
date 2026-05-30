# 01 — Data Ingestion

How every external source becomes a row in `landiq.sqlite`. Single uniform pattern.

## Goals

- One connector module per logical source group.
- Strict Pydantic validation at the wire boundary — schema drift fails loud.
- Idempotent upserts so reruns are safe.
- Retry/backoff that respects fair-use limits.
- Versioned source provenance: every row knows which `source_version` produced it.
- In-process scheduling — no Celery/Redis/RabbitMQ.

## Stack

- HTTP: **`requests` + `tenacity`** (per user spec).
- Validation: **Pydantic v2**.
- DB: **SQLModel** sessions (`02-database-schema.md`).
- Scheduling: **APScheduler** with SQLAlchemy job store.
- Spatial: **Shapely + pyproj** for CRS + geometry; SpatiaLite for storage.
- Config: `backend/app/ingestion/config/sources.yaml` is the single source registry.

## Directory Layout

```
backend/app/ingestion/
├── __init__.py
├── base.py                 # BaseConnector
├── scheduler.py            # APScheduler bootstrap
├── http.py                 # requests session + tenacity wrappers
├── arcgis.py               # ArcGIS REST pagination helper
├── sdmx.py                 # ABS Data API helper
├── gtfs.py                 # GTFS static ZIP parser
├── upsert.py               # idempotent upsert helpers
├── config/
│   ├── sources.yaml        # source registry
│   └── rates.yaml          # versioned tax/duty/grant config
└── connectors/
    ├── nsw_spatial.py      # cadastre, admin boundaries, imagery
    ├── nsw_planning.py     # zoning, heritage, DA
    ├── nsw_hazard.py       # bushfire, flood, biodiversity
    ├── nsw_vg.py           # PSI sales + land values
    ├── nsw_rental_bond.py
    ├── abs.py              # census, SEIFA, regional pop, approvals
    ├── tfnsw.py            # GTFS static + realtime + trip planner
    ├── schools.py          # NSW gov schools + catchments
    ├── childcare.py
    ├── health.py
    ├── npws.py             # parks
    ├── beachwatch.py
    ├── bocsar.py
    ├── air_quality.py
    ├── osm.py              # Overpass POIs
    ├── domain.py           # listings
    ├── rba.py              # cash rate CSV
    ├── apra.py
    ├── cdr_prd.py          # lender product reference data
    ├── revenue_nsw_scrape.py
    └── id_community_scrape.py
```

## `sources.yaml` Schema

```yaml
- id: nsw_cadastre
  bucket: A                          # auth bucket per data-sources.md
  connector: nsw_spatial.cadastre
  endpoint: https://portal.spatial.nsw.gov.au/server/rest/services/NSW_Cadastre/FeatureServer/0
  type: arcgis_featureserver
  srid_in: 7844                      # GDA2020
  srid_out: 4326
  cadence: monthly
  retry:
    max_attempts: 5
    initial_wait_s: 2
    max_wait_s: 60
  rate_limit_per_minute: 60
  bbox: greater_sydney               # filter applied at ingestion
  target_table: cadastre_parcel
  natural_key: lot_plan
  version_source: response_header.last-modified

- id: domain_residential_search
  bucket: C
  connector: domain.listings
  endpoint: https://api.domain.com.au/v1/listings/residential/_search
  auth: oauth2
  auth_config:
    token_url: https://auth.domain.com.au/v1/connect/token
    client_id_env: DOMAIN_CLIENT_ID
    client_secret_env: DOMAIN_CLIENT_SECRET
    scopes: [api_listings_read]
  cadence: hourly
  rate_limit_per_minute: 30
  pages_per_run: 50
  target_table: listing
  natural_key: listing_id
```

YAML drives both the connector registry and the scheduler. Adding a source = add a YAML row + a Python connector function.

## BaseConnector Pattern

```python
# backend/app/ingestion/base.py
from abc import ABC, abstractmethod
from datetime import datetime
from pydantic import BaseModel
from sqlmodel import Session
from app.db import engine
from app.models.ingest import IngestRun, IngestStatus

class BaseConnector(ABC):
    source_id: str
    raw_model: type[BaseModel]
    target_model: type                # SQLModel table class
    natural_key: tuple[str, ...]

    @abstractmethod
    def fetch(self) -> list[dict]: ...

    @abstractmethod
    def transform(self, raw: dict) -> dict:
        """Raw dict → kwargs for target_model."""

    def run(self) -> IngestRun:
        run = self._open_run()
        try:
            for raw in self.fetch():
                try:
                    validated = self.raw_model.model_validate(raw)
                    record = self.transform(validated.model_dump())
                    self._upsert(record)
                    run.rows_upserted += 1
                except Exception as exc:
                    run.rows_failed += 1
                    self._log_row_error(raw, exc)
            run.status = IngestStatus.succeeded
        except Exception as exc:
            run.status = IngestStatus.failed
            run.error = str(exc)
        finally:
            run.finished_at = datetime.utcnow()
            self._close_run(run)
        return run

    def _upsert(self, record: dict) -> None:
        with Session(engine) as s:
            stmt = sqlite_upsert(self.target_model, record, on_conflict=self.natural_key)
            s.execute(stmt)
            s.commit()
```

## Concrete Connector Example — Cadastre

```python
# backend/app/ingestion/connectors/nsw_spatial.py
from pydantic import BaseModel, Field
from shapely.geometry import shape
from shapely.ops import transform as shapely_transform
from pyproj import Transformer
from app.ingestion.base import BaseConnector
from app.ingestion.arcgis import paginate_arcgis
from app.models.spatial import CadastreParcel

_to_wgs84 = Transformer.from_crs(7844, 4326, always_xy=True).transform

class _Feature(BaseModel):
    attributes: dict
    geometry: dict

class CadastreConnector(BaseConnector):
    source_id = "nsw_cadastre"
    raw_model = _Feature
    target_model = CadastreParcel
    natural_key = ("lot_plan",)

    def fetch(self):
        yield from paginate_arcgis(
            url="https://portal.spatial.nsw.gov.au/server/rest/services/NSW_Cadastre/FeatureServer/0",
            bbox=GREATER_SYDNEY_BBOX_4326,
            where="1=1",
            page_size=2000,
        )

    def transform(self, raw):
        geom_gda = shape(raw["geometry"])
        geom_wgs = shapely_transform(_to_wgs84, geom_gda)
        attrs = raw["attributes"]
        return dict(
            lot_plan=f"{attrs['lotnumber']}/{attrs['planlabel']}",
            address=attrs.get("address"),
            lga_code=attrs["lga_pid"],
            suburb=attrs["suburb"],
            sa1_code=attrs.get("sa1"),
            sa2_code=attrs.get("sa2"),
            geom=geom_wgs.wkb,
            area_sqm=geom_gda.area,   # area in projected CRS (metres)
            source_id=self.source_id,
            source_version=self._source_version(),
            ingested_at=utcnow(),
        )
```

## HTTP Wrapper

```python
# backend/app/ingestion/http.py
import requests
from tenacity import retry, stop_after_attempt, wait_exponential, retry_if_exception_type

class TransientError(Exception): ...

def session_for(source_id: str) -> requests.Session:
    s = requests.Session()
    s.headers["User-Agent"] = f"LandIQ/{VERSION} (+https://landiq.app; source={source_id})"
    return s

@retry(
    stop=stop_after_attempt(5),
    wait=wait_exponential(min=2, max=60),
    retry=retry_if_exception_type(TransientError),
    reraise=True,
)
def get_json(session, url, **kwargs):
    r = session.get(url, timeout=30, **kwargs)
    if r.status_code in (429, 502, 503, 504):
        raise TransientError(f"{r.status_code} from {url}")
    r.raise_for_status()
    return r.json()
```

Rate limits enforced via a shared in-process semaphore keyed by `source_id`.

## ArcGIS REST Pagination

ArcGIS FeatureServer returns at most `maxRecordCount` per call (typically 2000). Pagination uses `resultOffset` + `resultRecordCount`. Some services return 200 + `exceededTransferLimit: true` instead of an error.

```python
# backend/app/ingestion/arcgis.py
def paginate_arcgis(url, where, page_size, bbox=None):
    offset = 0
    while True:
        params = {
            "f": "geojson",
            "where": where,
            "outFields": "*",
            "resultOffset": offset,
            "resultRecordCount": page_size,
            "returnGeometry": "true",
            "outSR": 4326,
        }
        if bbox:
            params["geometry"] = f"{bbox[0]},{bbox[1]},{bbox[2]},{bbox[3]}"
            params["geometryType"] = "esriGeometryEnvelope"
            params["spatialRel"] = "esriSpatialRelIntersects"
            params["inSR"] = 4326
        data = get_json(session, url + "/query", params=params)
        features = data.get("features", [])
        if not features:
            return
        yield from features
        if not data.get("properties", {}).get("exceededTransferLimit") \
           and len(features) < page_size:
            return
        offset += page_size
```

CRS quirk: even with `outSR=4326`, some NSW services return GDA2020 silently. Validate by inspecting the first feature's coords; reproject if needed.

## ABS SDMX Helper

```python
# backend/app/ingestion/sdmx.py
def fetch_sdmx(dataflow: str, key: str = "all", params: dict | None = None) -> dict:
    url = f"https://data.api.abs.gov.au/rest/data/{dataflow}/{key}"
    headers = {"Accept": "application/vnd.sdmx.data+json;version=1.0.0"}
    return get_json(session, url, headers=headers, params=params)
```

SDMX-JSON is dense; transform layer flattens the observation cube into long-form rows per (dimension tuple, period, value).

## GTFS Static Loader

```python
# backend/app/ingestion/gtfs.py
def load_gtfs_zip(url: str) -> dict[str, list[dict]]:
    zip_bytes = requests_session.get(url, stream=True).content
    z = zipfile.ZipFile(io.BytesIO(zip_bytes))
    return {name.replace(".txt", ""): list(csv.DictReader(io.TextIOWrapper(z.open(name))))
            for name in ("stops.txt", "routes.txt", "trips.txt", "stop_times.txt", "calendar.txt")}
```

Derived `stop_service_summary` (peak/off-peak headway per stop) computed at end of run.

## Idempotent Upsert

```python
# backend/app/ingestion/upsert.py
from sqlalchemy.dialects.sqlite import insert

def sqlite_upsert(model, record, on_conflict):
    stmt = insert(model).values(**record)
    update_cols = {c.name: stmt.excluded[c.name]
                   for c in model.__table__.columns
                   if c.name not in on_conflict and c.name != "id"}
    return stmt.on_conflict_do_update(index_elements=on_conflict, set_=update_cols)
```

## Scheduling

```python
# backend/app/ingestion/scheduler.py
from apscheduler.schedulers.background import BackgroundScheduler
from apscheduler.jobstores.sqlalchemy import SQLAlchemyJobStore

scheduler = BackgroundScheduler(
    jobstores={"default": SQLAlchemyJobStore(url="sqlite:///./data/scheduler.sqlite")},
)

CADENCE = {
    "hourly":  {"trigger": "interval", "hours": 1},
    "daily":   {"trigger": "cron", "hour": 3, "minute": 17},   # off-peak
    "weekly":  {"trigger": "cron", "day_of_week": "mon", "hour": 4},
    "monthly": {"trigger": "cron", "day": 2, "hour": 4},
    "annual":  {"trigger": "cron", "month": 7, "day": 15, "hour": 4},
}

def register_all(sources: list[SourceSpec]):
    for s in sources:
        scheduler.add_job(
            func=load_connector(s.connector).run,
            id=s.id,
            replace_existing=True,
            **CADENCE[s.cadence],
        )
```

Cadence per source matches data reality (e.g. `nsw_rfs_bfpl` weekly, `nsw_vg_psi` weekly, `domain_residential_search` hourly, `abs_data_api` quarterly).

## Pydantic Models — Raw Wire Schemas

One raw model per source response shape, separate from SQLModel table. Keeps the wire boundary explicit.

Example for Domain listings:

```python
# backend/app/ingestion/connectors/domain.py
class DomainListing(BaseModel):
    listing: DomainListingPayload

class DomainListingPayload(BaseModel):
    id: int
    listingType: Literal["Sale", "Rent"]
    propertyDetails: DomainPropertyDetails
    priceDetails: DomainPriceDetails | None
    dateListed: datetime
    headline: str
    summaryDescription: str
    geoLocation: DomainGeoLocation

class DomainPriceDetails(BaseModel):
    displayPrice: str
    priceFrom: float | None
    priceTo: float | None
```

Wire model is used **only** to validate the response and convert to the SQLModel target. Schema drift surfaces as a Pydantic `ValidationError` rather than silent garbage in the DB.

## Source-Version Strategy

| Source type | How `source_version` is set |
|---|---|
| ArcGIS REST | Layer service metadata `editingInfo.lastEditDate` (millis epoch) |
| ABS SDMX | `Last-Modified` response header |
| GTFS static | Feed version field in `feed_info.txt`, fallback to ZIP modified date |
| Domain | `dateListed` + ingest timestamp |
| VG PSI | Weekly file date (in URL) |
| Rental Bond | Quarter/month label in CSV |
| RBA / APRA | ETag header |
| Scraped (Revenue NSW) | SHA256 of normalised parsed payload |
| CDR PRD | `meta.totalRecords` + ETag |

Stored on every row so a UI can answer "data last refreshed X ago".

## Error Handling

- **Transient (5xx, 429)** → tenacity retries with exponential backoff up to 5 attempts.
- **Schema drift (Pydantic ValidationError)** → row skipped, logged with `rows_failed++`, alert if >5% of run.
- **Spatial drift (geometry invalid)** → row skipped, logged.
- **Source outage** → run marked failed; next scheduled tick retries.
- **Partial run** → status `partial` if `rows_failed > 0 and rows_upserted > 0`.

PRD NFR-06 (graceful degradation): downstream scoring tolerates missing component layers. A layer with no recent successful run is excluded from the weighted sum and the contribution disclosed in "show the working" as "data unavailable".

## Bbox / Geographic Filter

All connectors apply `GREATER_SYDNEY_BBOX_4326 = (150.5202, -34.1184, 151.3430, -33.5781)` at fetch time. Server-side filter wherever supported (ArcGIS `geometry` param, Domain `state=NSW&suburb=…`). Fallback to client-side rejection for sources without server filter.

## Connector → Source Matrix

| Connector module | Sources from `data-sources.md` |
|---|---|
| `nsw_spatial.py` | `nsw_cadastre`, `nsw_admin_boundaries`, `nsw_elevation`, `nsw_imagery` |
| `nsw_planning.py` | `nsw_lep_principal`, `nsw_sepp_precincts_regional_2021`, `nsw_state_heritage`, `nsw_landuse_2017`, `nsw_online_da` |
| `nsw_hazard.py` | `nsw_rfs_bfpl`, `nsw_biodiversity_values`, `nsw_planning_hazard` |
| `nsw_vg.py` | `nsw_vg_psi`, `nsw_vg_land_values` |
| `nsw_rental_bond.py` | `nsw_rental_bond` |
| `abs.py` | `abs_data_api`, `abs_datapacks`, `abs_seifa_sa2`, `abs_building_approvals`, `abs_regional_population`, `abs_labour_force` |
| `tfnsw.py` | `tfnsw_gtfs_static`, `tfnsw_trip_planner`, `tfnsw_stop_finder`, `tfnsw_opal_patronage`, `tfnsw_tzp24` |
| `schools.py` | `nsw_school_catchments`, `nsw_school_master`, `csnsw_directory` (scrape), `ais_nsw_directory` (scrape) |
| `childcare.py` | `acecqa_childcare` |
| `health.py` | `nsw_hospitals_api`, `nsw_health_facilities`, `aihw_myhospitals` |
| `npws.py` | `nsw_npws_estate`, `nsw_npws_managed_land` |
| `beachwatch.py` | `beachwatch_nsw` |
| `bocsar.py` | `bocsar_lga`, `bocsar_suburb` |
| `air_quality.py` | `nsw_air_quality` |
| `osm.py` | `osm_overpass` |
| `domain.py` | `domain_residential_search`, `domain_sales_results`, `domain_locations` |
| `rba.py` | `rba_cash_rate` |
| `apra.py` | `apra_madis`, `apra_qadis` |
| `cdr_prd.py` | `cdr_prd_cba`, `cdr_prd_westpac`, `cdr_prd_nab`, `cdr_prd_anz`, `cdr_prd_macquarie`, discovered via `cdr_provider_register` |
| `revenue_nsw_scrape.py` | `revenue_nsw_transfer_duty`, `revenue_nsw_land_tax`, `revenue_nsw_fhbas`, `revenue_nsw_fhog`, `housing_australia_hgs`, `help_to_buy_caps` |
| `id_community_scrape.py` | `id_community_profiles` |

## Verification

```bash
# Lint sources.yaml against connector registry
python -m app.ingestion.validate_yaml

# Dry-run a single connector
python -m app.ingestion.run --source nsw_cadastre --dry-run --limit 10

# End-to-end one source
python -m app.ingestion.run --source rba_cash_rate
sqlite3 data/landiq.sqlite "SELECT rate_pct, effective_from FROM rbarate ORDER BY effective_from DESC LIMIT 5;"

# All sources status
curl http://localhost:8000/admin/ingest/runs?source=domain_residential_search | jq .
```

## Open Items

- Domain OAuth token caching: cache token in memory + persist refresh token to `RatesConfig` (treat as secret config). Use `tenacity` to refresh on 401.
- Scrape connectors fragile by definition — add lightweight HTML structure assertions and alert on first failure.
- Backpressure: if ingestion overwhelms scoring recompute, queue dirty cells in a `score_dirty` table and recompute in batches.
- CDR PRD: every ADI is its own URL; auto-discovery from `cdr_provider_register` keeps the lender list current.
