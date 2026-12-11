# powercut.io Schema Sample

**Endpoint**: `https://powercut.io/api/now.json`

**Example outage**:
```json
{
  "id": "gb-ukpn:INCD-25407-I",
  "source": "gb-ukpn",
  "country": "GB",
  "operator": "UK Power Networks",
  "kind": "unplanned",
  "lat": 51.55771,
  "lon": 0.44267,
  "area": "SS16 5",
  "customers": 4,
  "start": "2026-12-11T17:18:00.000Z",
  "etr": "2026-12-12T04:00:00.000Z",
  "cause": "A fault has occurred...",
  "place": "Basildon"
}
```

**Geometry**: Point (lat/lon fields)

**Fields**: All strings or numbers as shown. kind is "unplanned" or "planned".
