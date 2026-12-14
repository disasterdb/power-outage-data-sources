# Scandinavia (Nordics) Power Outage Sources

**Last updated:** 2026-12-14 (Elvia adapter shipped)  
**Status:** Clean public official spatial feed confirmed for Elvia (Norway) FeatureServer — adapter implemented and registered in GeoScobie/poweroutage_etl. Other major DSOs (Sweden Ellevio/Vattenfall, Denmark Radius/Cerius/N1, Finland Caruna/Elenia) have interactive outage maps only — scrape + geocode path. powercut.io fully excluded.  
**Note:** Always poll official public endpoints every cycle. No aggregators. powercut.io is **not** used. Spatial first.

The Nordic region (Norway, Sweden, Denmark, Finland) has highly fragmented distribution: many local DSOs (often municipal or regional) under national TSOs (Statnett, Svenska kraftnät, Energinet, Fingrid). No single national open FeatureServer for distribution outages exists comparable to Spain/Italy Enel feeds. Primary path is direct DSO maps/feeds.

## Primary Official Spatial Sources (Direct ETL)

### Elvia (Norway) — Public ArcGIS FeatureServer (priority) ✅ SHIPPED

- **Endpoint:** `https://services-eu1.arcgis.com/AcdYbPzrkOfBOQDL/arcgis/rest/services/avbrudd2_offentlig_visning/FeatureServer`
- **Layers:**
  - Layer 0: `points` (esriGeometryPoint)
  - Layer 1: `polygons` (esriGeometryPolygon)
- **Query example (GeoJSON points):** `https://services-eu1.arcgis.com/AcdYbPzrkOfBOQDL/arcgis/rest/services/avbrudd2_offentlig_visning/FeatureServer/0/query?where=1=1&outFields=*&returnGeometry=true&f=geojson`
- **Geometry:** Points and polygons (UTM zone 33N / EPSG:32633; ArcGisAdapter requests outSR=4326 for WGS84).
- **Key fields (both layers):**
  - `antallkunder`: Number of customers affected (integer)
  - `avbruddstype`: Outage type (e.g. "Unplanned")
  - `statusavbrudd`: Status (e.g. "deenergized")
  - `strombruddoppdaget`: Outage detected (date)
  - `utkoblingstart` / `utkoblingslutt`: Disconnection start/end (date)
  - `geoevent_receivedtime`: Last updated
  - `kommune`, `kommunenummer`, `fylke`, `postnummer`, `poststed`, `nettstasjon`, `beskrivelse` (customer message)
- **Notes:** Public, no auth. Supports JSON/geoJSON/PBF. maxRecordCount typically 1000–2000. Definition query on polygons filters active deenergized with customers > 0. Covers Elvia's large area (Oslo, Akershus, Innlandet, Østfold — ~2 million people, ~50,000 km²). Official source — poll every cycle. Verified live 2026-12-13. Adapter: `etl/adapters/no-elvia.ts` (NoElviaAdapter, multi-layer) registered in international.ts.
- **Map page:** https://www.elvia.no/strombruddskart/

## Other Operator Maps (scrape if needed)

| Operator | Country | Region (approx.) | URL | Type | Geometry / Notes |
|----------|---------|------------------|-----|------|------------------|
| Ellevio | Sweden | Stockholm, Uppsala, Värmland, Halland, etc. (~960k customers) | https://avbrottskarta.ellevio.se/ | Interactive map | Planned + unplanned. County summaries, address search, customers, ETR. Updates frequently. No confirmed public FeatureServer/GeoJSON. |
| Vattenfall Eldistribution | Sweden | Broad (Norrland, parts of south; one of largest) | Vattenfall outage pages / maps | Interactive map | Regional outage maps. Scrape or address-based. |
| E.ON Energidistribution | Sweden | Southern/central | E.ON outage map | Interactive map | Similar to above. |
| Radius Elnet | Denmark | Greater Copenhagen / North Zealand | https://radiuselnet.dk/ (strømafbrydelse / map) | Interactive map | Live unplanned outages (points/areas). Customer counts, cause, ETR. Planned often notified separately. |
| Cerius | Denmark | South/West Zealand, Lolland-Falster | https://cerius.dk/stroemafbrydelse/ | Interactive map | Similar live map for unplanned. |
| N1 | Denmark | Large parts of Jutland | https://n1.dk/driftsstatus | Interactive map / list | Ongoing, planned, finished. Address search. |
| Caruna | Finland | Large areas (Uusimaa, etc.; major DSO) | https://plus.caruna.fi/hairiokartta | Interactive map | Updated ~2 min. Medium + low voltage faults + planned MV. Customers, ETR, municipality. Address search. |
| Elenia | Finland | Central/south Finland | https://www.elenia.fi/sahkokatkot/sahkokatkokartta | Interactive map | Live outages. Links to national view. |
| Other Finnish DSOs (Helen, Tampere, etc.) | Finland | Local | Individual häiriökartta pages | Interactive maps | Most major ones publish maps. |

**Geometry notes:** Points approximate or area-based on click. Customer counts and estimated restoration commonly available. No open bulk FeatureServer/GeoJSON confirmed for these (unlike Elvia). Scrape HTML/map tiles + geocode (municipality/street) for ETL.

### National Aggregators / Context (use carefully or secondary)

- **Finland — Sähkökatkokartta (Energiateollisuus):** https://www.xn--shkkatkokartta-5hb40a.fi/ or via energia.fi. Aggregates participating DSOs' map feeds nationally. Real-time customer counts by municipality. Prefer direct DSO maps where possible; useful for coverage overview.
- **Sweden — Avbrott.se:** Aggregates ~72 DSOs (92% coverage). Real-time map. Not primary (aggregator); use for discovery only.
- **TSO status (system level, not distribution customer outages):**
  - **Fingrid (Finland):** Open data — "Sähköjärjestelmän käyttötilanne" traffic light dataset (dataset 209). Green/yellow/red/black/blue system state. https://data.fingrid.fi/datasets/209
  - **Energinet (Denmark):** Open data portal (energidataservice.dk) — PowerSystemRightNow and related real-time system data. Not customer distribution outages.
  - **Statnett (Norway):** System operation data / maps at statnett.no. No public bulk distribution outage FeatureServer identified.
  - **Svenska kraftnät (Sweden):** Transmission focus; distribution via DSOs.

## Secondary / Aggregator Sources (never use — official only)

powercut.io is **fully excluded**. Prefer direct official DSO maps/FeatureServers. Other user-report or scraper sites (various national "strømbrudd"/"strömavbrott"/"sähkökatko" aggregators) are not used for ETL.

## Official / Regulator (non-live)

- **Norway (NVE / RME):** Historical interruption statistics (SAIDI/SAIFI via FASIT system). Grid asset maps (Nettanlegg) via NVE MapServer (not live outages).
- **Sweden (Energimarknadsinspektionen):** Annual municipality-level interruption indicators (SAIDI/SAIFI/CEMI).
- **Denmark / Finland:** Similar annual reliability stats via regulators / industry associations. No live national spatial distribution portal.

## ETL Wiring Checklist — Scandinavia (official sources only)

**Policy:** Poll official public endpoints/maps every cycle. Direct FeatureServer preferred. For interactive maps: scrape + geocode (municipality/street centroids or address). No aggregators. powercut.io excluded.

### Elvia (Norway FeatureServer) ✅ SHIPPED

- [x] Adapter for `avbrudd2_offentlig_visning` FeatureServer (layers 0/1). — `no-elvia.ts` on main
- [x] Query GeoJSON with `outFields=*` + geometry. — ArcGisAdapter handles
- [x] Map fields: `antallkunder` → customers, `avbruddstype` → type (unplanned/planned), dates, `kommune`/`poststed`.
- [x] Reproject EPSG:32633 → WGS84. — outSR=4326 requested
- [x] Handle maxRecordCount / pagination if needed. — ArcGisAdapter pagination
- [x] Filter active (`statusavbrudd` deenergized or equivalent). — polygons layer definition query
- [x] Register adapters in international.ts (import + NO-EAST coverage + instantiation).

### Other DSOs (scrape path)

- [ ] Identify stable map endpoints or AJAX feeds for Ellevio, Vattenfall, Radius, Cerius, N1, Caruna, Elenia.
- [ ] Scrape customer counts, locations (address/municipality), start/ETR, type.
- [ ] Geocode via DisasterDB or equivalent (cached municipality centroids / street points).
- [ ] Standardize to GeoJSON points (or polygons where available).

### General

- [x] Register adapters in international.ts (or equivalent). — NoElviaAdapter
- [x] Coverage entry for NO/SE/DK/FI. — NO-EAST partial ~40% (Elvia); SE/DK/FI open
- [ ] Test live queries; handle rate limits / HTML changes. — Elvia verified; scrape targets pending
- [x] Exclude powercut.io and other aggregators.

## Integration Notes (ETL)

- Elvia is the clear spatial win — **implemented and registered** (`NoElviaAdapter` in `etl/adapters/no-elvia.ts` + `etl/registry/international.ts`).
- Remaining coverage via scraping + geocoding (Germany-style path).
- National TSO traffic lights / system state useful for context (not customer outages).
- Finnish national map can supplement but prefer primary DSO sources.

## Coverage Gaps

- No bulk public FeatureServer/GeoJSON for major Swedish, Danish, or Finnish DSOs (interactive maps only).
- Low-voltage / last-mile faults often not shown or delayed on maps (common pattern).
- Smaller DSOs may lack public maps — rely on news/X for major events if needed (secondary).
- Historical data available via regulators but not live spatial.
- Norway: Glitre, Lede, and other DSOs outside Elvia territory still uncovered (scrape path).

**Next:** Research stable scrape targets for Ellevio, Caruna, Radius/Cerius/N1; implement scrape+geocode adapters. Update COMPREHENSIVE_WORLD_CATALOG.md Nordics section to Spatial for Elvia.
