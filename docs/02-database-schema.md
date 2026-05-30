# 02 — Database Schema

Canonical place for every table. Feature docs reference table names only.

## Engine

- **SQLite** with **SpatiaLite** extension loaded at connection time.
- Single file: `backend/data/landiq.sqlite` (gitignored).
- Migrations: **Alembic**.
- ORM: **SQLModel** (Pydantic-native; class is both API schema + table).

### Connection setup

```python
# backend/app/db.py
from sqlmodel import create_engine, Session
from sqlalchemy import event

DATABASE_URL = "sqlite:///./data/landiq.sqlite"

engine = create_engine(
    DATABASE_URL,
    connect_args={"check_same_thread": False},
)

@event.listens_for(engine, "connect")
def _load_spatialite(dbapi_connection, _):
    dbapi_connection.enable_load_extension(True)
    dbapi_connection.load_extension("mod_spatialite")
    dbapi_connection.execute("SELECT InitSpatialMetaData(1);")
```

## Conventions

- All primary keys: `id: int | None = Field(default=None, primary_key=True)` unless natural key dominates.
- Timestamps: `created_at`, `updated_at` (`datetime`, default `utcnow`).
- Source-derived tables carry `source_id: str` (matches `name` in `docs/data-sources.md`) and `source_version: str` (ETag, file date, or hash) for traceability.
- Geometry columns: SpatiaLite `GEOMETRY` with explicit SRID. Stored as WGS84 (EPSG:4326) after reprojection in ingestion. See `06-spatial-strategy.md`.
- Every geometry column gets an R-tree spatial index.
- Idempotent upserts use SQLite's `INSERT … ON CONFLICT(natural_key) DO UPDATE`.

## Table Groups

| Group | Tables |
|---|---|
| User + brief | `user`, `brief`, `financial_profile` |
| Spatial backbone | `cadastre_parcel`, `admin_boundary`, `h3_cell` |
| Planning / zoning | `zoning_polygon`, `heritage_item`, `da_application` |
| Hazards | `hazard_polygon` (multi-type: bushfire, flood, biodiversity) |
| Sales / rents | `vg_sale`, `vg_land_value`, `rental_bond` |
| Demographics | `abs_census_sa2`, `abs_seifa`, `abs_population_proj` |
| Transit / commute | `gtfs_stop`, `gtfs_route` |
| Amenities | `school`, `school_catchment`, `childcare`, `health_facility`, `park`, `poi` |
| Listings | `listing`, `listing_history` |
| Finance | `lender_product`, `rba_rate`, `rates_config` |
| Scoring | `score_component`, `suitability_score` |
| Workflow | `shortlist_item`, `comparison_set`, `alert_subscription`, `copilot_message` |
| Ingestion meta | `ingest_run` |

---

## User + Brief

```python
class User(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    email: str = Field(unique=True, index=True)
    created_at: datetime = Field(default_factory=utcnow)

class Brief(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    user_id: int = Field(foreign_key="user.id", index=True)
    revision: int = Field(default=1)  # bumps on every mutation
    transaction: TransactionType  # rent | buy
    purpose: Purpose | None       # occupy | invest | develop
    dwelling: dict = Field(sa_column=Column(JSON))    # types, beds, baths, etc.
    features: dict = Field(sa_column=Column(JSON))    # must_have, nice_to_have
    anchors: list = Field(sa_column=Column(JSON))     # [{label, lat, lon, mode, max_minutes}]
    lifestyle_weights: dict = Field(sa_column=Column(JSON))
    risk_tolerance: dict = Field(sa_column=Column(JSON))
    scoring_weights: dict = Field(sa_column=Column(JSON))  # {wA, wP, wL, wR, wV}
    created_at: datetime = Field(default_factory=utcnow)
    updated_at: datetime = Field(default_factory=utcnow)

class FinancialProfile(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    brief_id: int = Field(foreign_key="brief.id", index=True)
    source: FinancialSource  # manual | cdr
    gross_income_annual: float
    employment_type: str
    existing_debts: float
    dependants: int
    monthly_expenses: float
    deposit: float
    equity: float | None
    rate_scenario_pct: float       # interest rate to use
    loan_term_years: int
    derived_borrowing_capacity: float | None
    derived_max_purchase: float | None
    derived_rent_band_low: float | None
    derived_rent_band_high: float | None
    overrides: dict = Field(sa_column=Column(JSON), default={})
    created_at: datetime = Field(default_factory=utcnow)
```

JSON columns for nested shapes keep the SQLite schema flat; brief is small enough that we never need to query into the JSON. Validation done at the Pydantic layer in routers (see `03-backend-api.md`).

---

## Spatial Backbone

```python
class CadastreParcel(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    lot_plan: str = Field(unique=True, index=True)   # e.g. "1/DP123456"
    address: str | None = Field(index=True)
    lga_code: str = Field(index=True)
    suburb: str = Field(index=True)
    sa1_code: str = Field(index=True)
    sa2_code: str = Field(index=True)
    geom: bytes  # SpatiaLite GEOMETRY, MULTIPOLYGON, SRID 4326
    area_sqm: float
    source_id: str = "nsw_cadastre"
    source_version: str
    ingested_at: datetime

class AdminBoundary(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    boundary_type: BoundaryType  # suburb | sa1 | sa2 | sa3 | sa4 | lga | sed | federal | postcode
    code: str = Field(index=True)
    name: str = Field(index=True)
    geom: bytes  # MULTIPOLYGON, SRID 4326
    centroid_lat: float
    centroid_lon: float
    source_id: str
    source_version: str
    __table_args__ = (UniqueConstraint("boundary_type", "code"),)

class H3Cell(SQLModel, table=True):
    """Compute grid. Resolution 8 ≈ 0.74 km² hexagons. ~30k cells over Greater Sydney."""
    h3_index: str = Field(primary_key=True)  # 15-char hex string
    resolution: int = 8
    suburb_code: str | None = Field(index=True)
    sa2_code: str | None = Field(index=True)
    lga_code: str | None = Field(index=True)
    centroid_lat: float
    centroid_lon: float
    geom: bytes  # POLYGON of the hex, SRID 4326
```

R-tree indexes:

```sql
SELECT CreateSpatialIndex('cadastre_parcel', 'geom');
SELECT CreateSpatialIndex('admin_boundary', 'geom');
SELECT CreateSpatialIndex('h3_cell', 'geom');
```

---

## Planning / Zoning

```python
class ZoningPolygon(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    zone_code: str = Field(index=True)   # e.g. R2, R3, B4
    zone_name: str
    lga_code: str = Field(index=True)
    fsr: float | None        # Floor Space Ratio
    height_limit_m: float | None
    min_lot_size_sqm: float | None
    geom: bytes
    source_id: str = "nsw_lep_principal"
    source_version: str
    ingested_at: datetime

class HeritageItem(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    item_id: str = Field(unique=True, index=True)
    name: str
    listing_type: str   # state, local
    geom: bytes
    source_id: str
    source_version: str

class DAApplication(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    da_number: str = Field(unique=True, index=True)
    lga_code: str = Field(index=True)
    address: str
    description: str
    status: str = Field(index=True)
    cost_of_works: float | None
    dwelling_count: int | None
    lodged_at: datetime = Field(index=True)
    determined_at: datetime | None
    geom: bytes | None  # POINT
    source_id: str = "nsw_online_da"
    source_version: str
    ingested_at: datetime
```

---

## Hazards (unified table)

```python
class HazardPolygon(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    hazard_type: HazardType  # bushfire | flood | coastal | biodiversity | contamination
    severity: str             # source-specific: "Vegetation Cat 1", "PMF", "BAL-40"
    geom: bytes
    source_id: str
    source_version: str
    ingested_at: datetime
```

Single table keeps the spatial index efficient; hazard intersection at scoring time is one query.

---

## Sales / Rents

```python
class VGSale(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    property_id: str = Field(index=True)
    address: str
    suburb: str = Field(index=True)
    postcode: str = Field(index=True)
    sale_price: float
    sale_date: date = Field(index=True)
    property_type: str         # house, unit, vacant land
    area_sqm: float | None
    geom: bytes | None  # POINT, SRID 4326
    source_id: str = "nsw_vg_psi"
    source_version: str        # weekly file date
    ingested_at: datetime
    __table_args__ = (UniqueConstraint("property_id", "sale_date", "sale_price"),)

class VGLandValue(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    property_id: str = Field(index=True)
    valuation_year: int = Field(index=True)
    land_value: float
    zone_code: str | None
    source_id: str = "nsw_vg_land_values"
    source_version: str
    __table_args__ = (UniqueConstraint("property_id", "valuation_year"),)

class RentalBond(SQLModel, table=True):
    """NSW Fair Trading — aggregated bond lodgements (real rent paid)."""
    id: int | None = Field(default=None, primary_key=True)
    postcode: str = Field(index=True)
    dwelling_type: str = Field(index=True)
    bedrooms: int
    period_month: date = Field(index=True)   # first of month
    bond_count: int
    median_weekly_rent: float
    source_id: str = "nsw_rental_bond"
    source_version: str
    __table_args__ = (UniqueConstraint("postcode", "dwelling_type", "bedrooms", "period_month"),)
```

---

## Demographics

```python
class ABSCensusSA2(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    sa2_code: str = Field(index=True)
    census_year: int = Field(index=True)
    total_population: int
    median_age: float
    households_total: int
    median_household_income_weekly: float
    owner_occupied_pct: float
    renter_pct: float
    metrics: dict = Field(sa_column=Column(JSON))  # full G01–G62 long tail
    source_id: str = "abs_data_api"
    source_version: str
    __table_args__ = (UniqueConstraint("sa2_code", "census_year"),)

class ABSSeifa(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    sa2_code: str = Field(index=True)
    year: int = Field(index=True)
    irsad_score: float
    irsad_decile: int
    irsd_score: float
    irsd_decile: int
    ier_score: float
    ieo_score: float
    source_id: str = "abs_seifa_sa2"
    source_version: str
    __table_args__ = (UniqueConstraint("sa2_code", "year"),)

class ABSPopulationProj(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    lga_code: str = Field(index=True)
    projection_year: int = Field(index=True)
    population: int
    source_id: str = "tfnsw_tzp24"
    source_version: str
    __table_args__ = (UniqueConstraint("lga_code", "projection_year"),)
```

---

## Transit

```python
class GtfsStop(SQLModel, table=True):
    stop_id: str = Field(primary_key=True)
    name: str
    geom: bytes  # POINT, SRID 4326
    parent_station: str | None
    location_type: int
    source_id: str = "tfnsw_gtfs_static"
    source_version: str  # GTFS feed date

class GtfsRoute(SQLModel, table=True):
    route_id: str = Field(primary_key=True)
    short_name: str
    long_name: str
    type: int             # 0 tram, 1 metro, 2 rail, 3 bus, 4 ferry
    source_id: str = "tfnsw_gtfs_static"
    source_version: str
```

Headway / service frequency derived at ingestion into a denormalised `stop_service_summary` (peak headway, all-day headway) for fast amenity scoring.

---

## Schools / Childcare / Health / POI

```python
class School(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    school_id: str = Field(unique=True, index=True)
    name: str
    sector: str        # government, catholic, independent
    level: str         # primary, secondary, combined
    geom: bytes        # POINT
    source_id: str
    source_version: str

class SchoolCatchment(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    school_id: str = Field(index=True)
    level: str         # primary, secondary
    geom: bytes        # POLYGON
    source_id: str = "nsw_school_catchments"
    source_version: str

class Childcare(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    service_id: str = Field(unique=True)
    name: str
    service_type: str
    rating: str | None
    geom: bytes
    source_id: str = "acecqa_childcare"
    source_version: str

class HealthFacility(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    facility_id: str = Field(unique=True)
    name: str
    facility_type: str  # public hospital, private hospital, GP, etc.
    geom: bytes
    source_id: str
    source_version: str

class Park(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    park_id: str = Field(unique=True)
    name: str
    park_type: str
    area_sqm: float
    geom: bytes  # POLYGON
    source_id: str
    source_version: str

class Poi(SQLModel, table=True):
    """OSM-derived amenity points: cafes, restaurants, gyms, supermarkets, etc."""
    id: int | None = Field(default=None, primary_key=True)
    osm_id: str = Field(unique=True, index=True)
    amenity: str = Field(index=True)
    name: str | None
    geom: bytes
    tags: dict = Field(sa_column=Column(JSON))
    source_id: str = "osm_overpass"
    source_version: str
```

---

## Listings

```python
class Listing(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    listing_id: str = Field(unique=True, index=True)   # Domain ID
    transaction: TransactionType  # rent | buy
    address: str
    suburb: str = Field(index=True)
    postcode: str
    price_display: str    # raw "Contact agent" / "$1.2m – $1.4m"
    price_low: float | None    # parsed range low
    price_high: float | None
    bedrooms: int | None
    bathrooms: int | None
    car_spaces: int | None
    dwelling_type: str | None
    land_size_sqm: float | None
    internal_area_sqm: float | None
    features: dict = Field(sa_column=Column(JSON))  # parsed: yard, pool, A/C, study, etc.
    description: str
    geom: bytes  # POINT
    listed_at: datetime
    last_seen_at: datetime = Field(index=True)
    status: ListingStatus  # active | under_offer | sold | withdrawn
    source_id: str = "domain_residential_search"
    source_version: str

class ListingHistory(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    listing_id: str = Field(index=True)
    observed_at: datetime
    price_display: str
    price_low: float | None
    price_high: float | None
    status: ListingStatus
```

---

## Finance / Rates Config

```python
class LenderProduct(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    lender_id: str = Field(index=True)         # cba | wbc | nab | anz | mqg | ing | ...
    product_id: str = Field(index=True)
    name: str
    product_type: str         # variable | fixed-1y | fixed-2y | ...
    repayment_type: str       # P&I | IO
    occupancy: str            # owner-occupier | investor
    advertised_rate_pct: float
    comparison_rate_pct: float | None
    features: dict = Field(sa_column=Column(JSON))
    effective_from: datetime
    source_id: str            # e.g. cdr_prd_cba
    source_version: str       # CDR feed version
    __table_args__ = (UniqueConstraint("lender_id", "product_id", "effective_from"),)

class RbaRate(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    rate_type: str = "cash_rate_target"
    rate_pct: float
    effective_from: date = Field(index=True)
    source_id: str = "rba_cash_rate"
    source_version: str

class RatesConfig(SQLModel, table=True):
    """Versioned scraped rules: stamp duty schedules, FHBAS thresholds, FHOG amounts, HEM benchmarks."""
    id: int | None = Field(default=None, primary_key=True)
    rule_set: str = Field(index=True)   # transfer_duty_nsw | fhbas | fhog | hem | apra_buffer
    version: str
    effective_from: date
    payload: dict = Field(sa_column=Column(JSON))   # full parsed rule
    source_id: str
    captured_at: datetime
```

`rates.yaml` in the repo is the source of truth at build time; `RatesConfig` is the runtime store updated by the scrape connectors.

---

## Scoring

```python
class ScoreComponent(SQLModel, table=True):
    """Precomputed per-cell component values. Recomputed when underlying data changes,
    not on every brief change."""
    h3_index: str = Field(foreign_key="h3cell.h3_index", primary_key=True)
    component: ScoreComponentType = Field(primary_key=True)  # A | P | L | R | V
    persona: Persona = Field(primary_key=True)   # default | first_home | upgrader | renter | investor | developer
    value: float          # 0-100 normalised
    contributors: dict = Field(sa_column=Column(JSON))  # top drivers for "show the working"
    computed_at: datetime

class SuitabilityScore(SQLModel, table=True):
    """Final personalised score per cell per brief revision. Cached for the lifetime of the
    brief revision so a re-open is instant."""
    brief_id: int = Field(foreign_key="brief.id", primary_key=True)
    brief_revision: int = Field(primary_key=True)
    h3_index: str = Field(primary_key=True)
    score: float          # 0-100
    gated: bool           # true if affordability/risk hard-gated it red
    decomposition: dict = Field(sa_column=Column(JSON))  # {A: 0.34*78, P: 0.20*65, ...}
    computed_at: datetime
```

---

## Workflow

```python
class ShortlistItem(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    user_id: int = Field(foreign_key="user.id", index=True)
    item_type: ShortlistType  # area | listing
    ref_id: str               # listing.listing_id or admin_boundary.code
    note: str | None
    saved_at: datetime

class ComparisonSet(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    user_id: int = Field(foreign_key="user.id")
    name: str
    items: list = Field(sa_column=Column(JSON))   # ordered list of shortlist_item ids
    created_at: datetime

class AlertSubscription(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    user_id: int = Field(foreign_key="user.id", index=True)
    brief_id: int = Field(foreign_key="brief.id")
    boundary_code: str        # e.g. suburb code
    last_checked_at: datetime
    last_matched_listing_ids: list = Field(sa_column=Column(JSON))

class CopilotMessage(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    brief_id: int = Field(foreign_key="brief.id", index=True)
    role: MessageRole   # user | assistant | tool
    content: str
    tool_calls: dict | None = Field(sa_column=Column(JSON))
    created_at: datetime = Field(index=True)
```

---

## Ingestion Meta

```python
class IngestRun(SQLModel, table=True):
    id: int | None = Field(default=None, primary_key=True)
    source_id: str = Field(index=True)
    started_at: datetime
    finished_at: datetime | None
    status: IngestStatus  # running | succeeded | failed | partial
    rows_in: int = 0
    rows_upserted: int = 0
    rows_failed: int = 0
    source_version: str | None
    error: str | None
```

Drives the `/admin/ingest` status panel and downstream "data last updated X ago" attribution in the UI.

---

## Migration Strategy

- Initial migration creates all tables + spatial metadata.
- Each new source = new migration adding its table + spatial index.
- Component / score tables are created at migration but populated by background jobs.
- Seed migration loads `admin_boundary` for Greater Sydney + the H3 res-8 grid (one-time compute).

## Verification

```bash
# Schema applies cleanly
cd backend && alembic upgrade head

# Spatial extension loaded
sqlite3 data/landiq.sqlite "SELECT spatialite_version();"

# All R-tree indexes present
sqlite3 data/landiq.sqlite "SELECT name FROM sqlite_master WHERE type='table' AND name LIKE 'idx_%_geom_node';"

# Brief round-trip
pytest backend/tests/test_brief_crud.py -v

# Geometry round-trip
pytest backend/tests/test_geom_roundtrip.py -v
```

## Open Items

- SQLite write contention: scoring writes + ingestion writes can collide. Mitigation: WAL mode + separate write queues per group.
- Vacuum cadence: weekly `VACUUM` to reclaim space after high-churn listing ingestion.
- H3 cell seed: cells outside Greater Sydney GCCSA bbox are pre-filtered to keep the grid at ~30k.
