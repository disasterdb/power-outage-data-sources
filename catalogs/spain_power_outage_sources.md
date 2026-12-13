# Spain Power Outage Sources

**Last updated:** 2026-12-13  
**Status:** Clean public official spatial feeds confirmed for e-distribución (Endesa) and E-Redes. Direct ETL possible. powercut.io fully excluded.  
**Note:** Always poll official public endpoints every cycle. No aggregators.

Spain has ~300 electricity distributors. The five largest cover the vast majority of supply points:

- **e-distribución (Endesa group)**: ~12.7 million points. Main coverage: Andalucía, Cataluña, Aragón, Extremadura (parts), Baleares, Canarias, and limited areas elsewhere.
- **i-DE (Iberdrola group)**: Broad coverage including Madrid (parts), Comunidad Valenciana, País Vasco, Navarra, La Rioja, Castilla y León, Castilla-La Mancha (parts), etc.
- **UFD (Naturgy / Unión Fenosa Distribución)**: ~3.8–3.9 million points. Main coverage: Galicia, parts of Madrid, Castilla-La Mancha, Castilla y León.
- **E-Redes (EDP)**: Primarily Asturias + limited areas in other communities.
- **Viesgo Distribución (Repsol)**: Primarily Cantabria and parts of northern Castilla y León.

Smaller local distributors exist but rarely publish public spatial outage data.

## Primary Official Spatial Sources (Direct ETL)

### e-distribución (Endesa) — Public ArcGIS FeatureServer
- **Endpoint:** `https://dpa-portalgis.enel.com/server/rest/services/Hosted/ESP_Prod_power_cut_View/FeatureServer/0`
- **Query example (GeoJSON):** `https://dpa-portalgis.enel.com/server/rest/services/Hosted/ESP_Prod_power_cut_View/FeatureServer/0/query?where=1%3D1&outFields=*&returnGeometry=true&f=geojson`
- **Geometry:** Point (approximate locations over affected areas)
- **Key fields:**
  - `service_des_es`: `"Avería MT"` (Medium Voltage) or `"Avería BT"` (Low Voltage)
  - `service_type`: `"GM"` (MT) or `"GB"` (BT)
  - `service_des_en`: `"Unplanned Outage MT"` / `"Unplanned Outage BT"`
  - `affected_client`, `municipality`, `interruption_date`, `reposition_date`, `des_cause_es`/`en`/`ca`, `territory`, `cft`, `cd_code`, `note`, lat/lon
- **Notes:** Public, no auth. Includes both Avería MT and Avería BT. Filter on `service_type='GM'` or `service_des_es='Avería MT'` for medium voltage only. Updates frequently. Official source — poll every cycle.
- **Map page:** https://www.edistribucion.com/es/averias.html (embeds the Instant App)

### E-Redes (EDP) — Public GCS JSON
- **Outages (points):** `https://storage.googleapis.com/apdes-prd-interactivemap-resources/outages/eredes/latests/outages.json`
- **Workorders:** `https://storage.googleapis.com/apdes-prd-interactivemap-resources/outages/eredes/latests/workorders.json`
- **Zones (polygons):** `https://storage.googleapis.com/apdes-prd-interactivemap-resources/outages/eredes/latests/eredes_zones.json`
- **Geometry:** Points (lat/lon) + polygon zones for coverage/affected areas
- **Key fields (outages):** lat, lon, affectedSupplyPoints, status, dates, municipality, etc.
- **Notes:** Clean public JSON, no auth. Official source — poll every cycle. Includes both outage points and zone polygons.
- **Map page:** https://www.eredesdistribucion.es/mapa-interactivo-de-la-red

## Other Operator Maps (scrape if needed)

| Operator | Region (approx.) | URL | Type | Geometry / Notes |
|----------|------------------|-----|------|------------------|
| i-DE | Madrid, Valencia, País Vasco, Castilla, etc. | https://www.i-de.es/outages-scheduled-power-cuts/outages-map | Interactive map + search | Search by municipality or address. Clickable icons. Scheduled cuts often province lists. |
| UFD | Galicia, Madrid (parts), Castilla-La Mancha, etc. | https://www.ufd.es/ (Mapa de incidencias) | Interactive map | Active incidents (points or zones). |
| Viesgo | Cantabria (main) | https://www.viesgodistribucion.com/ (mapa interactivo) | Interactive map | Color-coded status. |

**Geometry notes:** Points are approximate. No open polygon feeds for these operators comparable to E-Redes zones or BKW.

### e-distribución private API (restricted — do not use for public ETL)
- **Faults and planned outages API**: Available **only to commercializadoras (retailers)**.
- Access via https://e-api.edistribucion.com or edistribucionweb@enel.com.
- **Not public** — we use the FeatureServer instead.

## Secondary / Aggregator Sources (never use — official only)

These are excluded. Prefer direct official feeds.

- sinluz.es, luzmap.es, micortedeluz.com, geoblackout.com: scrapers/user reports. **Do not use.**

## Official / Regulator (non-live)

- **CNMC / MITECO**: Annual zonal quality indices (TIEPI, NIEPI, etc.).
- **Red Eléctrica (REE / e-sios)**: Transmission-level statistics.
- No live national spatial distribution portal.

## ETL Wiring Checklist — Endesa & E-Redes (official sources only)

**Policy:** Poll these official public endpoints every cycle. No powercut.io, no aggregators, no secondary sources.

### Endesa / e-distribución (FeatureServer)
- [ ] Add adapter (reuse ArcGisAdapter pattern from poweroutage_etl if available)
- [ ] Endpoint: `https://dpa-portalgis.enel.com/server/rest/services/Hosted/ESP_Prod_power_cut_View/FeatureServer/0/query?where=1=1&outFields=*&returnGeometry=true&f=geojson`
- [ ] Map fields: `affected_client` → customers, `service_des_es`/`service_type` → type (Avería MT = GM, Avería BT = GB), dates, municipality, cause
- [ ] Optional filter: `service_type='GM'` for Avería MT only
- [ ] Register in source registry (id: `es-endesa` or `es-edistribucion`)
- [ ] Set poll interval (5–15 min)
- [ ] Output to standard outages schema (points)
- [ ] Test live GeoJSON response and field mapping

### E-Redes (GCS JSON)
- [ ] Add lightweight JSON adapter (or custom fetch)
- [ ] Endpoints:
  - Outages: `https://storage.googleapis.com/apdes-prd-interactivemap-resources/outages/eredes/latests/outages.json`
  - Workorders: `.../workorders.json`
  - Zones: `.../eredes_zones.json` (polygons)
- [ ] Map fields: lat/lon, affectedSupplyPoints → customers, status, dates
- [ ] Include zone polygons if useful for coverage
- [ ] Register in source registry (id: `es-eredes`)
- [ ] Set poll interval (5–15 min)
- [ ] Output to standard outages schema (points + optional polygons)
- [ ] Test live JSON and field mapping

### General
- [ ] Update international source registry / config
- [ ] Ensure systemd / deploy script includes both
- [ ] Verify output in `/opt/disasterdb_ETL/poweroutage/output/outages-latest.*`
- [ ] Confirm no powercut.io dependency anywhere
- [ ] Ship after both adapters green

## Integration Notes (ETL)

- **Confirmed clean public feeds** for direct wiring: e-distribución FeatureServer + E-Redes GCS JSON.
- Always official source, every poll.
- Poll politely (5–15 min).
- Service territories: use territory codes or CUPS prefixes for attribution.
- Explicitly **exclude powercut.io** and all aggregators.

## Coverage Gaps

- Smaller local distributors (~300 total) rarely publish public maps or feeds.
- i-DE and UFD still require map scraping (no clean public JSON/FeatureServer confirmed).
- Border areas between distributors require careful attribution.
- No single national spatial feed exists.

---

*Part of the DisasterDB / PowerOutageMap.live spatial-first catalog. Official sources only. Replaces any previous powercut.io dependency.*
