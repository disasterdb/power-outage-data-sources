# ESB Networks (Ireland) — Detailed Schema

**Endpoint**:
```
https://services2.arcgis.com/WRtfelnPg3R7bCEW/ArcGIS/rest/services/ESB_Outages/FeatureServer/0/query?where=1=1&outFields=*&f=geojson&outSR=4326
```

**Geometry**: Point

**Fields**:
- Fault_line (string)
- Customers (integer)
- Restore (date / epoch)
- Status (string: F / R)
- OBJECTID

Public, no auth. Clean and simple.
