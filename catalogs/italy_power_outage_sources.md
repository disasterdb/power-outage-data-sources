# Italy Power Outage Sources

**Last updated:** 2026-12-13 (verified live)  
**Status:** Clean public official spatial feeds confirmed for e-distribuzione (Enel) FeatureServer and Edyna MapServer layers. Direct ETL possible. powercut.io fully excluded.  
**Note:** Always poll official public endpoints every cycle. No aggregators. powercut.io is **not** used.

Italy has ~110–125 electricity distributors. The largest cover the vast majority of supply points (POD / punti di prelievo):

- **e-distribuzione (Enel group)**: ~83% of POD, most of Italy (~31 million customers). Dominant national distributor.
- **Areti (Acea)**: Rome + Formello (~4.5%).
- **Unareti (A2A)**: Milan, Brescia, Cremona, Rozzano (~3.3%).
- **Duereti (A2A)**: Municipalities around Milan + Val Trompia (~2.2%).
- **Ireti (Iren)**: Turin, Parma, Vercelli + nearby (~1.9%).
- **Edyna (Alperia)**: Alto Adige / South Tyrol (~0.6%).
- Others (V-Reti, SET Distribuzione, Inrete/Hera, Deval/CVA, AcegasApsAmga, etc.): Smaller regional or local coverage.

Transmission is managed by **Terna** (not distribution customer outages). Regulation by **ARERA**.

## Primary Official Spatial Sources (Direct ETL)

### e-distribuzione (Enel) — Public ArcGIS FeatureServer

- **Endpoint:** `https://dpa-portalgis.enel.com/server/rest/services/Hosted/ITA_power_cut_map_layer_View/FeatureServer/0`
- **Query example (GeoJSON):** `https://dpa-portalgis.enel.com/server/rest/services/Hosted/ITA_power_cut_map_layer_View/FeatureServer/0/query?where=1%3D1&outFields=*&returnGeometry=true&f=geojson`
- **Geometry:** Point (approximate locations over affected areas; lat/lon in WGS84)
- **Key fields:**
  - `num_cli_disalim`: Number of customers affected
  - `causa_disalimentazione`: `"Guasto"` (fault / unplanned) or `"Lavoro Programmato"` (planned works)
  - `causa_interruzione`: Voltage / type code (e.g. `"LV"`, `"GM"`, `"GB"`)
  - `data_interruzione`: Start date/time
  - `data_prev_ripristino`: Estimated restoration (or "In corso di definizione")
  - `dataultimoaggiornamento`: Last update timestamp
  - `provincia`, `comune` (ISTAT code), `regione`, `descrizione_territoriale` (locality), `cft`, `cod_cs`, `id_interruzione`, `note`, `latitudine`/`longitudine`
- **Notes:** Public, no auth. Same Enel portalgis domain as the Spanish e-distribución FeatureServer (`ESP_Prod_power_cut_View`). Updates frequently (observed ~minutes). Official source — poll every cycle. Verified live 2026-12-13 (144 features, majority Guasto). Map page embeds Instant App: https://www.e-distribuzione.it/interruzione-corrente-primo.html (appid=`c098d6f986844a36bd68e208efcca557`).
- **Map page:** https://www.e-distribuzione.it/interruzione-corrente-primo.html

### Edyna (Alto Adige) — Public ArcGIS MapServer layers

- **Portal:** https://portal.sir.edyna.net
- **MapServer:** `https://portal.sir.edyna.net/server/rest/services/Mappe_Pubbliche/WEB_Servizi_Pubblici/MapServer`
- **Live faults (points):** Layer 5 — `int_guasto_in_corso`
  - Fields include: id, feederid, nomelinea, titolo, causa, iniziointerruzione (date), comune, clienti (customers), ripristino, x/y, lastupdate
- **Planned (points):** Layer 16 — `int_programmate in corso`
  - Fields: datai/dataf, titolo, descrizione, nr, x/y, etc.
- **Geometry:** Points. Supports GeoJSON/JSON query (`/query?where=1=1&outFields=*&returnGeometry=true&f=geojson`).
- **Notes:** Public MapServer layers under Mappe_Pubbliche. Clean spatial feed for Alto Adige. Official source — poll every cycle. Map page: https://www.edyna.net/verifica-interruzioni/verifica-interruzioni.html (full-screen via portal.sir.edyna.net). Updates every ~15 min.
- **Map page:** https://www.edyna.net/verifica-interruzioni/verifica-interruzioni.html

## Other Operator Maps (scrape if needed)

| Operator | Region (approx.) | URL | Type | Geometry / Notes |
|----------|------------------|-----|------|------------------|
| Areti (Acea) | Rome + Formello | https://areti.it/gestione-rete/interruzioni-di-energia-elettrica or https://www.areti.it/assistenza/interruzioni-e-guasti-rete-elettrica | Interactive map + address/POD search | Updates every 15 min. Planned + faults. Customers + ETR on interaction. |
| Unareti (A2A) | Milan, Brescia, Cremona, etc. | https://www.unareti.it/it/servizi/elettricita/verifica-interruzioni | POD or address search | Real-time status (regular / fault / planned). WhatsApp/SMS/Telegram alerts also available. |
| Ireti (Iren) | Turin, Parma, Vercelli + nearby | https://www.ireti.it/servizi/distribuzione-energia-elettrica/mappa-interruzioni-rete-elettrica.html | Interactive map | Updates every 15 min. Customers + ETR. |
| Inrete (Hera) | Modena, Imola + Emilia-Romagna | https://www.inretedistribuzione.it/energia-elettrica/interruzioni-di-energia-elettrica | Interactive map by locality | Updates every 15 min. |
| Deval (CVA) | Valle d’Aosta | https://www.devalspa.it/mappa-interruzioni | Map of planned + faults | POD search also available. |
| SET Distribuzione | Trentino | — | Online info on disruptions / planned works | Limited public map details. |
| Others (V-Reti, AcegasApsAmga, Duereti, etc.) | Local | Various | Map or POD tools | Smaller coverage; scrape selectively if public maps exist. |

**Geometry notes:** Official maps are interactive (locality/address/POD). Customer counts and estimated restoration times are typically available. No additional national open polygon feeds identified comparable to some Swiss operators. Points from the two primary FeatureServer/MapServer feeds above are the priority.

### e-distribuzione private / restricted APIs (do not use for public ETL)

- Partner/retailer e-API exists for commercializadoras (similar to Spanish e-distribución). Not public. Use the FeatureServer instead.

## Secondary / Aggregator Sources (never use — official only)

These are excluded. Prefer direct official feeds. powercut.io is fully excluded.

- powercut.io, geoblackout.com, blackout-italia.com, Downdetector, luce-gas.it community maps, etc.: scrapers or user reports. **Do not use.**

## Terna (Transmission) & ARERA (Regulator)

- **Terna** (`dati.terna.it`, developer.terna.it): Transmission grid. Planned network unavailability (indisponibilità di rete), productive unit unavailability, load/generation metrics. Not distribution-level customer outages. Useful for system context only.
- **ARERA**: Annual continuity indicators (SAIDI/SAIFI-style, TIQD), quality of service reports, comparative data. Aggregated, non-spatial, non-live.

## ETL Priority for PowerOutageMap.live

1. **e-distribuzione FeatureServer** (`ITA_power_cut_map_layer_View`) → GeoJSON points. Filter on `causa_disalimentazione='Guasto'` for unplanned if desired. Poll every cycle.
2. **Edyna MapServer layers** (int_guasto_in_corso + planned) → points for Alto Adige.
3. Optional selective scrapes of major regional maps (Areti, Unareti, Ireti) if additional coverage is required and endpoints can be reverse-engineered politely.
4. No powercut.io or other third-party aggregators as primary or secondary source.
5. Terna data for optional transmission context layer only.

## Coverage Gaps

- No single national open FeatureServer covering all distributors.
- Smaller local DSOs rarely publish spatial outage data.
- Border attribution between DSOs.
- POD-only lookup tools require enumeration and do not provide bulk spatial feeds.
- Transmission (Terna) is separate from distribution customer outages.

---

*Part of the DisasterDB / PowerOutageMap.live spatial-first catalog. Official sources only. Replaces any previous powercut.io dependency.*

Last updated: Dec 13, 2026 (e-distribuzione FeatureServer and Edyna MapServer confirmed live; powercut fully excluded).
