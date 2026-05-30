# Data Sources — Bucketed by Auth Type

Canonical catalogue of every free data source for LandIQ ingestible via Python `requests`. Every other doc references sources by **name** from this file; never duplicate endpoints elsewhere.

**Buckets:**
- **A** — No auth (public GET, no key, no signup)
- **B** — Free API key (free registration, rate-limited)
- **C** — Free OAuth2 / Bearer token (free dev tier)
- **D** — Free but formal application required
- **E** — Scrape (no API; legally OK because gov CC-BY)

Paid sources excluded. Listed at bottom for awareness only.

---

## Bucket A — No Auth

Hit directly. Most are ArcGIS REST FeatureServer/MapServer — append `?f=geojson` or `?f=json`.

### Spatial / Cadastre / Boundaries

| Name | Endpoint | Format |
|---|---|---|
| `nsw_cadastre` | `https://portal.spatial.nsw.gov.au/server/rest/services/NSW_Cadastre/FeatureServer` | ArcGIS REST |
| `nsw_cadastre_six` | `https://maps.six.nsw.gov.au/arcgis/rest/services/public/NSW_Cadastre/MapServer` | ArcGIS REST (mirror) |
| `nsw_property_parcel` | `https://maps.six.nsw.gov.au/arcgis/rest/services/public/NSW_Property/MapServer` | ArcGIS REST |
| `nsw_admin_boundaries` | `https://portal.spatial.nsw.gov.au/server/rest/services/NSW_Administrative_Boundaries_Theme/FeatureServer` | ArcGIS REST (Suburb=2, SED=4, LGA=8, Federal=9, SA1–SA4 nested 12–17) |
| `abs_asgs_sa2` | `https://geo.abs.gov.au/arcgis/rest/services/ASGS2021/SA2/FeatureServer` | ArcGIS REST |
| `nsw_elevation` | `https://portal.spatial.nsw.gov.au/server/rest/services/NSW_Elevation_and_Depth_Theme/FeatureServer` | ArcGIS REST (contours = layer 2) |
| `nsw_imagery` | `https://maps.six.nsw.gov.au/arcgis/rest/services/public/NSW_Imagery/MapServer` | WMTS / WMS |

### Planning / Zoning / Heritage

| Name | Endpoint | Format |
|---|---|---|
| `nsw_lep_principal` | `https://mapprod3.environment.nsw.gov.au/arcgis/rest/services/ePlanning/Planning_Portal_Principal_Planning/MapServer` | ArcGIS REST (zoning=2, FSR=11, height=14, lot size=8, heritage=15, foreshore, density — layer IDs 8/9/11/12/14/15/17/20/23/24/25/26) |
| `nsw_sepp_precincts_regional_2021` | `https://mapprod3.environment.nsw.gov.au/arcgis/rest/services/Planning/SEPP_Precincts_Regional_2021/MapServer` | ArcGIS REST |
| `nsw_planning_hazard` | `https://mapprod3.environment.nsw.gov.au/arcgis/rest/services/Planning/Hazard/MapServer` | ArcGIS REST |
| `nsw_state_heritage` | `https://mapprod3.environment.nsw.gov.au/arcgis/rest/services/HMS/Heritage/MapServer` | ArcGIS REST |
| `nsw_landuse_2017` | `https://mapprod1.environment.nsw.gov.au/arcgis/rest/services/Landuse/LandUse2017/MapServer` | ArcGIS REST |
| `nsw_online_da` | `https://api.apps1.nsw.gov.au/eplanning/data/v0/OnlineDA` | JSON (all NSW council DAs since 2021-07-01) |

### Hazards

| Name | Endpoint |
|---|---|
| `nsw_rfs_bfpl` | `https://mapprod3.environment.nsw.gov.au/arcgis/rest/services/ePlanning/Planning_Portal_Hazard/MapServer/229` |
| `nsw_biodiversity_values` | `https://www.lmbc.nsw.gov.au/arcgis/rest/services/BV/BiodiversityValues/MapServer` |
| `nsw_bionet_sightings` | `https://mapprod.environment.nsw.gov.au/arcgis/rest/services/EDP/BionetSpeciesSightings/MapServer` |

### Sales / Land Values / Rents

| Name | Endpoint |
|---|---|
| `nsw_vg_psi` | `https://valuation.property.nsw.gov.au/embed/propertySalesInformation` (weekly ZIPs, 1990→) |
| `nsw_vg_land_values` | `https://data.nsw.gov.au/data/dataset/http-www-valuergeneral-nsw-gov-au-land-value-summaries-lv-php` |
| `nsw_rental_bond` | `https://data.nsw.gov.au/data/dataset/rental-bond-lodgement` (monthly lodge, quarterly refund) |

### Demographics / Census

| Name | Endpoint |
|---|---|
| `abs_data_api` | `https://data.api.abs.gov.au/rest/data/{dataflow}/{key}` (SDMX-JSON) |
| `abs_datapacks` | `https://www.abs.gov.au/census/find-census-data/datapacks` (CSV ZIPs) |
| `abs_seifa_sa2` | `https://services-ap1.arcgis.com/ypkPEy1AmwPKGNNv/ArcGIS/rest/services/ABS_Socio_Economic_Indexes_for_Areas_SEIFA_by_2021_SA2/FeatureServer` |
| `abs_building_approvals` | Dataflow `ABS,BA_M` via `abs_data_api` |
| `abs_regional_population` | Dataflow `ERP_LGA2023` via `abs_data_api` |
| `abs_labour_force` | Dataflows `LF`, `LM` via `abs_data_api` |

### Schools / Childcare

| Name | Endpoint |
|---|---|
| `nsw_school_catchments` | `https://data.nsw.gov.au/data/dataset/nsw-education-school-intake-zones-catchment-areas-for-nsw-government-schools` |
| `nsw_school_master` | `https://data.cese.nsw.gov.au/` |
| `acecqa_childcare` | `https://catalogue.data.infrastructure.gov.au/dataset/rdh-nationalregistersofapprovededucationandcareservices` |

### Health / Parks / Beaches

| Name | Endpoint |
|---|---|
| `nsw_hospitals_api` | `https://rted-web-external.citc.health.nsw.gov.au/api/GetHospitalsReport` |
| `nsw_hospitals_dataset` | `https://data.nsw.gov.au/data/dataset/nsw-hospitals` |
| `nsw_health_facilities` | `https://data.gov.au/data/dataset/nsw-1-6ce011fc15bc4b36a2ae7dc16849db901` |
| `aihw_myhospitals` | `https://www.myhospitals.gov.au/about-the-data/download-data` |
| `nsw_npws_estate` | `https://datasets.seed.nsw.gov.au/dataset/nsw-national-parks-and-wildlife-service-npws-estate3f9e7` |
| `nsw_npws_managed_land` | `https://datasets.seed.nsw.gov.au/dataset/npws-all-managed-land` |
| `beachwatch_nsw` | `https://www.beachwatch.nsw.gov.au/waterMonitoring/beachwatchDataFeeds` |

### Crime / Air / Noise / Comms

| Name | Endpoint |
|---|---|
| `bocsar_lga` | `https://bocsar.nsw.gov.au/statistics-dashboards/crime-and-policing/lga-excel-crime-tables.html` |
| `bocsar_suburb` | `https://bocsar.nsw.gov.au/statistics-dashboards/open-datasets/criminal-offences-data.html` |
| `nsw_air_quality` | `https://data.airquality.nsw.gov.au/` (Swagger documented, no key) |
| `nsw_road_noise` | SEED dataset `road-traffic-noise` |
| `acma_mobile_blackspots` | `https://data.gov.au/data/dataset/mobile-black-spot-database` |
| `nbn_service_check_unofficial` | `https://github.com/LukePrior/nbn-service-check` |

### Energy / Weather

| Name | Endpoint |
|---|---|
| `aemo_nem_dashboard` | `https://www.aemo.com.au/aemo/apps/api/report/ELEC_NEM_SUMMARY` |
| `aemo_nemweb` | `https://nemweb.com.au/Reports/Current/` |
| `bom_weather` | `https://api.weather.bom.gov.au/v1/locations/{geohash}/forecasts/daily` (unofficial JSON) |
| `bom_observations` | `http://www.bom.gov.au/fwo/IDN60901/IDN60901.{station}.json` |
| `bom_solar` | `http://www.bom.gov.au/jsp/awap/solar/index.jsp` |

### Financial — Rates, Tax, Income

| Name | Endpoint |
|---|---|
| `rba_cash_rate` | `https://www.rba.gov.au/statistics/tables/csv/f1.1-data.csv` |
| `apra_madis` | `https://www.apra.gov.au/monthly-authorised-deposit-taking-institution-statistics` |
| `apra_qadis` | `https://www.apra.gov.au/quarterly-authorised-deposit-taking-institution-statistics` |
| `ato_postcode` | `https://data.gov.au/data/dataset/taxation-statistics-postcode-data` |
| `nsw_strata_hub` | `https://data.nsw.gov.au/data/dataset/1-cb153150a28c4f40b66b682e7dc3ff86` |
| `ipart_sydney_water` | `https://www.ipart.nsw.gov.au/documents/final-report/final-report-sydney-water-prices-2025-2030-september-2025` |

### CDR Product Reference Data (lender mortgage rates, no auth)

Every ADI exposes `/cds-au/v1/banking/products`. Required header: `x-v: 3`. Replaces Canstar/RateCity for rate data.

| Name | Endpoint |
|---|---|
| `cdr_prd_cba` | `https://api.commbank.com.au/public/cds-au/v1/banking/products` |
| `cdr_prd_westpac` | `https://digital-api.westpac.com.au/cds-au/v1/banking/products` |
| `cdr_prd_nab` | `https://openbank.api.nab.com.au/cds-au/v1/banking/products` |
| `cdr_prd_anz` | `https://api.anz/cds-au/v1/banking/products` |
| `cdr_prd_macquarie` | `https://api.macquariebank.io/cds-au/v1/banking/products` |
| `cdr_provider_register` | `https://www.cdr.gov.au/find-a-provider` (discover all ADIs) |

### Master Catalogues (discovery)

- `data.nsw.gov.au/data/api/3/action/datastore_search` — NSW CKAN
- `datasets.seed.nsw.gov.au` — NSW environmental + planning
- `data.gov.au` — Federal CKAN
- `data.cityofsydney.nsw.gov.au` — City of Sydney Socrata
- `planningportal.nsw.gov.au/opendata/dataset/?res_format=ARCGIS+REST+SERVICE`

### OSM (fair-use)

| Name | Endpoint |
|---|---|
| `osm_overpass` | `https://overpass-api.de/api/interpreter` |
| `osm_geofabrik_au` | `https://download.geofabrik.de/australia-oceania/australia.html` (PBF) |

---

## Bucket B — Free API Key

### Transport for NSW Open Data Hub

Single free key, header `Authorization: apikey <KEY>`. Covers entire portal.

| Name | Endpoint |
|---|---|
| `tfnsw_gtfs_static` | `https://api.transport.nsw.gov.au/v1/gtfs/schedule` |
| `tfnsw_gtfs_vehiclepos` | `https://api.transport.nsw.gov.au/v2/gtfs/vehiclepos/{mode}` |
| `tfnsw_gtfs_trip_updates` | `https://api.transport.nsw.gov.au/v2/gtfs/realtime/{mode}` |
| `tfnsw_gtfs_alerts` | `https://api.transport.nsw.gov.au/v2/gtfs/alerts/{mode}` |
| `tfnsw_trip_planner` | `https://api.transport.nsw.gov.au/v1/tp/trip` |
| `tfnsw_stop_finder` | `https://api.transport.nsw.gov.au/v1/tp/stop_finder` |
| `tfnsw_opal_patronage` | `https://opendata.transport.nsw.gov.au/dataset/opal-patronage` |
| `tfnsw_roads_incidents` | `https://api.transport.nsw.gov.au/v1/live/hazards/incident/open` |
| `tfnsw_tzp24` | `https://opendata.transport.nsw.gov.au/dataset/population-projections` |

Docs: `https://opendata.transport.nsw.gov.au/developers/documentation`

### Other Free-Key

| Name | Endpoint |
|---|---|
| `nsw_point` | `https://api.nsw.gov.au/Product/Index/22` (address validation) |
| `abs_tablebuilder` | `https://tablebuilder.abs.gov.au/` (UI; prefer `abs_data_api`) |
| `opennem` | `https://api.openelectricity.org.au/` |
| `nsw_ses_flood_portal` | `https://flooddata.ses.nsw.gov.au/` (per-council flood study downloads) |

---

## Bucket C — Free OAuth2 / Bearer

### Domain API

OAuth2 client credentials. Free dev tier rate-limited; covers basic listing search.

| Name | Endpoint |
|---|---|
| `domain_residential_search` | `https://api.domain.com.au/v1/listings/residential/_search` |
| `domain_sales_results` | `https://api.domain.com.au/v1/salesResults/Sydney/listings` |
| `domain_locations` | `https://api.domain.com.au/v1/listings/locations` |

Docs: `https://developer.domain.com.au`

---

## Bucket D — Free, Formal Application Required

| Name | URL | Notes |
|---|---|---|
| `acara_myschool` | `https://www.acara.edu.au/contact-us/acara-data-access` | Data Access Program — approval → XLSX |
| `ahpra_pie` | `https://www.ahpra.gov.au/Registration/Employer-Services/External-data-exchange-services` | Employer-only SOAP |

---

## Bucket E — Scrape

Use sparingly. Cache aggressively. Encode parsed output as versioned `rates.yaml` config (see `M2-financial-profiling.md`).

| Name | URL | What for |
|---|---|---|
| `revenue_nsw_transfer_duty` | `https://www.revenue.nsw.gov.au/taxes-duties-levies-royalties/transfer-duty` | Stamp duty calc |
| `revenue_nsw_land_tax` | `https://www.revenue.nsw.gov.au/taxes-duties-levies-royalties/land-tax/understanding-land-tax/thresholds-and-rates` | Land tax calc |
| `revenue_nsw_fhbas` | `https://www.revenue.nsw.gov.au/grants-schemes/assistance-scheme` | First Home Buyer Assistance Scheme |
| `revenue_nsw_fhog` | `https://www.revenue.nsw.gov.au/grants-schemes/first-home-buyer/new-homes` | First Home Owner Grant |
| `housing_australia_hgs` | `https://www.housingaustralia.gov.au/home-guarantee-scheme` | Federal Home Guarantee |
| `help_to_buy_caps` | `https://firsthomebuyers.gov.au/help-buy-tools-and-resources/help-buy-property-price-caps` | Federal shared equity |
| `your_council_nsw` | `https://www.yourcouncil.nsw.gov.au/data/` | Per-LGA council rates |
| `sydney_water_prices` | `https://www.sydneywater.com.au` | Holding cost |
| `epa_contaminated_land` | `https://app.epa.nsw.gov.au/prclmapp/searchregister.aspx` | Risk overlay (no FeatureServer) |
| `id_community_profiles` | `https://profile.id.com.au/{council-slug}/` | Demographic depth — no API |
| `sqm_research` | `https://sqmresearch.com.au` | Free HTML — weekly rents/vacancy/auction |
| `bom_climate_data_online` | `http://www.bom.gov.au/climate/data/` | Climate normals CSV |
| `csnsw_directory` | `https://www.csnsw.catholic.edu.au/our-schools/` | Catholic schools |
| `ais_nsw_directory` | `https://www.aisnsw.edu.au` | Independent schools |
| `sydney_airport_anef` | `https://aircraftnoise.sydneyairport.com.au/future-noise-anef/` | Airport noise PDF |
| `ica_catastrophe` | `https://icadataglobe.com` | Historical flood/fire validation |
| `helia_lmi_estimator` | `https://www.helia.com.au/the-hub/calculators-estimators/lmi-fee-estimator` | LMI indicative |
| `qbe_lmi_guide` | `https://www.qbe.com/lmi/tools-resources/lmi-connect` | LMI indicative PDF |
| `nswpropertysalesdata` | `https://nswpropertysalesdata.com` | Community VG aggregator |
| `nsw_lrs_hlrv` | `https://hlrv.nswlrs.com.au` | Historical titles viewer |

---

## Excluded — Paid (awareness only, not in scope)

- CoreLogic / Cotality, PropTrack, Pricefinder, HtAG, Archistar, Geoscape Premium
- PEXA Exchange APIs
- NSW LRS live title searches (broker fees)
- Canstar, Mozo, RateCity commercial feeds
- Melbourne Institute HEM via Perpetual Digital
- Google Places, Foursquare paid tier, Mapbox session billing, Walk Score commercial
- Basiq / Adatree / Frollo / Biza CDR intermediaries (production)
- AEMO Dev Portal (participant-only)

---

## Smoke Tests

```bash
# Bucket A
curl -s "https://portal.spatial.nsw.gov.au/server/rest/services/NSW_Cadastre/FeatureServer?f=json" | jq .name
curl -s "https://mapprod3.environment.nsw.gov.au/arcgis/rest/services/ePlanning/Planning_Portal_Principal_Planning/MapServer/layers?f=json" | jq '.layers[].name'
curl -s "https://data.api.abs.gov.au/rest/data/RPPI/all?format=jsondata" | jq .
curl -s "https://www.rba.gov.au/statistics/tables/csv/f1.1-data.csv" | head
curl -s -H "x-v: 3" "https://api.commbank.com.au/public/cds-au/v1/banking/products" | jq '.data.products | length'

# Bucket B
curl -s -H "Authorization: apikey $TFNSW_KEY" "https://api.transport.nsw.gov.au/v1/gtfs/schedule" -o gtfs.zip

# Bucket C
curl -s -H "Authorization: Bearer $DOMAIN_TOKEN" "https://api.domain.com.au/v1/listings/residential/_search"
```

End-to-end test (used as MVP gate): Marrickville 2204 — pull `nsw_cadastre` + `nsw_lep_principal` (zoning) + `nsw_rfs_bfpl` + recent `nsw_vg_psi` sales + `nsw_rental_bond` + `domain_residential_search` listings + `abs_data_api` SA2 demographics + `tfnsw_stop_finder` stops within 800m. All 9 returning clean = ingestion proven.
