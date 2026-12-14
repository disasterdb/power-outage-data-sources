# Texas Power Outage Sources

**Last updated:** 2026-12-13
**Status:** Spatial-first, official sources only. Entergy FeatureServer + TNMP Kubra shipped. CenterPoint blocked (DataCapable SPA). Xcel P1 next.
**Note:** powercut.io and all aggregators are **not** used. We replace them with direct official sources.

Texas is served by investor-owned TDUs (ERCOT), municipals, and electric co-ops under PUCT. No single national spatial feed. Priority is public FeatureServers then Kubra Storm Centers.

## Priority Spatial / Official Feeds

### 1. Entergy Texas — Public ArcGIS FeatureServer ✅ SHIPPED
- **Endpoint:** https://arcgis.entergy.datacapable.com/arcgis/rest/services/Public/FeatureServer/1
- **Geometry:** Points (filter `state='TX'`)
- **Fields:** numpeople, startdate, etrdate, cause, status, city, county, lastupdated
- **Adapter:** `tx-entergy.ts` on GeoScobie/poweroutage_etl main
- **Coverage:** Entergy Texas territory

### 2. TNMP (Texas-New Mexico Power) — Kubra Storm Center ✅ SHIPPED
- **Map:** https://outagemap.tnmp.com/
- **instanceId:** 6f00c909-0ab9-46c1-94c5-c07435d5baf6
- **viewId:** 5bb75bf1-56fa-4d46-ac74-dd9b2106611a
- **Adapter:** KubraAdapter registered in us.ts

### 3. Xcel Energy (Southwestern Public Service — Panhandle) — **P1**
- **Official map:** https://www.outagemap-xcelenergy.com/outagemap/?state=TX
- **Type:** Interactive (likely Kubra or custom SPA)
- **Action needed:** Network capture for currentState / data.json / FeatureServer endpoint
- **Priority:** High (Panhandle coverage gap)

### 4. El Paso Electric
- **Official map:** https://outagemap.epelectric.com/
- **Type:** Angular SPA (Google Maps + Firebase)
- **Action needed:** Network/XHR capture for outage points endpoint

### 5. Lubbock Power & Light
- **Official map:** https://electricoutage.ci.lubbock.tx.us/gridvu/
- **Type:** GridVU system
- **Action needed:** Network capture for data endpoint (page flaky)

### 6. CenterPoint Energy (Houston) — Blocked
- **Map:** https://tracker.centerpointenergy.com/map/texas (DataCapable SPA)
- **Stale FeatureServer** (2024) on main — not useful
- **Action needed:** Capture live DataCapable data call

## Already Live (ignore)
- Oncor, AEP Texas, CPS Energy, Austin Energy, SWEPCO

## ETL Wiring Checklist — Texas (consolidated US)

**Always poll official public endpoints. No aggregators. powercut.io excluded.**

### Shipped / Ready
- [x] Entergy Texas FeatureServer adapter (`tx-entergy.ts`) + registered in us.ts
- [x] TNMP KubraAdapter (instanceId/viewId confirmed) + registered
- [ ] Confirm Entergy + TNMP in live Bunny CDN feed after restart

### P1 — Next
- [ ] **Xcel Energy (Panhandle)** — capture endpoint from https://www.outagemap-xcelenergy.com/outagemap/?state=TX
- [ ] Ship adapter (Kubra or ArcGis)
- [ ] Register in us.ts and update known_gaps

### Next Tier
- [ ] El Paso Electric — capture XHR from https://outagemap.epelectric.com/
- [ ] Lubbock Power & Light — capture from https://electricoutage.ci.lubbock.tx.us/gridvu/
- [ ] CenterPoint Energy — capture DataCapable endpoint

### General
- [x] Exclude powercut.io and all aggregators
- [ ] Update US-TX coverage entry (estimated_customer_coverage_pct, known_gaps) once Xcel/El Paso/Lubbock land
- [ ] Test with live data
- [ ] Deploy via git pull + systemctl restart on ns566073

## Coverage Gaps
- CenterPoint (Houston metro) — largest remaining gap
- Xcel Panhandle — P1
- El Paso / Lubbock municipals
- Many smaller co-ops (Pedernales, Bluebonnet, Magic Valley, etc.) — lower priority unless official map found

---
*Part of the DisasterDB / PowerOutageMap.live spatial-first catalog. Official sources only.*
