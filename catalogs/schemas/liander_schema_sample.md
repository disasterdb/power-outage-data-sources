# Liander ArcGIS Schema Sample

**Query**: `.../FeatureServer/0/query?where=1=1&outFields=*&f=geojson&outSR=4326`

**Example feature**:
```json
{
  "type": "Feature",
  "geometry": {
    "type": "MultiPolygon",
    "coordinates": [[[ [lon, lat], ... ]]]
  },
  "properties": {
    "STORING_NUMMER": "3279400",
    "STORING_STATUS": "opgelost",
    "STORING_TYPE": "storing",
    "STORING_GETROFFEN_KLANTEN": "< 100",
    "STORING_GETROFFEN_POSTCODES": "6815DC;6815;...",
    "STORING_OORZAAK": "Spontane storing",
    "STORING_COMPONENT": "Elektriciteitshuisje",
    "STORING_DATUM_GEMELD": "..."
  }
}
```

**Geometry**: MultiPolygon (or Polygon)

**Key field types**: strings for status, cause, postcodes, component; dates for timestamps.
