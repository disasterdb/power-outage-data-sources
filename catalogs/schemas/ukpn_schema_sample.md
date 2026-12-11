# UK Power Networks — Live Faults Schema Sample

**Endpoint**: `https://ukpowernetworks.opendatasoft.com/api/explore/v2.1/catalog/datasets/ukpn-live-faults/records`

**Example response structure** (simplified):
```json
{
  "results": [
    {
      "incidentreference": "INCD-25407-I",
      "powercuttype": "Unplanned",
      "nocustomeraffected": 4,
      "postcodesaffected": "SS16 5",
      "geopoint": {
        "lon": 0.44267,
        "lat": 51.55771
      },
      "estimatedrestorationdate": "2026-12-12T04:00:00+00:00",
      "creationdatetime": "2026-12-11T17:18:00+00:00",
      "statusid": 5,
      "operatingzone": "EASTERN",
      "mainmessage": "A fault has occurred..."
    }
  ]
}
```

**Geometry**: Point via `geopoint.lon` / `geopoint.lat`

**Field types**:
- incidentreference: string
- powercuttype: string (enum-like: Planned, Unplanned, Restored)
- nocustomeraffected: integer
- geopoint: object {lon: float, lat: float}
- estimatedrestorationdate / creationdatetime: ISO8601 datetime
- statusid: integer
