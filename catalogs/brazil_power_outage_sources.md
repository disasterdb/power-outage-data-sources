# Brazil Power Outage Sources

**Last updated:** 2026-12-13  
**Status:** Fragmented by concessionária. Subset of major distributors publish public interactive outage/monitoring maps. No single national open spatial API yet.  
**Note:** powercut.io is **not** used. We replace it with direct official sources only.

## Official Live / Near-Real-Time Spatial & Monitoring Sources

### CEMIG (Minas Gerais) — **Working WP-JSON (priority, live in ETL)**
- **Map**: https://www.cemig.com.br/mapa-de-fornecimento-de-energia/
- **Working endpoints** (empty POST, browser headers required):
  - `POST https://www.cemig.com.br/wp-json/api-form-mapa-fornecimento-detail/v1/send-form` — individual outage events (`numeroOcorrencia`, `municipio`, `bairro`, `qtdeUnidadesInterrompidas`, `tipo`, `status`, `causa`, `previsaoRetorno`, `data`)
  - `POST https://www.cemig.com.br/wp-json/api-form-mapa-fornecimento-summary/v1/send-form` — municipality counts & crews
  - `POST https://www.cemig.com.br/wp-json/api-form-mapa-fornecimento/v1/send-form` — municipality GeoJSON polygons
  - `POST https://www.cemig.com.br/wp-json/api-form-mapa-fornecimento-last-update/v1/send-form` — ISO timestamp
- **Note**: The older `...-markers/v1/send-form` endpoint currently returns HTTP 500 (PHP memory exhaustion). Detail is used instead.
- **Egress**: CEMIG WAF blocks many datacenter IPs. Requires a Brazil or neutral egress proxy (`WARP_PROXY_URL=socks5h://...`). Confirmed working via Privado WireGuard netns + local microsocks.
- **Coverage**: ~9.4M customers, 774 municipalities in Minas Gerais.
- **ETL status**: Live in `poweroutage_etl` as `br-mg-cemig` (CemigAdapter).

### Enel (São Paulo, Rio de Janeiro, Ceará)

Official municipality-level choropleth maps + tables. Leaflet maps with OpenStreetMap basemap. Updated frequently. No public API or GeoJSON endpoint identified — scrape HTML table + map layers.

| Concession | Official Map URL | Coverage | Data |
|------------|------------------|----------|------|
| Enel São Paulo | https://www.enel.com.br/pt-saopaulo/Informativos/mapa-falta-de-luz.html | Grande São Paulo / RMSP (24 municipalities) | Table: Município, Clientes Totais, Clientes Interrompidos, % Clientes Interrompidos. Bands: 0-5%, 5-15%, 15-30%, 30-50%, 50%+. Total concession ~8.8M clients. |
| Enel Rio de Janeiro | https://www.enel.com.br/pt/Informativos/mapa-falta-de-luz.html | RM Rio de Janeiro (Ampla) | Same table structure. Total ~2.7M clients. |
| Enel Ceará | https://www.enel.com.br/pt-ceara/Informativos/mapa-falta-de-luz.html | Full Ceará concession | Same municipality % map + table. |

Additional SP page: https://www.enel.com.br/pt-saopaulo/Informativos/ocorrencias-de-falta-de-luz.html (open occurrences by municipality).

**Scraping notes:** Tables are static HTML. Map loads dynamically. Polite polling aligned with 30-min regulatory cadence. Geometry is municipality-level; geocode or join to IBGE boundaries for polygons.

### CPFL Group (Paulista, Piratininga, Santa Cruz, RGE)
- **Monitoring**: https://www.cpfl.com.br/monitoramento-interrupcoes-fornecimento
- **Coverage**: Multiple São Paulo concessions + RGE (Rio Grande do Sul areas)
- **Features**: Map of % emergency interruptions by municipality (bands 0-5%, 5-15%, 15-30%, 30-50%, +50%); customer interrupted counts; duration bands (<1h to >48h); occurrence tables by município/bairro; teams in field; emergency vs programmed distinction
- **Geometry**: Municipality choropleth + tabular detail

### Equatorial CEEE (Rio Grande do Sul)
- **Map**: https://ceee.equatorialenergia.com.br/monitoramento-de-interrupcoes/
- **Features**: Interactive monitoring — consumers affected, interruption counts, teams in field, duration ranges, points/clusters by customer impact
- **Geometry**: Map with duration and customer-sized indicators

### Copel (Paraná) — **Next priority (clean JSON)**
- **Real-time desligamento**: Linked from https://www.copel.com/site/copel-distribuicao/interrupcao-em-situacao-de-emergencia/
  Interactive map: https://cdn.copel.com/aneel-informacoes/index.html
- **Data**: Consumers affected, total interruptions, teams in field, duration bands, map visualization
- Known public JSON under the aneel-informacoes CDN (occurrence points with lat/long + qtd_consumidores, contingency summary). Worth re-probing for stable endpoints.
- Also publishes emergency situation interruption reports (PDFs)

### ANEEL National Monitoring
- **Portal Reports Hub**: https://portalrelatorios.aneel.gov.br/hubDistribuicao
  Specific real-time dashboard: **Monitoramento das Interrupções do Fornecimento no Brasil**
  https://portalrelatorios.aneel.gov.br/hubDistribuicao/monitoramentoInterrupcoesFornecimentoBrasil
  Tracks interruptions in real time (national view).

- **RADAR system**: Announced August 2025. Full distributor adoption targeted by January 2026 (pilot with CPFL Santa Cruz).
  Distributors report interruptions and restoration estimates within 15 minutes.
  Public access via ANEEL Consumidor app or agency site. Provides consumer counts without power by region.
  Status as of mid-December 2026: Near or at full rollout window; national real-time source once fully operational.

### Other Official Channels (Reporting / Planned)
Most remaining major groups (Neoenergia/Coelba/Cosern/Elektro/Brasília, Energisa multi-state, Light, Celesc, EDP, Equatorial other states, Amazonas Energia/Âmbar, etc.) do **not** currently publish open public spatial outage maps. They offer:
- Phone (often 116 or dedicated 0800)
- Official apps / virtual agencies for reporting and status
- Planned outage announcements (websites, WhatsApp, notifications)
- Emergency situation reports (PDFs, per ANEEL requirements)

Official contact directory: ANEEL “Fale com a sua distribuidora”
https://www.gov.br/aneel/pt-br/canais_atendimento/fale-com-a-sua-distribuidora

## Historical / Open Data (ANEEL — Official)
- **Dados Abertos portal**: https://dadosabertos.aneel.gov.br/
  - Ocorrências Emergenciais nas Redes de Distribuição (monthly, from 2017; município / conjunto elétrico; CSV/Parquet)
  - Interrupções de Energia Elétrica nas Redes de Distribuição (detailed records)
- **BDGD** (Base de Dados Geográfica da Distribuidora): Annual geodatabases of network assets (poles, transformers, medium-voltage lines, etc.) per concessionária. Static infrastructure geometry, not live outages. Available via ANEEL; usable in QGIS.

## Geometry & Schema Summary (Official Sources)
- **Municipality choropleth / % interrupted**: Enel, CPFL, CEMIG (partial)
- **Points / post-level**: CEMIG (posts), Equatorial CEEE, Copel
- **Typical fields**: Municipality/bairro, total customers, customers interrupted / %, type (emergency/planned), duration ranges, teams in field, last update timestamp
- **Machine-readable**: Limited open public GeoJSON/FeatureServers from distributors. Maps are primarily interactive web UIs (scrapable). ANEEL provides bulk historical downloads and the emerging real-time dashboard/RADAR.
- **Working machine-readable**: CEMIG WP-JSON detail + summary + polygons (with egress proxy).

## Priorities for Official Coverage (PowerOutageMap.live)
1. CEMIG (Minas Gerais) — **done** (detail endpoint + proxy).
2. Copel (Paraná) — next clean JSON target.
3. Direct integration/scraping of Enel, CPFL, and Equatorial CEEE monitoring maps.
4. Monitor and extract from ANEEL real-time interruption dashboard + RADAR once fully public.
5. Use ANEEL historical open data for analysis and validation.
6. For remaining concessionárias: official reporting channels and planned-outage notices only until public maps or RADAR expand coverage.

---

*Part of the DisasterDB / PowerOutageMap.live spatial-first catalog. Replaces any previous powercut.io dependency. Official sources only.*
