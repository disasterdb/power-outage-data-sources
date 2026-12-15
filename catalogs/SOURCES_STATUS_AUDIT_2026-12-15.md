# Power Outage Sources Status Audit
**Date:** 2026-12-15
**Auditor:** Team (Lucas et al.)

## Summary
Live endpoint checks performed. Status as of probe.

| Source | Endpoint / Type | Status | Notes |
|--------|-----------------|--------|-------|
| Powercor (VIC) | ArcGIS FeatureServer (points + polygons) | **LIVE** (200) | Layers 1/2 queryable. Sample data present. |
| Endeavour Energy (NSW) | Opendatasoft API outagecustomerlive | **LIVE** (200) | ~2098 records, live unplanned. |
| Elvia (Norway) | ArcGIS FeatureServer avbrudd2 | **LIVE** (200) | Adapter already shipped. |
| e-distribución (Spain) | ArcGIS FeatureServer ESP_Prod_power_cut_View | **LIVE** (200) | Clean public feed. |
| Energex / Ergon (QLD) | Static GeoJSON | **BLOCKED** (403) | Direct GeoJSON 403. Site outage finder also 403 from probe (bot protection). PowerOutageMap.live still tracks Energex. Alternative path needed (scrape or new endpoint). |
| Western Power, others | Various | Pending | Full catalog audit ongoing. |

## AU/NZ Notes
- GitHub catalog/au_nz_power_outage_sources.md is a stub. Full detailed catalog exists in local artifacts.
- Strongest remaining spatial: Powercor ArcGIS, Endeavour open data, Western Power (to verify), Powerco NZ.

## Recommendations
- Update AU/NZ catalog on GitHub with full details + current status.
- For Energex: investigate current map backend or use existing ETL path if available.
- Continue systematic probes for all catalogs (BR, FR, DE, IT, ES, CH, TX, etc.).
- Status should be maintained in catalogs/STATUS.md or per-catalog updates.
