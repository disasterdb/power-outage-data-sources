# Power Outage Data Sources — Spatial-First Catalog

**Concrete schemas and API details for handoff.**

## Schema Samples
See `catalogs/schemas/` for:
- `ukpn_schema_sample.md` — UKPN OpenDataSoft with example JSON
- `liander_schema_sample.md` — MultiPolygon ArcGIS example
- `esb_schema_sample.md` — Ireland Point example
- `powercut_io_schema_sample.md` — Aggregator example

## Top Endpoints
- UKPN: `https://ukpowernetworks.opendatasoft.com/api/explore/v2.1/catalog/datasets/ukpn-live-faults/records`
- Liander: `https://services1.arcgis.com/v6W5HAVrpgSg3vts/ArcGIS/rest/services/IStoringen_Productie_V7/FeatureServer/0/query?f=geojson&outSR=4326`
- ESB: `https://services2.arcgis.com/WRtfelnPg3R7bCEW/ArcGIS/rest/services/ESB_Outages/FeatureServer/0/query?f=geojson&outSR=4326`
- powercut.io: `https://powercut.io/api/now.json`

All include geometry type, key fields, and sample structures.
