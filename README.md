# Power Outage Data Sources — Spatial-First Catalog

**Comprehensive handoff document** with concrete API endpoints, schemas, geometry types, field lists, and query examples.

## Top Spatial Sources (ready for extraction)

### 1. UK Power Networks — Live Faults
- **Endpoint**: `https://ukpowernetworks.opendatasoft.com/api/explore/v2.1/catalog/datasets/ukpn-live-faults/records`
- **Geometry**: Point (`geopoint`: {lon, lat})
- **License**: CC BY 4.0
- **Refresh**: ~15 min
- **Key fields**: incidentreference, powercuttype, nocustomeraffected, postcodesaffected, estimatedrestorationdate, geopoint, statusid, operatingzone

### 2. Liander (Netherlands) — ArcGIS FeatureServer
- **Endpoint**: `https://services1.arcgis.com/v6W5HAVrpgSg3vts/ArcGIS/rest/services/IStoringen_Productie_V7/FeatureServer/0/query?where=1=1&outFields=*&f=geojson&outSR=4326`
- **Geometry**: MultiPolygon / Polygon
- **Access**: Public, no auth
- **Key fields**: STORING_NUMMER, STORING_STATUS, STORING_GETROFFEN_KLANTEN, STORING_GETROFFEN_POSTCODES, STORING_OORZAAK, STORING_COMPONENT, dates

### 3. ESB Networks (Ireland)
- **Endpoint**: `https://services2.arcgis.com/WRtfelnPg3R7bCEW/ArcGIS/rest/services/ESB_Outages/FeatureServer/0/query?where=1=1&outFields=*&f=geojson&outSR=4326`
- **Geometry**: Point
- **Key fields**: Fault_line, Customers, Restore, Status

### 4. SSEN Power Track (UK)
- Public near-real-time JSON with lat/lon, postcodes, ETR
- License: CC BY 4.0

### 5. powercut.io Aggregator
- **Endpoint**: `https://powercut.io/api/now.json`
- **Geometry**: Point (lat/lon)
- Aggregates ~50 operators. Fields: id, source, country, operator, kind, lat, lon, area, customers, start, etr, cause

### 6. Australian sources
- Energex/Ergon static GeoJSON (GeometryCollection: Point + Polygon)
- Western Power, Powercor, Endeavour ArcGIS FeatureServers

See detailed files in `catalogs/` and `notes/` for full field lists, samples, and query parameters.
