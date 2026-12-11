# Liander (Netherlands) — ArcGIS FeatureServer (Detailed)

**Base endpoint**:
```
https://services1.arcgis.com/v6W5HAVrpgSg3vts/ArcGIS/rest/services/IStoringen_Productie_V7/FeatureServer/0
```

**GeoJSON query**:
```
/query?where=STORING_STATUS<>'opgelost'&outFields=*&returnGeometry=true&f=geojson&outSR=4326
```

**Geometry**: MultiPolygon / Polygon (WGS84 when requested)

**Access**: Public, no authentication. CC-BY.

### Key Fields
- STORING_NUMMER (string)
- STORING_STATUS (string)
- STORING_TYPE (string)
- STORING_GETROFFEN_KLANTEN (string, e.g. "< 100")
- STORING_GETROFFEN_POSTCODES (string)
- STORING_OORZAAK (string)
- STORING_COMPONENT (string)
- STORING_DATUM_GEMELD / SCHATTING / EIND (dates)

**Spatial-first**: Best polygon source in the catalog. Native area geometry.
