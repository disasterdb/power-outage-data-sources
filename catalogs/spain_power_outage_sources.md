# Spain Power Outage Sources

**Last updated:** 2026-12-13  
**Status:** No national open spatial API or public GeoJSON / ArcGIS FeatureServer for distribution-level outages. Coverage requires scraping public interactive maps and operator pages.  
**Note:** powercut.io is **not** used. We replace it with direct sources.

Spain has ~300 electricity distributors. The five largest cover the vast majority of supply points:

- **e-distribución (Endesa group)**: ~12.7 million points. Main coverage: Andalucía, Cataluña, Aragón, Extremadura (parts), Baleares, Canarias, and limited areas elsewhere.
- **i-DE (Iberdrola group)**: Broad coverage including Madrid (parts), Comunidad Valenciana, País Vasco, Navarra, La Rioja, Castilla y León, Castilla-La Mancha (parts), etc.
- **UFD (Naturgy / Unión Fenosa Distribución)**: ~3.8–3.9 million points. Main coverage: Galicia, parts of Madrid, Castilla-La Mancha, Castilla y León.
- **E-Redes (EDP)**: Primarily Asturias + limited areas in other communities.
- **Viesgo Distribución (Repsol)**: Primarily Cantabria and parts of northern Castilla y León.

Smaller local distributors exist but rarely publish public spatial outage data.

## Primary Scrapable Sources (Operator Maps)

| Operator | Region (approx.) | URL | Type | Geometry / Notes |
|----------|------------------|-----|------|------------------|
| e-distribución | Andalucía, Cataluña, Aragón, Baleares, Canarias, etc. | https://www.edistribucion.com/es/averias.html | Interactive map | Approximate **points** over affected areas for unplanned faults + scheduled works. Shows customers affected and estimated restoration time when known. Locations are indicative only. |
| i-DE | Madrid, Valencia, País Vasco, Castilla, etc. | https://www.i-de.es/outages-scheduled-power-cuts/outages-map | Interactive map + search | Search by municipality or address. Clickable icons for incidents and scheduled works. Scheduled cuts often also published as province-level lists/PDFs. |
| UFD | Galicia, Madrid (parts), Castilla-La Mancha, etc. | https://www.ufd.es/ (Mapa de incidencias / Estado del servicio) | Interactive map | Active incidents (typically points or zone indicators). Finished incidents not shown. |
| E-Redes | Asturias (main) | https://www.eredesdistribucion.es/mapa-interactivo-de-la-red | Interactive map | Network status, incidents, and scheduled works. |
| Viesgo | Cantabria (main) | https://www.viesgodistribucion.com/ (mapa interactivo) | Interactive map | Color-coded status for faults / scheduled cuts. |

**Geometry notes:** All confirmed public maps use approximate **points** (or very coarse area indicators) rather than precise outage polygons. No open public polygon feeds comparable to BKW’s MultiPolygon coverage + transformer points were found. Customer counts and estimated restoration times are frequently available on click.

### e-distribución API (restricted)

- **Faults and planned outages API**: Available **only to commercializadoras (retailers/suppliers)**.
- Allows querying whether a specific CUPS is affected by an unplanned fault or scheduled cut, plus start time and estimated resolution.
- Access request: portal at https://e-api.edistribucion.com or email edistribucionweb@enel.com.
- **Not public** — unsuitable for direct ETL without retailer credentials.

No equivalent public open APIs were identified for i-DE, UFD, E-Redes, or Viesgo.

## Secondary / Aggregator Sources (use only as fallback)

These scrape the public operator maps above and/or collect user reports. Prefer direct operator scrapes.

- **sinluz.es**: Aggregates programmed cuts from i-DE (province lists), active faults/works from e-distribución and UFD public maps, plus moderated neighbor reports. Map + province pages.
- **luzmap.es**: Partial coverage, mainly e-distribución derived data + user-style reports.
- **micortedeluz.com**: User-report focused map by postal code.
- **geoblackout.com**: User-report maps (Endesa/Naturgy etc.).

## Official / Regulator (non-live)

- **CNMC / MITECO**: Annual zonal quality indices (TIEPI, NIEPI, etc.). Capacity access maps exist (not outage data).
- **Red Eléctrica (REE / e-sios)**: Transmission-level statistics (ENS, TIM). Useful for national events but not distribution spatial outages.
- No live spatial distribution outage open data portal identified.

## Integration Notes (ETL)

- **No confirmed public GeoJSON, ArcGIS FeatureServer, or open outage API** suitable for direct wiring (unlike BKW’s `api-outage.bkw.ch`).
- Recommended approach: custom scrapers targeting the interactive map pages of e-distribución, i-DE, UFD, and E-Redes. Reverse-engineer network calls if possible (points with lat/lon, customers, ETR, status).
- Geocode municipality / street strings where only names are returned.
- Prioritize the three largest (e-distribución, i-DE, UFD) for maximum coverage.
- Poll politely (respect rate limits; maps update roughly every few minutes).
- Service territories: use known CUPS prefixes or existing distributor maps for attribution where needed.
- Explicitly **exclude powercut.io**.

## Coverage Gaps

- Smaller local distributors (~300 total) rarely publish public maps or feeds.
- Border areas between distributors require careful attribution.
- No single national spatial feed exists.
- Scheduled cuts are better covered than unplanned faults for some operators (province lists vs real-time map points).

---

*Part of the DisasterDB / PowerOutageMap.live spatial-first catalog. Replaces any previous powercut.io dependency.*
