# Comprehensive Worldwide Power Outage Data Sources Catalog

**Expanded regional details — December 14, 2026.**

## Legend
- **Spatial**: Native geometry (Point / Polygon / GeoJSON / ArcGIS)
- **Map**: Interactive map only
- **Restricted**: Limited access API
- **Placeholder**: No public feed confirmed

## Europe

### United Kingdom
- **UK Power Networks**: Spatial — OpenDataSoft Point. Endpoint: ukpowernetworks.opendatasoft.com/.../ukpn-live-faults. CC BY 4.0. ~15 min.
- **SSEN**: Spatial — Power Track Point. CC BY 4.0.
- **National Grid Electricity Distribution (NGED)**: Map + partial open data.
- **Northern Powergrid, Electricity North West, SP Energy Networks, NIE Networks**: Map or partial OpenDataSoft. Placeholders for full spatial.

### Netherlands
- **Liander**: Spatial — ArcGIS MultiPolygon. Public FeatureServer. Best polygon source.
- **Enexis**: Map / restricted API.
- **Stedin**: Map.

### Ireland
- **ESB Networks**: Spatial — ArcGIS Point FeatureServer. Public.

### France
- **Enedis**: Map (address/street based). Strong open asset data (lines, poles). No public live outage geometry. Placeholder for outages.

### Germany
- Many regional DSOs (e.g. Stromnetz Berlin, SWM): Map only. No national open spatial. Placeholder.

### Spain
- **e-distribución**: Spatial — ArcGIS FeatureServer (official, Avería MT/BT). Adapter shipped.
- Others (Iberdrola i-DE, etc.): Map.

### Italy
- **e-distribuzione**: Spatial — ArcGIS FeatureServer (official). Adapter shipped.
- Regional (Areti, Edyna): Map / partial spatial.

### Poland
- **Monitor OSD**: Spatial — Point API aggregating Tauron, Energa, PGE, etc. Public.

### Nordics & Baltics
- **Norway — Elvia**: Spatial — Public ArcGIS FeatureServer (`avbrudd2_offentlig_visning`, layers 0 points + 1 polygons). Adapter `NoElviaAdapter` shipped + registered (NO-EAST ~40%). Checklist complete in catalogs/scandinavia_power_outage_sources.md. Covers Oslo/Akershus/Innlandet/Østfold.
- Finland (Caruna, Elenia): Map.
- Norway (other DSOs: Glitre, Lede, etc.): Map.
- Sweden (Vattenfall, Ellevio): Map.
- Denmark (Radius, Cerius, N1): Map.
- Estonia, Latvia, Lithuania: Map. Placeholders.

### Other Europe
- Portugal (E-REDES): OpenDataSoft for historical indicators. Map for live.
- Austria, Switzerland, Greece, Romania, etc.: Map or placeholders.

## Asia-Pacific

### Australia
- **Energex / Ergon**: Spatial — Static GeoJSON (Point + Polygon).
- **Western Power**: Spatial — ArcGIS Polygon.
- **Powercor / CitiPower**: Spatial — ArcGIS Point.
- **Endeavour, Ausgrid, others**: ArcGIS or Map. Strong overall coverage.

### New Zealand
- **Powerco, Electra, Top Energy, Orion**: Spatial — ArcGIS Polygon/Point.

### Japan
- Regional T&D companies (TEPCO, Kansai, Kyushu, etc.): Map only. Placeholders.

### South Korea
- **KEPCO**: Map. Placeholder.

### Taiwan
- **Taipower**: Event-driven KML (disasters). Open license. Placeholder for continuous live.

### China, India, Indonesia, Philippines, etc.
- SGCC, PLN, various DISCOMs: Map or limited. Placeholders.

## Americas (non-US/Canada)
- **Brazil** (Enel, CEMIG, Copel): Map / partial spatial (CEMIG WP-JSON, Copel JSON). Placeholders for others.
- **Mexico** (CFE): Map. Placeholder.
- **Argentina** (Edenor, Edesur): Map. Placeholders.
- **Chile**: Map. Placeholder.

## Africa & Middle East
- **South Africa** (Eskom, Cape Town): Map / limited. Placeholders.
- **Saudi Arabia** (SEC): Limited. Placeholder.

## Notes
Detailed schemas and query examples for all Spatial sources are in `catalogs/` and `schemas/`. This catalog will be expanded country-by-country as more research is added.

US and Canada excluded (parallel system).
