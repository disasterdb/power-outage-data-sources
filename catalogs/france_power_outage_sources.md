# France Power Outage Sources

**Last updated:** 2026-12-13  
**Status:** No national open spatial GeoJSON/FeatureServer for live distribution outages. Coverage requires scraping the public Enedis AJAX endpoint used by their own map + RTE EcoWatt API.  
**Note:** powercut.io is **not** used. We replace it with direct official sources.

## Primary Scrape Targets

### 1. Enedis Distribution Outages (~95% of mainland France)
- **Official page:** https://www.enedis.fr/panne-et-interruption (or result pages)
- **Undocumented AJAX endpoint** (used by Enedis own map; confirmed via Gladys integration and reverse-engineering):
  - `GET https://www.enedis.fr/panne-interruption-ajax`
  - Required query params: `insee={INSEE_code}&type=municipality&adresse={city}&CPVille={city postal}&name={city}&district=&city={city}`
  - Headers: `Accept: application/json`, polite User-Agent identifying the bot.
  - Example: `?insee=71270&type=municipality&adresse=Mâcon&CPVille=Mâcon%2071000&name=Mâcon&district=&city=Mâcon`
- **Response structure (200):**
  - `resultMegacache.listeCoupuresInfoReseau`: array of outages (streets/lieux, status/etatCoupure, restoration dateRealimentation, households nbFoyersCoupes, type incident/works, network BT/HTA, etc.)
  - `listeCrises` for exceptional events (storms)
  - `noCoupure: "true"` when empty
  - Commune polygon geometry often included
  - 400 with `errorServices: "true"` = commune not served by Enedis (local régie / ELD ~5%)
- **Spatial:** Street names + commune. Geocode via API Adresse / BAN (`https://api-adresse.data.gouv.fr/search/`) or use returned geometry / commune centroid fallback. Community projects (angristan/enedis) match to OSM ways for line geometry.
- **Update frequency:** Live on the public map; recommend 10-15 min polling for priority communes, slower full sweep.
- **Coverage:** ~95% of mainland France. Excludes local distribution companies (Strasbourg, Grenoble, Metz, etc.) and overseas territories.
- **Notes:** Undocumented (may change without notice). No cookies strictly required in community implementations. Rate-limit politely. No official bulk national endpoint.

### 2. RTE EcoWatt (Transmission / National Grid Stress Signal)
- **Official public API:** `GET https://digital.iservices.rte-france.com/open_api/ecowatt/v5/signals`
- **Auth:** OAuth2 client credentials (free account + application registration on https://data.rte-france.com).
- **Returns:** Signals for D to D+3: dvalue (1=green / 2=orange / 3=red), hourly hvalue (0-3), messages.
- **Rate limit:** ~1 call every 15 minutes.
- **Spatial:** National (or regional context). Useful as status layer / metadata, not customer outages.
- **Supplemental open data:** éCO2mix / ODRE for generation mix, consumption, CO₂ intensity, nuclear availability (no auth, hourly).

## Supporting Official Open Data (not live outages)
- **data.enedis.fr / opendata.enedis.fr:** Network cartography (HTA/BT lines, poles, substations — often GeoJSON or shapefiles, EPSG:2154), annual continuity indicators (Critère B, SAIDI-like), quality of supply.
- **data.gouv.fr / geo.api.gouv.fr:** INSEE commune codes, names, postcodes, population, centroids (for polling list and fallback geometry). Code Officiel Géographique (COG).
- **ODRE (opendata.reseaux-energies.fr):** Broader energy open data including RTE transparency.

## Community / Secondary Sources (not primary for ETL)
- **angristan/enedis** (https://github.com/angristan/enedis + live map enedis.stanislas.cloud): Street-level MapLibre map. Scrapes Enedis reports, geocodes streets, matches OSM geometry. Rate-limited public API.
- **Gladys Assistant integration** (William-De71/gladys-enedis-outages): Uses the same Enedis AJAX endpoint for home automation.
- **Coupure-Elec.fr:** Collaborative platform with map, city pages, and partner MCP/API.
- **GeoBlackout** (geoblackout.com/fr): Crowd-sourced user reports (points).
- Local régies (ELDs): Separate operator pages where they exist (not covered by Enedis AJAX).

## Integration Notes (ETL)
- Primary path: Batch poll Enedis AJAX by INSEE (priority large communes first; skip recently empty). Parse to GeoJSON Points (BAN-geocoded streets) or MultiLineStrings (optional OSM match). Include commune polygons as fallback.
- EcoWatt: Separate module with OAuth for national status.
- Output: Standard GeoJSON FeatureCollection compatible with PowerOutageMap.live (properties: operator="Enedis", country="FR", customers_affected, estimated_restoration, type, status, source="enedis.fr/panne-interruption-ajax", commune, street).
- User-Agent identifying PowerOutageMap.live / disasterdb bot. Cache geocodes and empty results. Back off on 429/5xx.
- Fits existing poweroutage_etl architecture (systemd service → local output → Bunny CDN).

## Coverage Gaps
- Local distribution companies (régies / ELDs, ~5%): Strasbourg, Grenoble, Metz, and others. Require separate scrapes if pages exist.
- Overseas territories and Corsica (not fully covered by mainland Enedis).
- No official national bulk open FeatureServer or GeoJSON for live customer outages.
- Street-level geometry requires geocoding or OSM matching (not always perfect).

---

*Part of the DisasterDB / PowerOutageMap.live spatial-first catalog. Replaces any previous powercut.io dependency. Research based on official public pages, Gladys integration reverse-engineering, and community scrapers.*