# Germany Power Outage Sources

**Last updated:** 2026-12-13  
**Status:** Highly fragmented. ~800+ distribution system operators (DSOs) + 4 TSOs. No single national open spatial FeatureServer or bulk GeoJSON for live outages confirmed. Primary path is the national aggregator stoerungsauskunft.de + individual public interactive maps/lists from large DSOs (scraping required).  
**Note:** powercut.io is **not** used. We replace it with direct official / operator sources.

Germany's electricity distribution is highly decentralized. Large DSOs (Westnetz/E.ON, Netze BW/EnBW, Bayernwerk/E.ON, Stromnetz Berlin, SWM München, Hamburger Energienetze, e-netz Südhessen, E.DIS, Avacon, SH Netz, MITNETZ STROM, etc.) cover major areas; hundreds of municipal Stadtwerke cover the rest. Most publish interactive Störungskarten or lists rather than open bulk spatial feeds.

## Primary Authoritative Sources (spatial-first where possible)

### 1. stoerungsauskunft.de — **National aggregator (priority for broad coverage)**

- **Public page:** https://stoerungsauskunft.de/ (or https://www.stoerungsauskunft.de/)
- **Type:** Community portal operated by Westenergie Netzservice (E.ON group). Operators and users report/share outages for Strom, Gas, Wasser, Fernwärme, Straßenbeleuchtung.
- **Spatial:** List of current disruptions by location/PLZ; map view present. Many large operators (Bayernwerk, Westnetz, etc.) participate and push data automatically from their SCADA.
- **Operator API:** Authenticated (e.g. stage-api-operator.stoerungsauskunft.de/api/v1.0/ for posting). No confirmed public bulk unauthenticated GeoJSON/FeatureServer.
- **Notes:** Public site is scrapable for active incidents by PLZ. Practical primary national source. Geocode PLZ or locations for mapping.
- **Coverage:** Broad (participating operators).

### 2. Netze BW (EnBW group) — **Interactive real-time map**

- **Public map:** https://www.netze-bw.de/stoerungsmeldung
- **Type:** Interactive Störungskarte with PLZ search. Shows current outages in real-time (affected area, cause where known, progress, ETR).
- **Additional:** Free email notification service for Ortsteil-level alerts.
- **Geometry:** Approximate areas/points on map. Scraping of map or page required.
- **Coverage:** Large parts of Baden-Württemberg (outside major cities with own Stadtwerke).

### 3. Stromnetz Berlin — **Street-level lists + map**

- **Public page:** https://www.stromnetz.berlin/stoerungsmanagement (or /stoerung)
- **Type:** Lists current medium-voltage outages with affected streets, estimated restoration time. Interactive map referenced.
- **Supplementary:** Automated X account @Stromstoerung (posts affected districts/streets + ETR + link to map).
- **Geometry:** Street lists (geocodable) or map polygons/points.
- **Coverage:** Berlin. Open data portal exists for grid assets (not live outages).

### 4. SWM Infrastruktur (Stadtwerke München) — **Störungsauskunft map**

- **Public pages:** https://www.swm-infrastruktur.de/online-services/stoerungsauskunft and https://stoerungen.apps.swm.de/
- **Type:** Map of approximate affected areas (current / planned / ended). OSM basemap. Notes that areas are approximate especially for unplanned.
- **Geometry:** Approximate polygons or points. Scraping required.
- **Coverage:** München and limited surrounding municipalities.

### 5. e-netz Südhessen — **Störungskarte + app**

- **Public:** https://www.e-netz-suedhessen.de/kontakt-service/stoerungen/versorgungsunterbrechungen (and related Störungskarte)
- **Type:** Information on current and planned interruptions (start, duration, affected area). e-netzTICKER app for alerts.
- **Geometry:** Area descriptions / map. Scraping.
- **Coverage:** Südhessen / Darmstadt region.

### 6. Hamburger Energienetze — **MS outage list**

- **Public page:** https://www.hamburger-energienetze.de/stoerung-melden
- **Type:** Lists current medium-voltage outages with affected Stadtgebiet and estimated duration. "Keine Störungen!" when clear.
- **Supplementary:** Automated X @StromausfallHH.
- **Geometry:** District/area level. Scraping.
- **Coverage:** Hamburg.

### 7. Other major DSOs (Westnetz, Bayernwerk, E.DIS, Avacon, SH Netz, MITNETZ STROM, etc.)

- Primarily participate in stoerungsauskunft.de and/or maintain own hotlines + limited public maps/lists.
- Bayernwerk: Explicitly joined stoerungsauskunft.de; mentions interactive Störungskarte in technical docs.
- Westnetz: Large coverage (NRW, Niedersachsen, Rheinland-Pfalz parts); mainly hotline + aggregator.
- **Status:** Interactive maps or lists where present; scraping or aggregator preferred. No confirmed public FeatureServers.

## Secondary / Aggregator Sources (use only as fallback)

- powercut.io: Explicitly excluded. Currently only reads public maps of SWM Infrastruktur and e-netz Südhessen.
- User-report sites (geoblackout, energiemarie, etc.): Not authoritative.

## Official / Regulator (non-live)

- **Bundesnetzagentur (BNetzA):** Annual SAIDI / quality statistics. Historical Einzelstörungsdaten (XLSX). New interactive GIS map of Versorgungsqualität 2024 (reliability averages, digitalization indices by DSO area — not live outages): https://www.bundesnetzagentur.de/gbk-aktuell or related.
- **SMARD.de:** Transmission / market data (generation, load, prices). No distribution outage spatial.
- **TSOs (50Hertz, Amprion, TenneT, TransnetBW):** Planned/market-relevant outages sometimes published; not live distribution.

## Geometry & Schema Notes

- Most sources provide approximate points, area descriptions, or street lists rather than precise polygons.
- Typical fields: location (PLZ / municipality / streets / district), type (unplanned/planned), start time, estimated restoration, cause (where available), operator.
- Geocoding of PLZ (BKG GeoBasis or OSM) or streets required for mapping.
- No single national open FeatureServer covering all DSOs.

## ETL Wiring Checklist

**Always use official public sources only. No powercut.io. No pure user-report aggregators as primary.**

### stoerungsauskunft.de (national priority)
- [ ] Scrape public list / map page for active Strom outages (by PLZ/location)
- [ ] Parse location, status, times, operator if available
- [ ] Geocode PLZ or place names
- [ ] Poll every 5–15 minutes
- [ ] Normalize to standard outage GeoJSON

### Top DSO maps (parallel)
- [ ] Netze BW /stoerungsmeldung scraper
- [ ] Stromnetz Berlin /stoerungsmanagement (street lists + ETR)
- [ ] SWM Störungsauskunft / apps.swm.de
- [ ] e-netz Südhessen Versorgungsunterbrechungen
- [ ] Hamburger Energienetze /stoerung-melden
- [ ] Optional: Monitor @Stromstoerung and @StromausfallHH as supplementary signals

### General
- [ ] Exclude powercut.io completely
- [ ] Attribute operator + country (DE)
- [ ] Handle rate limits and page structure changes
- [ ] Test with live data
- [ ] Deploy after validation

## Coverage Gaps

- Hundreds of small Stadtwerke rarely publish public maps or feeds.
- No confirmed public bulk GeoJSON or ArcGIS FeatureServer for any major German DSO live outages.
- Border areas between operators require careful attribution.
- Unplanned outages on maps are often approximate.

---

*Part of the DisasterDB / PowerOutageMap.live spatial-first catalog. Replaces any previous powercut.io dependency. Focus on authoritative operator maps and the national stoerungsauskunft.de aggregator for direct ETL via scraping + geocoding.*

Last updated: Dec 13, 2026.
