# UK Power Networks — Live Faults (Detailed Schema)

**Endpoint**:
```
https://ukpowernetworks.opendatasoft.com/api/explore/v2.1/catalog/datasets/ukpn-live-faults/records
```

**Query example** (GeoJSON-friendly):
```
?limit=100&where=powercuttype="Unplanned"
```

**Geometry**: Point via `geopoint` object `{ "lon": float, "lat": float }`

**License**: CC BY 4.0

**Update frequency**: ~15 minutes

**Privacy**: Aggregates postcodes; omits ≤5 customers.

### Key Fields
| Field | Type | Description |
|-------|------|-------------|
| incidentreference | string | Unique ID |
| powercuttype | string | Planned / Unplanned / Restored |
| nocustomeraffected | int | Customers affected |
| postcodesaffected | string | Affected postcodes |
| geopoint | object | {lon, lat} |
| estimatedrestorationdate | datetime | ETR |
| creationdatetime | datetime | Start |
| statusid | int | Status code |
| operatingzone | string | Zone |
| mainmessage | string | Public message |

**Spatial-first**: Excellent native points. Ready for direct extraction.
