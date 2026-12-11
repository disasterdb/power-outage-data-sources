# Master Spatial-First Power Outage Sources Overview

**Date**: December 11, 2026  
**Purpose**: High-level spatial summary of all researched countries for GitHub hand-off and cross-team audit.  
**Focus**: Low-hanging fruit for extraction (native geometry or easily joinable). Schemas and geometries noted where examined.  
**US & Canada**: Excluded (already covered on parallel system).

## High-Level Spatial Ranking (Low-Hanging Fruit First)

| Rank | Country / Source | Best Spatial Sources | Geometry | Machine-Readable? | Priority |
|------|------------------|----------------------|----------|-------------------|----------|
| 1 | Australia | Energex/Ergon GeoJSON, ArcGIS (Western Power, Powercor, Endeavour) | Point + Polygon / GeometryCollection | Yes | ★★★★★ |
| 2 | Netherlands | Liander ArcGIS FeatureServer, national energieonderbrekingen.nl | Polygon / MultiPolygon / Point | Yes (Liander public) | ★★★★★ |
| 3 | United Kingdom | UK Power Networks Live Faults (OpenDataSoft) | Points (geopoint) | Yes (API) | ★★★★★ |
| 4 | Ireland | ESB Networks ArcGIS FeatureServer | Point | Yes | ★★★★☆ |
| 5 | New Zealand | Powerco ArcGIS, Top Energy FeatureServer | Polygon | Yes | ★★★★☆ |
| 6 | Poland | Monitor OSD / PGE APIs | Point | Yes | ★★★★☆ |
| 7 | powercut.io | Multi-country /api/now.json | Point (lat/lon) | Yes | ★★★★☆ |
| ... | (others) | See individual catalogs | Mixed | Partial | Lower |

## Key Spatial Sources (probed)
- **Liander (NL)**: Public ArcGIS, Polygon/MultiPolygon, GeoJSON support, rich fields (STORING_NUMMER, status, customers, postcodes, cause, dates).
- **UKPN**: OpenDataSoft, Point geopoints, CC BY, ~15min.
- **ESB (Ireland)**: Public FeatureServer, Point.
- **Energex/Ergon**: Static GeoJSON GeometryCollection (Point + Polygon).
- **Western Power / Powercor**: ArcGIS Polygons/Points.
- **Powerco / Top Energy (NZ)**: ArcGIS Polygons.

Individual country markdown files contain full endpoint lists, schemas, and notes.

Compiled for DisasterDB / FireMap.live research.