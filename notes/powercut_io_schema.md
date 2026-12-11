# powercut.io /api/now.json Schema

**Endpoint**: `https://powercut.io/api/now.json`

**Structure**:
```json
{
  "generatedAt": "ISO8601",
  "sources": [ { "id", "name", "country", "licence", ... } ],
  "outages": [ { ... } ]
}
```

**Outage object**:
- id, source, country, operator
- kind: "unplanned" | "planned"
- lat, lon (Point)
- area, customers, start, etr, cause, place

Public aggregator. Excellent for multi-country Points.
