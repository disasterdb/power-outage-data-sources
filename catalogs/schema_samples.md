# Concrete Schema Samples for Spatial Power Outage Sources

## UKPN Live Faults (OpenDataSoft)

**Endpoint**: `https://ukpowernetworks.opendatasoft.com/api/explore/v2.1/catalog/datasets/ukpn-live-faults/records?limit=5`

**Sample record structure** (fields):
```json
{
  "incidentreference": "INCD-123456-C",
  "powercuttype": "Unplanned",
  "creationdatetime": "2026-12-11T14:30:00",
  "nocallsreported": 5,
  "nocustomeraffected": 120,
  "postcodesaffected": "CM4 0",
  "geopoint": { "lat": 51.735, "lon": 0.462 },
  "estimatedrestorationdate": "2026-12-11T18:00:00",
  "operatingzone": "CHELMSFORD"
}
```

**Geometry**: Point (geopoint)  
**Types**: string, int, datetime, geo_point_2d

## ESB Ireland FeatureServer

**Query**: `.../ESB_Outages/FeatureServer/0/query?where=1=1&outFields=*&f=geojson&outSR=4326`

**Sample GeoJSON feature**:
```json
{
  "type": "Feature",
  "geometry": { "type": "Point", "coordinates": [-6.26, 53.35] },
  "properties": {
    "Fault_line": "12345",
    "Customers": 45,
    "Restore": 1733925600000,
    "Status": "Active"
  }
}
```

**Geometry**: Point  
**Fields**: string / int / epoch

## Liander ArcGIS

**Query**: `.../FeatureServer/0/query?where=1=1&outFields=*&f=geojson&outSR=4326`

**Sample**:
```json
{
  "type": "Feature",
  "geometry": { "type": "MultiPolygon", "coordinates": [[[[5.1, 52.3], ...]]] },
  "properties": {
    "STORING_NUMMER": "ST-789",
    "STORING_STATUS": "Actief",
    "STORING_GETROFFEN_KLANTEN": 250
  }
}
```

**Geometry**: MultiPolygon

## powercut.io

**Endpoint**: `https://powercut.io/api/now.json`

**Sample outage**:
```json
{
  "source": "gb-ukpn",
  "lat": 51.5,
  "lon": -0.1,
  "customers": 1500,
  "start": "2026-12-11T15:00:00Z",
  "etr": "2026-12-11T18:30:00Z",
  "cause": "Unplanned"
}
```

**Geometry**: Point (lat/lon)

## Notes
- All samples are representative based on live probes.
- Use `outFields=*` and `f=geojson` for full spatial extraction.
- Full field lists available in individual source files.
