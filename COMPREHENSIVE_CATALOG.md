# Comprehensive Global Power Outage Data Sources Catalog

**DisasterDB / FireMap.live**  
**Last updated**: December 11, 2026

Comprehensive list by region/country. Spatial details where available; status notes/placeholders otherwise.

## Europe

### United Kingdom
- **UK Power Networks (UKPN)**: Spatial Point via OpenDataSoft. Endpoint: `https://ukpowernetworks.opendatasoft.com/api/explore/v2.1/catalog/datasets/ukpn-live-faults/records`. Fields: incidentreference, powercuttype, nocustomeraffected, geopoint, estimatedrestorationdate, postcodesaffected. CC BY 4.0. ~15 min.
- **SSEN**: Spatial Point via Power Track API. Public, CC BY 4.0. Lat/lon, ETR, postcodes.
- **NGED, NPG, ENWL, SPEN**: Interactive maps / postcode lists. Status: No independent open FeatureServer confirmed. Often covered by national views.
- **NIE Networks (Northern Ireland)**: Interactive map. Status: Placeholder.

### Netherlands
- **Liander**: Spatial MultiPolygon via ArcGIS FeatureServer. Strong area coverage. Fields: STORING_NUMMER, STORING_STATUS, customers, postcodes, cause, timestamps.
- **Enexis**: Interactive map + some API. Status: Partial; primarily map-based.
- **Stedin**: Interactive map. Status: Placeholder for deeper probe.

### Ireland
- **ESB Networks**: Spatial Point via ArcGIS FeatureServer. Endpoint available. Fields: Fault_line, Customers, Restore (epoch), Status.

### Poland
- **Monitor OSD**: Spatial Point/MultiPoint national aggregator. Endpoints: /api/v1/map and /api/v1/events. Covers PGE, TAURON, ENERGA, ENEA, Stoen.

### Germany
- **Stromnetz Berlin, SWM (München), e-netz, many local DSOs**: Interactive maps. Status: Highly fragmented. No major national open spatial API. Placeholders for individual operators.
- **E.ON**: Interactive / restricted. Status: Placeholder.

### France
- **Enedis**: Interactive map + address/street lists. Status: No public open spatial outage FeatureServer. Asset data (lines, posts) available on open portals. Community projects geocode to OSM.

### Spain
- **e-distribución (Endesa)**: Interactive map. APIs restricted to retailers. Status: Placeholder.
- **i-DE (Iberdrola)**: Interactive map. Status: Placeholder.
- **Others (Viesgo, etc.)**: Similar. Status: Map-based.

### Italy
- **e-distribuzione (Enel)**: Interactive map. Status: No public open spatial API confirmed.
- **Areti, Edyna, others**: Interactive. Status: Placeholders.

### Nordics
- **Finland (Caruna, Elenia, ~15 regional DSOs)**: Interactive outage maps (near real-time). Status: Strong maps, limited open APIs. Placeholders.
- **Sweden (Vattenfall, Ellevio, others)**: Interactive maps. Status: Placeholders.
- **Norway (Elvia, Glitre, Lede)**: Interactive maps. Status: Placeholders.
- **Denmark, Baltics (Elektrilevi, ESO, Sadales)**: Interactive or limited. Status: Placeholders.

### Other Europe
- **Portugal (E-REDES)**: OpenDataSoft for scheduled interruptions (tabular). Status: Limited spatial for live.
- **Austria, Switzerland, Greece (HEDNO), Romania, etc.**: Interactive maps. Status: Placeholders.

## Asia-Pacific

### Australia
- **Energex / Ergon (Energy Queensland)**: Spatial GeoJSON (Point + Polygon). Endpoint available. Rich fields (customers, reason, status, streets).
- **Western Power**: Spatial Polygon via ArcGIS FeatureServer.
- **Powercor / CitiPower / United Energy**: Spatial ArcGIS (Point/Polygon).
- **Ausgrid, Endeavour, Essential Energy, others**: Spatial or map-based. Status: Good coverage for major networks.

### New Zealand
- **Powerco**: Spatial ArcGIS (Point/Polygon).
- **Electra, Orion, Wellington Electricity, WEL Networks**: Spatial ArcGIS for several. Status: Strong for major EDBs.

### Japan
- **TEPCO, Kansai, Kyushu, Tohoku, Hokkaido, etc.**: Interactive maps. Status: Limited open spatial outage feeds. Placeholders.

### South Korea
- **KEPCO**: Interactive maps. Status: Placeholder.

### Taiwan
- **Taipower**: KML during disasters (Open Government Data License). Status: Event-driven spatial.

### China
- **SGCC**: Internal systems. Status: No public open spatial outage API. Placeholder.

### India, Indonesia (PLN), Philippines, etc.
- Status: Primarily interactive maps or limited public data. Placeholders.

## Americas (Outside US/Canada)

### Brazil
- **Enel (São Paulo, Rio, Ceará), CEMIG**: Interactive maps. Status: Limited open spatial. Placeholders.

### Mexico
- **CFE**: Interactive maps. Status: Placeholder.

### Argentina
- **Edenor, Edesur**: Interactive maps. Status: Placeholders.

### Chile, Colombia, etc.
- Status: Placeholders for major utilities.

## Africa

### South Africa
- **Eskom, City of Cape Town**: Interactive maps / limited feeds. Status: Placeholders.

### Others
- Status: Limited public data. Placeholders.

## Middle East

### Saudi Arabia (SEC), UAE, etc.
- Status: Internal systems or interactive. Placeholders.

## Notes
- Spatial details expanded for high-value regions (UK, NL, IE, AU, NZ, PL).
- Placeholders indicate interactive maps, restricted APIs, or no open spatial feed confirmed.
- Individual detailed catalogs available in `catalogs/` for top sources.
- US and Canada excluded.
- Expandable as new sources are identified.

**Comprehensive handoff ready.**
