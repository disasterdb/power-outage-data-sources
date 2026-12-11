# ESB Networks Schema Sample

**Query**: `.../ESB_Outages/FeatureServer/0/query?where=1=1&outFields=*&f=geojson&outSR=4326`

**Example**:
```json
{
  "type": "Feature",
  "geometry": {
    "type": "Point",
    "coordinates": [lon, lat]
  },
  "properties": {
    "Fault_line": "Bundoran",
    "Customers": 48,
    "Restore": 1738368000000,
    "Status": "R",
    "OBJECTID": 1
  }
}
```

**Geometry**: Point

**Fields**: Fault_line (string), Customers (int), Restore (epoch ms), Status (string)
