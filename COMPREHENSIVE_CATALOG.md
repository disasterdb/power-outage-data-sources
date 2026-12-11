# Comprehensive Global Power Outage Data Sources Catalog

**DisasterDB / FireMap.live**  
**Last updated**: December 11, 2026

This is a comprehensive list of power outage data sources by country and utility. Spatial feeds are detailed where available. Non-spatial or limited sources include status notes/placeholders.

## Europe

### United Kingdom
- **UK Power Networks**: Spatial Point (OpenDataSoft, CC BY). Endpoint available.
- **SSEN**: Spatial Point (Power Track API, CC BY).
- **NGED, NPG, ENWL, SPEN, NIE**: Interactive maps / postcode feeds. Status: Covered via national aggregators or interactive portals. No independent open FeatureServer confirmed.

### Netherlands
- **Liander**: Spatial MultiPolygon (ArcGIS FeatureServer). Strong.
- **Enexis, Stedin**: Interactive maps. Status: Partial public data; primarily map-based.

### Ireland
- **ESB Networks**: Spatial Point (ArcGIS FeatureServer).

### Poland
- **Monitor OSD**: Spatial Point/MultiPoint aggregator covering PGE, TAURON, ENERGA, ENEA, Stoen.

### Germany
- **Multiple local DSOs (E.ON, SWM, Stromnetz Berlin, etc.)**: Interactive maps. Status: Fragmented. No major national open spatial API. Placeholders for individual operators.

### France
- **Enedis**: Interactive map + address lists. Status: No public open spatial outage API. Asset data available on open portals. Community geocoding projects exist.

### Spain
- **e-distribución, Iberdrola/i-DE, others**: Interactive maps. Status: APIs restricted to retailers. Public map only.

### Italy
- **e-distribuzione (Enel), Areti, others**: Interactive maps. Status: No public open spatial API confirmed.

### Nordics (Finland, Sweden, Norway, Denmark, Baltics)
- **Caruna, Elenia (FI); Vattenfall, Ellevio (SE); Elvia, Glitre (NO); etc.**: Interactive maps. Status: Strong maps, limited open APIs. Placeholders.

### Others (Portugal E-REDES, Austria, Switzerland, Greece HEDNO, Romania, etc.)
- Status: Primarily interactive maps or limited open data (historical/scheduled). Placeholders with notes.

## Asia-Pacific

### Australia
- **Energex/Ergon**: Spatial GeoJSON (Point + Polygon).
- **Western Power, Powercor/CitiPower, Ausgrid, Endeavour, others**: Spatial ArcGIS FeatureServers (Point/Polygon).

### New Zealand
- **Powerco, Electra, Orion, Wellington Electricity, etc.**: Spatial ArcGIS (Point/Polygon) for several. Status: Good coverage for major EDBs.

### Japan
- **Regional T&D (TEPCO, Kansai, Kyushu, etc.)**: Interactive maps. Status: Limited open spatial outage feeds.

### South Korea
- **KEPCO**: Interactive maps. Status: Placeholder.

### Taiwan
- **Taipower**: KML during disasters (open license). Status: Event-driven spatial.

### China
- **SGCC**: Internal systems. Status: No public open spatial outage API.

### India, Indonesia (PLN), Philippines, etc.
- Status: Primarily interactive maps or limited public data. Placeholders.

## Americas (Outside US/Canada)

### Brazil
- **Enel, CEMIG, others**: Interactive maps. Status: Limited open spatial.

### Mexico
- **CFE**: Interactive maps. Status: Placeholder.

### Argentina
- **Edenor, Edesur**: Interactive maps. Status: Placeholder.

### Chile, Colombia, etc.
- Status: Placeholders for major utilities.

## Africa

### South Africa
- **Eskom, City of Cape Town**: Interactive maps / limited feeds. Status: Placeholder.

### Others
- Status: Limited public data. Placeholders.

## Middle East

### Saudi Arabia (SEC), UAE, etc.
- Status: Internal systems or interactive. Placeholders.

## Notes
- This catalog covers all major researched sources.
- Spatial details are in individual catalogs/ where available.
- Placeholders indicate interactive maps, restricted APIs, or no open spatial feed confirmed.
- US and Canada excluded (parallel system).
- Expandable by country as new sources are identified.

**Comprehensive handoff ready.**
