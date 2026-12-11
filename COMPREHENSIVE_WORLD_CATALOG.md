# Comprehensive Worldwide Power Outage Data Sources Catalog

**Status as of December 11, 2026.** Spatial details where available. Placeholders with status comments for others.

## Legend
- **Spatial**: Native geometry available (Point / Polygon / GeoJSON / ArcGIS)
- **Map**: Interactive map only (no open API or limited)
- **Restricted**: API exists but access limited (retailers, login, etc.)
- **Placeholder**: No public outage feed identified

## Europe
### United Kingdom
- **UK Power Networks**: Spatial — OpenDataSoft Point (geopoint). CC BY 4.0. Endpoint available.
- **SSEN**: Spatial — Power Track Point. CC BY 4.0.
- **NGED, NPG, ENWL, SPEN, NIE**: Map / partial OpenDataSoft. See individual notes.

### Netherlands
- **Liander**: Spatial — ArcGIS MultiPolygon. Public.
- **Enexis, Stedin**: Map / partial. Liander is the strongest.

### Ireland
- **ESB Networks**: Spatial — ArcGIS Point. Public.

### France
- **Enedis**: Map (street/address). Strong open asset data (ArcGIS Lines/Points). No public live outage geometry API. Placeholder for live outages.

### Germany
- Multiple regional DSOs: Map only. No national open spatial feed. Placeholder.

### Spain
- **e-distribución**: Restricted API (retailers). Map only for public. Placeholder.

### Italy
- **e-distribuzione**: Map only. Placeholder.

### Poland
- **Monitor OSD**: Spatial — Point API (aggregates Tauron, Energa, PGE, etc.).

### Others (Nordics, Baltics, Central Europe)
- Most: Map only. Placeholders. Some asset data available.

## Asia-Pacific
### Australia
- **Energex / Ergon**: Spatial — GeoJSON GeometryCollection (Point + Polygon).
- **Western Power, Powercor, Endeavour, Ausgrid**: Spatial — ArcGIS FeatureServers.

### New Zealand
- **Powerco, Electra, Top Energy**: Spatial — ArcGIS Polygon / Point.

### Japan
- Regional T&D (TEPCO, Kansai, etc.): Map only. Placeholder.

### South Korea
- **KEPCO**: Map. Placeholder.

### Taiwan
- **Taipower**: Event-driven KML (disasters). Open license. Placeholder for continuous.

### China
- **SGCC**: Limited public. Placeholder.

### India
- Multiple state DISCOMs: Map or none. Placeholder.

### Indonesia
- **PLN**: Map. Placeholder.

## Americas (outside US/Canada)
### Brazil
- **Enel, CEMIG**: Map. Placeholder.

### Mexico
- **CFE**: Map. Placeholder.

### Argentina
- **Edenor, Edesur**: Map. Placeholder.

## Africa / Middle East
- Most: Map or none. Placeholders (e.g. City of Cape Town has some data).

## Notes
This is a living catalog. Detailed schemas and endpoints for spatial sources are in `catalogs/` and `schemas/`. Placeholders will be updated as new open feeds are discovered.

Full country-by-country expansion ongoing.
