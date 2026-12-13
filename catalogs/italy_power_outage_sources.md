# Italy Power Outage Sources

**Last updated:** 2026-12-13  
**Status:** Clean public spatial feeds confirmed for e-distribuzione (Enel FeatureServer) and Edyna (ArcGIS MapServer). Other operators require map scraping.  
**Note:** powercut.io is **not** used. We replace it with direct official sources only.

Italy has one TSO (**Terna**) and ~125–150 DSOs. **e-distribuzione (Enel group)** covers ~83% of supply points (~31+ million). Other major DSOs: Areti (Rome), Unareti (Milan/Brescia), Ireti (Turin/Parma), Edyna (Alto Adige), Inrete, etc.

## Primary Scrapable / Machine-Readable Sources

### 1. e-distribuzione (Enel) — **Public ArcGIS FeatureServer (clean, priority, largest coverage)**

- **Public map page:** https://www.e-distribuzione.it/interruzione-corrente-primo.html (embeds/related to map)
- **Public FeatureServer (no auth required):**  
  `https://dpa-portalgis.enel.com/server/rest/services/Hosted/ITA_power_cut_map_layer_View/FeatureServer/0`
- **Query example (GeoJSON):**  
  `GET https://dpa-portalgis.enel.com/server/rest/services/Hosted/ITA_power_cut_map_layer_View/FeatureServer/0/query?where=1%3D1&outFields=*&returnGeometry=true&f=geojson`
- **Geometry:** Point (approximate locations).
- **Key fields:**  
  `num_cli_disalim` (customers affected), `causa_disalimentazione` (e.g. Guasto / Lavoro Programmato), `causa_interruzione` (LV / GM / GB etc.), `data_interruzione`, `data_prev_ripristino`, `provincia`, `comune`, latitude / longitude, and related attributes.
- **Coverage:** e-distribuzione territory (~83% of Italy). Live points confirmed.
- **Notes:** Same host pattern as Spanish e-distribución FeatureServer. Public, no auth. Suitable for direct ETL polling every 5–15 min. Always poll this official FeatureServer directly. No aggregators.
- **Related:** POD lookup and e-Notify on the public site for customer-specific checks.

### 2. Edyna (Alto Adige / South Tyrol) — **Public ArcGIS MapServer (clean)**

- **Public map page:** https://www.edyna.net/verifica-interruzioni/verifica-interruzioni.html (ArcGIS Web App Viewer)
- **Public MapServer:**  
  `https://portal.sir.edyna.net/server/rest/services/Mappe_Pubbliche/WEB_Servizi_Pubblici/MapServer`
- **Key layers:**
  - Layer 5: `int_guasto_in_corso` (points) — live faults. Fields include `id`, `feederid`, `nomelinea`, `titolo`, `causa` (Guasto), `iniziointerruzione`, `comune`, `clienti` (customers), `ripristino`, `x`/`y`, `lastupdate`.
  - Layer 16: `int_programmate in corso` (points) — scheduled. Fields include `datai`/`dataf`, `titolo`, `descrizione`, `nr`, `x`/`y`, etc.
- **Query example (GeoJSON on layer):**  
  `.../MapServer/5/query?where=1=1&outFields=*&returnGeometry=true&f=geojson`
- **Geometry:** Points.
- **Coverage:** Alto Adige.
- **Notes:** Public, supports GeoJSON. Live points confirmed. Direct ETL suitable. Poll every 10–15 min.

### 3. Areti (Acea, Rome / Formello)

- **Map:** https://areti.it/gestione-rete/interruzioni-di-energia-elettrica
- **Type:** Interactive searchable map by address/POD. Updates every 15 minutes.
- **Geometry:** Points/icons (approximate).
- **Coverage:** Rome and Formello.
- **Notes:** No confirmed public FeatureServer. Scraping or reverse-engineering map calls required.

### 4. Unareti (A2A, Milan / Brescia / etc.)

- **Map / Search:** https://www.unareti.it/it/servizi/elettricita/verifica-interruzioni
- **Type:** POD or address search (real-time status: regular / fault / planned).
- **Geometry:** Address-based.
- **Coverage:** Milan area, Brescia, Cremona, etc.
- **Notes:** Official. Bulk extraction requires reverse-engineering.

### 5. Ireti (Iren, Turin / Parma / etc.)

- **Map:** https://www.ireti.it/servizi/distribuzione-energia-elettrica/mappa-interruzioni-rete-elettrica.html
- **Type:** Interactive map for programmed works and widespread faults. Updates every 15 minutes.
- **Geometry:** Points.
- **Coverage:** Turin, Parma, Vercelli and surrounding.
- **Notes:** Scraping required. No confirmed open FeatureServer.

### 6. Other DSOs (Inrete, Deval, SET, V-Reti, etc.)

- Similar interactive maps or POD tools (e.g. Inrete: https://www.inretedistribuzione.it/energia-elettrica/interruzioni-di-energia-elettrica, updates ~15 min).
- Local coverage. Scraping path if needed later.

## Terna (TSO — Transmission)

- **Portal:** https://dati.terna.it/
- **Network unavailability:** Planned (and related) unavailability on transmission network/interconnections. Tabular, zone-based, weekly updates. https://dati.terna.it/trasmissione/indisponibilita-di-rete
- **Developer APIs:** Load, generation, Unavailability Productive Units (not spatial customer outages).
- **Use:** National context / major transmission events only.

## Official / Regulator (non-live)

- **ARERA:** Annual continuity indicators (TIQD, comparative duration/number by concentration). No live spatial portal.

## Geometry & Schema Notes

- **e-distribuzione**: Public FeatureServer → GeoJSON **points** with rich attributes (customers=`num_cli_disalim`, cause, dates, comune, provincia, lat/lon).
- **Edyna**: Public MapServer → GeoJSON **points** (faults + scheduled) with customers, causa, times, comune.
- **Others**: Interactive maps with approximate **points**. No confirmed public bulk GeoJSON or FeatureServer.
- Typical fields: location (lat/lon or comune), type (fault/scheduled), customers affected, start time, estimated restoration, operator.
- No single national open FeatureServer covering all distributors.

## ETL Wiring Checklist — e-distribuzione + Edyna

**Always use official public sources only. No powercut.io. No aggregators.**

### e-distribuzione (Enel) — FeatureServer

- [ ] Add source module / fetcher for ArcGIS FeatureServer
- [ ] Endpoint: `https://dpa-portalgis.enel.com/server/rest/services/Hosted/ITA_power_cut_map_layer_View/FeatureServer/0/query?where=1=1&outFields=*&returnGeometry=true&f=geojson`
- [ ] Map fields:
  - operator = "e-distribuzione" / "Enel"
  - geometry = Point
  - customers = `num_cli_disalim`
  - municipality = `comune`
  - province = `provincia`
  - start = `data_interruzione`
  - estimated_end = `data_prev_ripristino`
  - cause = `causa_disalimentazione` / `causa_interruzione`
- [ ] Poll every 5–15 minutes
- [ ] Handle maxRecordCount and pagination if needed
- [ ] Normalize to standard outage GeoJSON schema
- [ ] Official source only — never fall back

### Edyna — MapServer

- [ ] Add source module for Edyna MapServer
- [ ] Endpoint (faults): `https://portal.sir.edyna.net/server/rest/services/Mappe_Pubbliche/WEB_Servizi_Pubblici/MapServer/5/query?where=1=1&outFields=*&returnGeometry=true&f=geojson`
- [ ] Endpoint (scheduled): Layer 16 equivalent query
- [ ] Map fields:
  - operator = "Edyna"
  - geometry = Point (x/y or geometry)
  - customers = `clienti`
  - municipality = `comune`
  - start = `iniziointerruzione`
  - cause = `causa`
- [ ] Poll every 10–15 minutes
- [ ] Merge faults + scheduled into unified stream
- [ ] Normalize to standard outage GeoJSON schema
- [ ] Official source only

### Other DSOs (Areti, Unareti, Ireti, etc.)

- [ ] Custom scrapers or reverse-engineered map endpoints for remaining coverage (later priority).
- [ ] Same normalization and polite rate limits.

### General

- [ ] Exclude powercut.io completely
- [ ] Add Italy country code / operator attribution
- [ ] Test with live data
- [ ] Deploy / ship after validation

## ETL Proposal (PowerOutageMap.live)

1. **e-distribuzione FeatureServer** (highest priority)  
   Poll the GeoJSON query above every 5–15 min.  
   Normalize to standard outage GeoJSON (operator=e-distribuzione, geometry=Point, customers=num_cli_disalim).

2. **Edyna MapServer**  
   Poll fault and scheduled layers. Direct point features.

3. **Areti / Unareti / Ireti / others**  
   Custom scrapers or reverse-engineered map endpoints for remaining coverage (later).

4. Explicitly **exclude powercut.io** and treat aggregators as never-use.

No authentication required for the two clean public feeds above. Rate-limit politely.

## Coverage Gaps

- Smaller local distributors rarely publish public maps or feeds.
- Border areas between distributors require careful attribution.
- No single national spatial feed exists.
- Remaining major DSOs (Areti, Unareti, Ireti) need map extraction effort beyond the two open endpoints above.

---

*Part of the DisasterDB / PowerOutageMap.live spatial-first catalog. Replaces any previous powercut.io dependency. Clean public FeatureServer (e-distribuzione) and MapServer (Edyna) documented for direct ETL wiring.*

Last updated: Dec 13, 2026 (FeatureServer and Edyna MapServer confirmed public and queryable; ETL checklist added).
