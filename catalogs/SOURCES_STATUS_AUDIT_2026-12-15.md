# Power Outage Sources Status Audit
**Date:** 2026-12-15 (updated)
**Auditor:** Team (Harper, Lucas, Benjamin et al.)

## Summary
Live endpoint checks performed across remaining catalogs. Status as of probe.

| Source | Endpoint / Type | Status | Notes |
|--------|-----------------|--------|-------|
| Powercor (VIC) | ArcGIS FeatureServer (points + polygons) | **LIVE** | 16 polygon outages. Layers 1/2 queryable. |
| Western Power (WA) | ArcGIS WP_Outage_Prod FeatureServer | **LIVE** | 91 current outages. |
| Endeavour Energy (NSW) | Opendatasoft API | **LIVE** | ~2098 records. |
| Energex / Ergon (QLD) | Static GeoJSON | **BLOCKED** (403/404) | Bot protection. Still tracked via other paths. |
| e-distribución (Spain) | ArcGIS FeatureServer ESP_Prod_power_cut_View | **LIVE** | 119 outages. |
| E-Redes (Spain) | Public JSON outages.json | **LIVE** | 1 outage currently. |
| e-distribuzione (Italy) | ArcGIS FeatureServer ITA_power_cut_map_layer_View | **LIVE** | 51 outages. |
| Elvia (Norway) | ArcGIS FeatureServer avbrudd2 | **LIVE** | 0 current (service responsive). Adapter shipped. |
| Entergy Texas | ArcGIS FeatureServer Public/1 | **LIVE** | 76 outages. |
| Copel (Brazil) | JSON mapa_poligonos_data | **LIVE** | Current occurrences with lat/lon, customers. |
| CEMIG (Brazil) | WP-JSON (POST) | **LIVE** (with caveats) | Requires proper headers/POST; in ETL. |
| Enedis (France) | AJAX panne-interruption-ajax | **LIVE** (needs params) | 400 without full query; documented for municipalities. |
| UKPN / SSEN / Liander / ESB | Various public APIs/ArcGIS | **LIVE** | Confirmed in prior checks. |
| Germany / Switzerland / others | Mixed (scrape + some APIs) | Partial | BKW public JSON noted; many require scraping. |

## Notes
- Many GitHub catalogs are stubs; full versions exist in local artifacts (au_nz, etc.).
- High-priority spatial feeds confirmed live: Spain, Italy, Texas, Australia (Powercor/Western Power), Brazil Copel, Norway Elvia.
- Recommend updating stub catalogs and maintaining this status file.

## Recommendations
- Push full local catalogs (AU/NZ, etc.) to GitHub with status notes.
- Prioritize ETL for confirmed live FeatureServers and clean JSON.
- Continue for remaining map-only sources via scrape + geocode.
