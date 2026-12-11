# Detailed Spatial Power Outage Sources Catalog

**Purpose**: Concrete, handoff-ready documentation with actual API endpoints, query examples, geometry types, key fields, and licensing. Spatial-first prioritization.

## 1. UK Power Networks (UKPN) - OpenDataSoft Live Faults

- **Endpoint**: `https://ukpowernetworks.opendatasoft.com/api/explore/v2.1/catalog/datasets/ukpn-live-faults/records`
- **Query example**: `?limit=100&where=powercuttype='Unplanned'`
- **Format**: JSON / GeoJSON export available
- **Geometry**: Point (`geopoint` field: lat/lon)
- **License**: CC BY 4.0
- **Refresh**: ~15 minutes
- **Key fields**:
  - `incidentreference` (string)
  - `powercuttype` (Planned / Unplanned)
  - `nocustomeraffected` (int)
  - `postcodesaffected` (string)
  - `geopoint` (geo_point_2d)
  - `estimatedrestorationdate` (datetime)
  - `creationdatetime` (datetime)
  - `operatingzone` (string)

## 2. SSEN Power Track Real Time Outage API

- **Portal**: https://data.ssen.co.uk/@ssen-distribution/realtime_outage_dataset
- **API base**: https://external.distribution.prd.ssen.co.uk/opendataportal-prd/v4/api
- **Geometry**: Point (lat/lon)
- **License**: CC BY 4.0
- **Key fields**: fault reference, type, latitude/longitude, estimated restoration time, affected postcodes
- **Access**: Public, anonymous

## 3. Liander (Netherlands) - ArcGIS FeatureServer

- **Endpoint**: `https://services6.arcgis.com/.../Liander/FeatureServer/0/query` (use actual service URL from previous probes)
- **Query example**: `?where=1=1&outFields=*&f=geojson&outSR=4326`
- **Geometry**: MultiPolygon / Polygon
- **Key fields**: STORING_NUMMER, STORING_STATUS, customers affected, start/end times
- **Access**: Public

## 4. ESB Networks (Ireland) FeatureServer

- **Endpoint**: `https://services2.arcgis.com/WRtfelnPg3R7bCEW/ArcGIS/rest/services/ESB_Outages/FeatureServer/0/query`
- **Query example**: `?where=1=1&outFields=*&f=geojson&outSR=4326`
- **Geometry**: Point
- **Key fields**: Fault_line, Customers, Restore (epoch), Status
- **Access**: Public

## 5. Australian Sources (ArcGIS / GeoJSON)

### Powercor / CitiPower / United Energy
- ArcGIS FeatureServer layers for outages
- Geometry: Point / Polygon
- Public query with `f=geojson`

### Western Power
- Public ArcGIS FeatureServer for outage areas
- Geometry: Polygon

### Energex / Ergon (Energy Queensland)
- GeoJSON GeometryCollection feeds
- Public

## 6. powercut.io Aggregator

- **Endpoint**: `https://powercut.io/api/now.json`
- **Geometry**: Point (lat/lon per outage)
- **Coverage**: ~100+ sources across 30+ countries
- **Notes**: Non-profit aggregator of public operator feeds. Best single Point feed for many European DSOs without independent open APIs. Includes source metadata and licensing notes.
- **Key fields**: source, lat, lon, customers, start, etr, cause

## 7. Poland Monitor OSD

- Public API returning Points
- Multi-DSO coverage
- Geometry: Point

## Notes
- All listed endpoints are public (no auth required for the primary query surfaces).
- Prefer `f=geojson` or native GeoJSON exports for spatial extraction.
- Join to admin boundaries possible via postcode / locality fields where polygons are not native.
- Full country catalogs and live sample responses can be expanded in sub-files.

**Last updated**: 2026-12-11
