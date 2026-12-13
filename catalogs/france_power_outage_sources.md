# France Power Outage Sources

**Last updated:** 2026-12-13  
**Status:** No official open national GeoJSON / FeatureServer for live distribution outages.  
**Note:** powercut.io is **not** used. We replace it with direct official sources.

France’s distribution is primarily handled by **Enedis** (~95% of mainland France). Transmission is managed by **RTE**. A small number of local distribution companies (ELDs / régies) operate in specific cities (Strasbourg, Grenoble, Metz, etc.).

## Primary Official Sources

### 1. Enedis — Public Outage Map (AJAX endpoint)

- **Coverage:** ~95% of mainland France (Enedis territory).
- **Public page:** https://www.enedis.fr/panne-et-interruption / “Carte des coupures”
- **Endpoint (undocumented, used by Enedis own page):**
  ```
  GET https://www.enedis.fr/panne-interruption-ajax
      ?insee={INSEE}
      &type=municipality
      &adresse={commune}
      &CPVille={commune} {postcode}
      &name={commune}
      &district=
      &city={commune}
  ```
  - `name` and `city` are required (400 without them).
  - Example: `insee=71270` (Mâcon), `city=Mâcon`, `CPVille=Mâcon 71000`
- **Headers:** `Accept: application/json` + identifying `User-Agent` (e.g. `PowerOutageMap.live/disasterdb-bot`).
- **Response (200):**
  - `resultMegacache.listeCoupuresInfoReseau` — list of outages (streets/lieux, status, restoration estimate, `nbFoyers`, type BT/HTA, incident vs works).
  - `listeCrises` — exceptional events (storms, etc.).
  - `noCoupure: "true"` when empty.
  - Commune polygon (GeoJSON) often included.
  - Sometimes street geometry in Web Mercator.
- **Errors:**
  - 400 + `errorServices: "true"` → commune not served by Enedis (ELD / régie).
  - `errorMegacache: "true"` → service temporarily down.
- **Update frequency:** Live on the page. Community scrapers poll every 10–15 min.
- **Spatial:** Address/street labels by default. Geocode via API Adresse (BAN) or use returned geometry. Commune centroid as fallback.
- **Notes:** Undocumented endpoint (may change). Same source used by Gladys Assistant integration (`William-De71/gladys-enedis-outages`) and angristan/enedis street-level map. Polite rate limiting required.

### 2. RTE — EcoWatt (National Grid Stress Signal)

- **Official API:** `GET https://digital.iservices.rte-france.com/open_api/ecowatt/v5/signals`
- **Auth:** OAuth2 client credentials (free account + app registration on https://data.rte-france.com).
- **Rate limit:** ~1 call / 15 minutes.
- **Returns:** Signals for D to D+3: `dvalue` (1 green / 2 orange / 3 red), hourly `hvalue`, messages.
- **Use:** National system status layer (not customer outages).
- **Supplementary open data:** éCO2mix / ODRE for generation mix, consumption, CO₂ intensity, nuclear availability (no auth).

## Supporting Open Data (not live outages)

- **data.enedis.fr / opendata.enedis.fr:** Network assets (aerial/underground HTA/BT lines, poles, substations) as shapefile/GeoJSON. Annual continuity indicators (Critère B, SAIDI/SAIFI style).
- **geo.api.gouv.fr / INSEE COG:** Official commune list (INSEE codes, names, postcodes, population, centroids).
- **API Adresse / BAN:** Free street geocoding (`https://api-adresse.data.gouv.fr/search/`).

## Community & Aggregators (secondary only)

- **angristan/enedis** (https://github.com/angristan/enedis + live map enedis.stanislas.cloud): Street-level MapLibre map. Scrapes Enedis reports → geocodes → matches OSM geometry.
- **Gladys Assistant** (`William-De71/gladys-enedis-outages`): Same AJAX endpoint, commune + street level for home automation.
- **Coupure-Elec.fr:** Collaborative map + partner API.
- **GeoBlackout** (geoblackout.com/fr): User reports (points).

## Integration Notes (ETL)

- Primary path for PowerOutageMap.live: Enedis AJAX (priority large communes every 10–15 min + batched full sweep) + optional BAN geocoding + RTE EcoWatt national signal.
- Output: Standard GeoJSON FeatureCollection (points preferred; commune polygons as fallback).
- Identify bot in User-Agent. Back off on 429/5xx. Monitor for endpoint changes.
- ELDs (~5%) return 400 — skip or handle separately later.
- No official customer-level bulk open API exists.

## Coverage Gaps

- Local régies / ELDs (Strasbourg, Grenoble, Metz, some rural areas) and overseas territories are not covered by the Enedis endpoint.
- No single national open spatial FeatureServer for live outages.

---

*Part of the DisasterDB / PowerOutageMap.live spatial-first catalog. Replaces any previous powercut.io dependency.*
