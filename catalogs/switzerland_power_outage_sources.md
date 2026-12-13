# Switzerland Power Outage Sources

**Last updated:** 2026-12-13 (BKW API section added)  
**Status:** No national open spatial API. Coverage requires scraping aggregator + operator pages.  
**Note:** powercut.io is **not** used. We replace it with direct sources.

## Primary Scrape Targets

### 1. outage.ch (Independent Aggregator)
- **URL:** https://outage.ch/
- **Coverage:** Aggregates official reports from BKW, Romande Energie, ewl Luzern, SES, AIL, IWB, and others with public pages.
- **Format:** HTML lists of active / planned / recently ended outages + detail pages (e.g. `/stromausfall/...`).
- **Update frequency:** Live (operator pages polled ~every 15 min).
- **Spatial:** Location names (municipality + canton). Geocoding required.
- **Notes:** Requires official source or two credible sources. Gaps in Zürich, Central and Eastern Switzerland where operators do not publish machine-readable or public outage lists.

### 2. Direct Operator Pages

| Operator | Region | URL | Type | Notes |
|----------|--------|-----|------|-------|
| BKW | Bern, parts of Solothurn, Jura, etc. | https://outage.bkw.ch/ | Interactive map | Points at transformer stations. Current + planned. **Public JSON API, no auth: see [BKW API](#bkw-api-api-outagebkwch) below. Implemented as `ch-bkw` in the ETL.** |
| Romande Energie | Vaud, Valais, Fribourg, parts of Geneva | https://www.romande-energie.ch/infos-pannes | Map | Current and planned outages. |
| ewl | Luzern | https://www.ewl-luzern.ch/kundencenter/stoerungen | Lists | Current and planned interruptions. |
| IWB | Basel-Stadt | https://www.iwb.ch/servicecenter/unterbrueche-stoerungen/unterbrueche | Tables | Planned and current. |
| CKW | Central Switzerland | (operator Störungsseite) | Status/list | Covered by outage.ch where public. |
| SES | Ticino | (operator page) | Lists | Covered by outage.ch. |
| AIL | Ticino | (operator page) | Lists | Covered by outage.ch. |
| ewz | Zürich | Limited public outage map | - | Coverage gap; check outage.ch. |
| Others (WWZ, EBL, etc.) | Various | Public Störungsseiten | Lists/tables | outage.ch aggregates those with public pages. |

## BKW API (api-outage.bkw.ch)

The BKW map at https://outage.bkw.ch is backed by an unauthenticated JSON API (found by reverse-engineering the web app, not a documented or contractual API; keep polling polite). Base: `https://api-outage.bkw.ch/api/services`. Checked 2026-12-13.

| Endpoint | Returns | Notes |
|----------|---------|-------|
| `GET /trafo/state?supplier=bkw` | `[{ trafoNumber, trafoName, supplyState, affectedCustomers, latitude, longitude }]` | Live outages at transformer-station level (WGS84). **Keep only `supplyState == "FAILURE"`.** In the 2026-12-13 check the array held only failing stations (1 entry, `affectedCustomers: 0`, so the customer count may not be populated). No timestamps, cause or ETR are provided. |
| `GET /supplier?supplier=bkw` | `[{ eicx, name: "BKW Energie AG", coverageArea: MultiPolygon }]` | Service territory polygon, about 2.2 MB (155 polygons). Rarely changes: cache it and refresh daily. `eicx` = `12X-0000000858-F`. |
| `GET /supplyZone/state?supplier=bkw` | City / postcode level state | **Intermittently returns HTTP 500** (500 on 2026-12-13). Treat as optional: try it, skip on failure, never fail the run. |

ETL connector: `ch-bkw` in https://github.com/GeoScobie/poweroutage_etl (`etl/adapters/bkw.ts`). Mapping: `id = ch-bkw:<trafoNumber>`, `country = CH`, `region = CH-ALL`, `source_platform = bkw-api`, `outage_type = unplanned`, `municipality`/`area` = `trafoName`, raw trafo fields kept in `metadata`. The coverage polygon is written to `service-territories.geojson` (cached under `.cache/`, daily refresh).

## Supplementary Sources

- **Community / user-report maps:**
  - https://stromausfall.org/karte/ch/
  - https://www.selectraenergie.ch/ (French-speaking)
  - https://geoblackout.com/
- **Official non-live:**
  - ElCom (regulator): annual SAIDI/SAIFI statistics
  - Swissgrid (TSO): transmission-level only
  - Alertswiss: major civil protection events
  - PowerTracker: shortage / contingency scenarios

## Integration Notes (ETL)

- BKW is the exception: it has an open JSON API with coordinates (see BKW API above, wired into the ETL as `ch-bkw`). No confirmed public GeoJSON, ArcGIS FeatureServer, or open outage API from the other major Swiss DNOs.
- Recommended approach: custom scrapers for outage.ch HTML + key operator map/list pages.
- Geocode municipality/address strings to points where lat/lon is not provided.
- Prioritize outage.ch as the single multi-operator entry point, supplemented by the BKW API (done) and direct scrapes of the Romande Energie map for higher spatial fidelity.

## Coverage Gaps

- Zürich (ewz) and many smaller utilities in Central/Eastern Switzerland publish limited or no public outage data.
- No single national spatial feed exists.

---

*Part of the DisasterDB / PowerOutageMap.live spatial-first catalog. Replaces any previous powercut.io dependency.*
