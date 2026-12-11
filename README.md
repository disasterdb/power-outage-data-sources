# Power Outage Data Sources — Spatial-First Handoff

**Clear, organized catalog for extraction and audit.**

## How to use this repo
1. Start with **MASTER_spatial_ranking.md** for priority order.
2. Go to `catalogs/` for country/utility details.
3. See `schemas/` for concrete JSON/GeoJSON examples and field types.
4. `notes/` contains audits (powercut.io, top-10 utilities, etc.).

## Top 5 Ready-to-Extract Spatial Sources
| Rank | Source | Endpoint | Geometry | License |
|------|--------|----------|----------|---------|
| 1 | UK Power Networks | [OpenDataSoft](https://ukpowernetworks.opendatasoft.com/api/explore/v2.1/catalog/datasets/ukpn-live-faults/records) | Point (geopoint) | CC BY 4.0 |
| 2 | Liander (NL) | [ArcGIS](https://services1.arcgis.com/v6W5HAVrpgSg3vts/ArcGIS/rest/services/IStoringen_Productie_V7/FeatureServer/0) | MultiPolygon | Public |
| 3 | ESB Ireland | [ArcGIS](https://services2.arcgis.com/WRtfelnPg3R7bCEW/ArcGIS/rest/services/ESB_Outages/FeatureServer/0) | Point | Public |
| 4 | powercut.io | [https://powercut.io/api/now.json](https://powercut.io/api/now.json) | Point (lat/lon) | Per-source |
| 5 | SSEN Power Track | Public JSON API | Point | CC BY 4.0 |

**US & Canada** excluded (parallel system).
