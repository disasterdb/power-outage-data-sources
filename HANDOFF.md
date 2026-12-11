# Power Outage Data Sources — Spatial-First Handoff
**DisasterDB / FireMap.live**  
**Last updated**: December 11, 2026

This is the consolidated handoff document. All high-value public spatial outage feeds outside the US and Canada are listed below with concrete endpoints, geometry types, key schema fields, and access notes.

---

## Priority Ranking (Low-Hanging Fruit First)

| Rank | Source | Geometry | Access | Why High Priority |
|------|--------|----------|--------|-------------------|
| 1 | Energex / Ergon (Australia) | Point + Polygon | Public GeoJSON | Native geometry, rich fields |
| 2 | Western Power / Powercor (Australia) | Polygon / Point | Public ArcGIS | FeatureServer, GeoJSON support |
| 3 | UK Power Networks | Point | Public OpenDataSoft, CC BY 4.0 | Clean API, geopoint, frequent refresh |
| 4 | SSEN Power Track (UK) | Point | Public, CC BY 4.0 | Real-time lat/lon |
| 5 | Liander (Netherlands) | MultiPolygon | Public ArcGIS | True area polygons |
| 6 | ESB Networks (Ireland) | Point | Public ArcGIS | Clean Point feed |
| 7 | Monitor OSD Polska | Point / MultiPoint | Public JSON API | Multi-DSO aggregator |
| 8 | powercut.io | Point | Public JSON | Multi-country aggregator |
| 9 | Powerco / Electra (New Zealand) | Point | Public ArcGIS | NZ coverage |

---

## 1. Australia — Energex / Ergon

**Endpoint**: `https://www.energex.com.au/static/Enterprise/NetworkOutages/outages.geojson`  
**Geometry**: GeometryCollection (Point + Polygon)  
**Refresh**: ~5–15 min  

**Key fields**: EVENT_ID, TYPE, CUSTOMERS_AFFECTED, REASON, STATUS, START, EST_FIX_TIME, STREETS, SUBURBS

---

## 2. Australia — Western Power

**FeatureServer**: `https://services.arcgis.com/6t1f4tM0w2eL1x9F/ArcGIS/rest/services/Western_Power_Outages/FeatureServer/0`  
**Geometry**: Polygon  
**Query example**:
```
.../query?where=1=1&outFields=*&f=geojson&outSR=4326&resultRecordCount=5
```

---

## 3. United Kingdom — UK Power Networks

**Endpoint**: `https://ukpowernetworks.opendatasoft.com/api/explore/v2.1/catalog/datasets/ukpn-live-faults/records`  
**Geometry**: Point (`geopoint` object)  
**License**: CC BY 4.0  
**Refresh**: ~15 min  

**Schema**:
- `incidentreference` (string)
- `powercuttype` (Planned / Unplanned)
- `nocustomeraffected` (integer)
- `geopoint` → `{lon, lat}`
- `estimatedrestorationdate` (ISO datetime)
- `postcodesaffected` (string)
- `operatingzone` (string)

**Sample**:
```json
{
  "incidentreference": "INCD-25407-I",
  "powercuttype": "Unplanned",
  "nocustomeraffected": 4,
  "geopoint": {"lon": 0.44267, "lat": 51.55771},
  "estimatedrestorationdate": "2026-12-12T04:00:00",
  "postcodesaffected": "SS16 5"
}
```

---

## 4. United Kingdom — SSEN Power Track

**Endpoint**: `https://data.ssen.co.uk/@ssen-distribution/realtime_outage_dataset`  
**Geometry**: Point (latitude / longitude)  
**License**: CC BY 4.0  

---

## 5. Ireland — ESB Networks

**FeatureServer**: `https://services2.arcgis.com/WRtfelnPg3R7bCEW/ArcGIS/rest/services/ESB_Outages/FeatureServer/0`  
**Geometry**: Point  
**Query example**:
```
.../query?where=1=1&outFields=*&f=geojson&outSR=4326&resultRecordCount=3
```

**Schema**:
- `Fault_line` (string)
- `Customers` (integer)
- `Restore` (epoch milliseconds)
- `Status` (string)
- `OBJECTID` (integer)

**Sample properties**:
```json
{
  "Fault_line": "Bundoran",
  "Customers": 48,
  "Restore": 1738368000000,
  "Status": "R"
}
```

---

## 6. Netherlands — Liander

**FeatureServer**: `https://services1.arcgis.com/v6W5HAVrpgSg3vts/ArcGIS/rest/services/IStoringen_Productie_V7/FeatureServer/0`  
**Geometry**: MultiPolygon / Polygon  
**Query example**:
```
.../query?where=1=1&outFields=*&f=geojson&outSR=4326&resultRecordCount=2
```

**Schema**:
- `STORING_NUMMER` (integer)
- `STORING_TYPE` (string)
- `STORING_STATUS` (string)
- `STORING_GETROFFEN_KLANTEN` (string)
- `STORING_GETROFFEN_POSTCODES` (string)
- `STORING_OORZAAK` (string)
- `STORING_COMPONENT` (string)

---

## 7. Poland — Monitor OSD

**Endpoints**:
- `https://monitor-osd.bieda.it/api/v1/map`
- `https://monitor-osd.bieda.it/api/v1/events?limit=10`

**Geometry**: Points (coordinates arrays) + geometry_ref (MultiPoint / Polygon)  
**Coverage**: PGE, TAURON, ENERGA, ENEA, Stoen  

**Key fields**: event_id, type, operator, start_at, stop_at, description, city, geometry_ref, object_latitude, object_longitude

---

## 8. powercut.io Aggregator

**Endpoint**: `https://powercut.io/api/now.json`  
**Geometry**: Point (`lat`, `lon`)  
**Access**: Public, no authentication  
**Refresh**: ~10 min  

**Schema**:
- `id`, `source`, `country`, `operator`
- `kind` (unplanned / planned)
- `lat`, `lon`
- `area`, `place`, `customers`
- `start`, `etr`, `cause`

**Sample**:
```json
{
  "id": "gb-ukpn:INCD-25407-I",
  "source": "gb-ukpn",
  "country": "GB",
  "operator": "UK Power Networks",
  "kind": "unplanned",
  "lat": 51.55771,
  "lon": 0.44267,
  "customers": 4,
  "start": "2026-12-11T17:18:00.000Z",
  "etr": "2026-12-12T04:00:00.000Z"
}
```

---

## 9. New Zealand — Powerco & Electra

**Powerco**: ArcGIS FeatureServer — Point (centroids)  
**Fields**: distributor_event_number, feeder, interruption_reason, planned_outage, start/restore dates, town/suburb, crew_status  

**Electra**:  
`https://services1.arcgis.com/VuN78wcRdq1Oj69W/ArcGIS/rest/services/Electra_PowerOutages/FeatureServer`  
Spatial reference: EPSG:2193

---

## Notes

- All endpoints listed above were probed during research.
- US and Canada are excluded (covered on a parallel system).
- powercut.io aggregates many additional European and international operators into a single Point feed.
- Verify live status and licensing before production use.
- Individual country catalogs and schema samples are available in the `catalogs/` and `notes/` folders.

**Ready for hand-off.**
