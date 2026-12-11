# Power Outage Data Sources

Spatial-first catalog of global power outage data sources by country, utility, and region.

**Focus**: Native geometry (Point, Polygon, MultiPolygon, GeoJSON, ArcGIS FeatureServer) for easy extraction.

## Highest Priority Spatial Sources
1. **Australia** — Energex/Ergon GeoJSON (GeometryCollection: Point+Polygon), Western Power / Powercor / Endeavour ArcGIS
2. **Netherlands** — Liander ArcGIS FeatureServer (MultiPolygon, public, rich fields)
3. **United Kingdom** — UK Power Networks OpenDataSoft (geopoint Points, CC BY) + **SSEN Power Track** (Points, CC BY)
4. **Ireland** — ESB Networks ArcGIS FeatureServer (Points)
5. **Poland** — Monitor OSD API (Points)
6. **New Zealand** — Powerco / Top Energy / Electra ArcGIS (Polygons)
7. **powercut.io** — Multi-country aggregator `/api/now.json` (Points, ~50 operators)

See MASTER_spatial_power_outage_overview.md for full ranking and schema notes.

Individual country catalogs under `catalogs/`.

**US & Canada** excluded (covered on parallel system).
