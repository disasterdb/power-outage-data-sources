# Spain Power Outage Sources

**Last updated:** 2026-12-13  
**Status:** Strong public spatial feeds identified for two major operators (e-distribución FeatureServer + E-Redes JSON). Other operators require map scraping.  
**Note:** powercut.io is **not** used. We replace it with direct official sources.

Spain has ~300 electricity distributors. The five largest cover the vast majority of supply points:

- **e-distribución (Endesa group)**: ~12.7 million points. Main coverage: Andalucía, Cataluña, Aragón, Extremadura (parts), Baleares, Canarias, and limited areas elsewhere.
- **i-DE (Iberdrola group)**: Broad coverage including Madrid (parts), Comunidad Valenciana, País Vasco, Navarra, La Rioja, Castilla y León, Castilla-La Mancha (parts), etc.
- **UFD (Naturgy / Unión Fenosa Distribución)**: ~3.8–3.9 million points. Main coverage: Galicia, parts of Madrid, Castilla-La Mancha, Castilla y León.
- **E-Redes (EDP)**: Primarily Asturias + limited areas in other communities.
- **Viesgo Distribución (Repsol)**: Primarily Cantabria and parts of northern Castilla y León.

Smaller local distributors exist but rarely publish public spatial outage data.

## Primary Scrapable / Machine-Readable Sources

### 1. e-distribución (Endesa) — **Public ArcGIS FeatureServer (clean, priority)**

- **Public map page:** https://www.edistribucion.com/es/averias.html  
  (embeds Instant App: https://dpa-portalgis.enel.com/portal/apps/instant/basic/index.html?appid=21f5d825ceeb48dba6ef6ee97f840168)
- **Public FeatureServer (no auth required):**  
  `https://dpa-portalgis.enel.com/server/rest/services/Hosted/ESP_Prod_power_cut_View/FeatureServer/0`
- **Query example (GeoJSON):**  
  `GET https://dpa-portalgis.enel.com/server/rest/services/Hosted/ESP_Prod_power_cut_View/FeatureServer/0/query?where=1%3D1&outFields=*&returnGeometry=true&f=geojson`
- **Geometry:** Point (esriGeometryPoint / GeoJSON Point). Approximate location over the affected area.
- **Key fields:**  
  `affected_client` (int), `municipality`, `interruption_date`, `reposition_date`, `update_time`,  
  `des_cause_es` / `des_cause_en` / `des_cause_ca` (e.g. “Avería”),  
  `service_des_es` / `service_des_en` (distinct values: “Avería BT” / “Avería MT”), `service_type` (“GB” for BT / “GM” for MT), `cod_cause`,  
  `territory` (CAT, AND, CAN, ARA, BAL, …), `note`, `cd_code`, `cft`, `latitude`, `longitude`.
- **Avería MT vs BT:** The feed explicitly distinguishes Medium Voltage (MT / Media Tensión, service_type=GM, “Unplanned Outage MT”) from Low Voltage (BT / Baja Tensión, service_type=GB). MT faults typically affect larger areas / more customers (hundreds possible) and are the classic distribution outages reported in news; BT are more localized. Both are returned by the same public FeatureServer query.  
- **Official source only:** Always poll this FeatureServer directly for Avería MT (and all e-distribución outages). No aggregators, no powercut.io, no secondary scrapes. Filter on `service_des_es='Avería MT'` or `service_type='GM'` if MT-only is required.
- **Coverage:** Territories observed include CAT (Catalonia), AND (Andalusia), CAN (Canaries), ARA, BAL. ~12.7M supply points overall.
- **Notes:** Locations are orientative (as stated on the public page). Service restored progressively. Max record count 1000; supports GeoJSON export. Suitable for direct ETL polling every 5–15 min.
- **Restricted API:** Official “Faults and planned outages API” exists only for commercializadoras (CUPS-level status). Request via https://e-api.edistribucion.com or edistribucionweb@enel.com. Not needed for the public FeatureServer.

### 2. E-Redes (EDP) — **Public JSON endpoints (clean)**

- **Public map page:** https://www.eredesdistribucion.es/mapa-interactivo-de-la-red
- **Live outages (points):**  
  `GET https://storage.googleapis.com/apdes-prd-interactivemap-resources/outages/eredes/latests/outages.json`  
  Fields: `id`, `affectedSupplyPoints`, `latitude`, `longitude`, `text` (municipality), `status` (e.g. “Finalizado”), `dateStart`, `dateEnd` (Unix ms).
- **Scheduled workorders (points):**  
  `GET https://storage.googleapis.com/apdes-prd-interactivemap-resources/workorders/eredes/latests/workorders.json`  
  Fields: `id`, `dateStart`, `dateEnd`, `affectedSupplyPoints`, `latitude`, `longitude`, `city`, `municipality`, `status`.
- **Coverage zones (polygons):**  
  `GET https://storage.googleapis.com/apdes-prd-interactivemap-resources/distribution/v2/eredes_zones.json`  
  Contains MultiPolygon-style zone coordinates (primarily Asturias).
- **Geometry:** Points for outages/workorders; polygons for service zones.
- **Coverage:** Primarily Asturias (and limited other areas). Suitable for direct ETL.
- **OpenData portal:** https://redes-spain.opendatasoft.com/ (consumption, EV charging, etc.; live outages are the GCS JSON above).

### 3. i-DE (Iberdrola)

- **Map:** https://www.i-de.es/outages-scheduled-power-cuts/outages-map (or /averias-cortes-luz/mapa-averias)
- **Type:** Interactive searchable map by municipality/address. Clickable icons for incidents and scheduled works.
- **Scheduled cuts:** Often published as province-level lists or downloadable PDFs (e.g. cortes-madrid-hoy).
- **Geometry:** Points/icons (approximate).
- **Coverage:** Broad (Madrid, Valencia, País Vasco, Castilla, etc.).
- **Notes:** Page can return 503 under load. No confirmed public FeatureServer or bulk JSON. Scraping or reverse-engineering map calls required.

### 4. UFD (Naturgy)

- **Map / Estado del servicio:** https://www.ufd.es/estado-del-servicio/ (or Mapa de incidencias from homepage)
- **Type:** Active incidents (finished incidents typically not shown).
- **Geometry:** Points or zone indicators.
- **Coverage:** Galicia, parts of Madrid, Castilla-La Mancha, Castilla y León. ~3.8M points.
- **Notes:** May return 403 to non-browser clients. Scraping of public map required. No confirmed open FeatureServer.

### 5. Viesgo Distribución (Repsol group)

- **Map:** Interactive network map (color-coded faults) on viesgodistribucion.com.
- **Coverage:** Primarily Cantabria and parts of northern Spain.
- **Geometry:** Points/status indicators. Scraping required.

## Secondary / Aggregator Sources (use only as fallback)

These scrape the public operator maps above and/or collect user reports. Prefer direct operator sources.

- **sinluz.es**: Aggregates programmed cuts from i-DE (province lists), active faults/works from e-distribución and UFD public maps, plus moderated neighbor reports.
- **luzmap.es**: Partial coverage, mainly e-distribución derived data.
- **micortedeluz.com**: User-report focused map by postal code.
- **geoblackout.com**: User-report maps.

## Official / Regulator (non-live)

- **CNMC / MITECO**: Annual zonal quality indices (TIEPI, NIEPI, etc.). Capacity access maps exist (not outage data).
- **Red Eléctrica (REE / e-sios)**: Transmission-level statistics (ENS, TIM). Useful for national events but not distribution spatial outages.
- No live spatial distribution outage open data portal identified.

## Geometry & Schema Notes

- **e-distribución**: Public FeatureServer → GeoJSON **points** with rich attributes (customers, dates, municipality, territory, cause, notes). Avería MT (GM) / Avería BT (GB).
- **E-Redes**: Public JSON **points** (outages + workorders) + zone **polygons**.
- **i-DE / UFD / Viesgo**: Interactive maps with approximate **points**. No confirmed public bulk GeoJSON or FeatureServer.
- Typical fields across sources: location (lat/lon or municipality), type (fault/scheduled), customers affected, start time, estimated restoration, operator, status.
- No single national open FeatureServer covering all distributors.

## ETL Wiring Checklist — Endesa (e-distribución) + E-Redes

**Always use official public sources only. No powercut.io. No aggregators.**

### e-distribución (Endesa) — FeatureServer

- [ ] Add source module / fetcher for ArcGIS FeatureServer
- [ ] Endpoint: `https://dpa-portalgis.enel.com/server/rest/services/Hosted/ESP_Prod_power_cut_View/FeatureServer/0/query?where=1=1&outFields=*&returnGeometry=true&f=geojson`
- [ ] Map fields:
  - operator = "e-distribución" / "Endesa"
  - geometry = Point
  - customers = `affected_client`
  - municipality = `municipality`
  - start = `interruption_date`
  - estimated_end = `reposition_date`
  - cause = `des_cause_es` / `service_des_es`
  - voltage_level = "MT" if `service_type="GM"` or `service_des_es` contains "MT", else "BT"
  - territory = `territory`
- [ ] Poll every 5–15 minutes
- [ ] Handle maxRecordCount (1000) and pagination if needed
- [ ] Normalize to standard outage GeoJSON schema
- [ ] Official source only — never fall back

### E-Redes (EDP) — GCS JSON

- [ ] Add source module for E-Redes outages
- [ ] Endpoint (live outages): `https://storage.googleapis.com/apdes-prd-interactivemap-resources/outages/eredes/latests/outages.json`
- [ ] Endpoint (workorders / scheduled): `https://storage.googleapis.com/apdes-prd-interactivemap-resources/workorders/eredes/latests/workorders.json`
- [ ] Optional zones: `https://storage.googleapis.com/apdes-prd-interactivemap-resources/distribution/v2/eredes_zones.json`
- [ ] Map fields:
  - operator = "E-Redes" / "EDP"
  - geometry = Point (lat/lon)
  - customers = `affectedSupplyPoints`
  - municipality = `text` / `municipality` / `city`
  - start = `dateStart` (Unix ms)
  - end = `dateEnd`
  - status = `status`
- [ ] Poll every 5–15 minutes
- [ ] Merge outages + workorders into unified stream
- [ ] Normalize to standard outage GeoJSON schema
- [ ] Official source only

### General

- [ ] Exclude powercut.io completely
- [ ] Add Spain country code / territory attribution
- [ ] Test with live data (MT and BT present)
- [ ] Deploy / ship after validation

## ETL Proposal (PowerOutageMap.live)

1. **e-distribución FeatureServer** (highest priority)  
   Poll the GeoJSON query above every 5–15 min.  
   Normalize to standard outage GeoJSON (operator=e-distribución, geometry=Point, customers=affected_client, voltage from service_type).

2. **E-Redes JSON**  
   Poll the two GCS endpoints (outages.json + workorders.json) + optionally zones for coverage context.  
   Direct point features with affectedSupplyPoints and timestamps.

3. **i-DE / UFD / Viesgo**  
   Custom scrapers or reverse-engineered map endpoints for remaining coverage (later).

4. Explicitly **exclude powercut.io** and treat aggregators as secondary only.

No authentication required for the two clean public feeds above. Rate-limit politely.

## Coverage Gaps

- Smaller local distributors (~300 total) rarely publish public maps or feeds.
- Border areas between distributors require careful attribution (CUPS prefix or territory field where available).
- No single national spatial feed exists.
- i-DE and UFD maps are interactive and may need more effort to extract bulk data than the two open endpoints above.

---

*Part of the DisasterDB / PowerOutageMap.live spatial-first catalog. Replaces any previous powercut.io dependency. Clean public FeatureServer (e-distribución) and JSON (E-Redes) documented for direct ETL wiring.*

Last updated: Dec 13, 2026 (FeatureServer and E-Redes JSON confirmed public and queryable; ETL checklist added).
