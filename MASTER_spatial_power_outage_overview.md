# Master Spatial-First Power Outage Sources Overview

**Updated**: December 11, 2026

## Top Spatial Ranking (Low-Hanging Fruit)

| Rank | Source | Geometry | Access | Notes |
|------|--------|----------|--------|-------|
| 1 | Australia (Energex, Western Power, Powercor) | Point + Polygon | Public | GeoJSON + FeatureServers |
| 2 | Liander (Netherlands) | MultiPolygon | Public | ArcGIS, rich fields |
| 3 | UKPN OpenDataSoft | Point (geopoint) | Public, CC BY | ~15 min |
| 4 | SSEN Power Track | Point | Public, CC BY | Near real-time |
| 5 | ESB Ireland | Point | Public | FeatureServer |
| 6 | Poland Monitor OSD | Point | Public | Multi-DSO |
| 7 | powercut.io | Point | Public | Aggregator, ~50 operators |
| 8 | NZ Powerco / Electra | Polygon | Public | ArcGIS |

## powercut.io Notes
Legitimate non-profit aggregator. Polls public feeds. Best single Point source for many European DSOs that lack independent open spatial APIs. See powercut_io_deep_dive_additions.md.

## Top-10 Utilities Audit
Largest by customers (SGCC, PLN, Enel, etc.) generally have weakest open spatial feeds. Strongest open geometry is in mid-sized European and Australian operators.

Full individual catalogs and schema samples available in this repo.
