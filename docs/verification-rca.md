# Verification RCA and remediation

**Baseline:** December 25, 2026, after the Tokyo historical-site correction (508 public points).

## What went wrong

The initial import optimized for coverage of a 702-row fan-map catalog. A Google Maps search result matching a name and locality was treated as a usable candidate. That is not equivalent to (a) proof the episode named or showed that place, (b) proof of the exact branch/property at filming time, or (c) independently supported coordinates. Many initial export rows retained source-map coordinates rather than current or episode-era property coordinates. Some autocomplete results were a namesake, wrong branch, nearby transport stop or newer business at a location. Closed and relocated venues require historical geolocation, not current search-result substitution.

Korea exposed the metadata failure: the official episode guide names Gwangjang Market, Jeongdaepo, Garak Market and Ggu Da Dak. All four were present in the public dataset, but only Ggu Da Dak initially had independent coordinate evidence. A filter based on that field severely understated the episode evidence. All four now have explicit episode and independent coordinate references, with market areas and a historical storefront labeled accurately.

## Measured impact (snapshot)

| Metric | Count |
|---|---:|
| Public points | 508 |
| Explicit episode evidence URL | 37 |
| Independent coordinate evidence URL | 34 |
| Both fields populated | 33 |
| Original source rows represented in export | 490 |
| Supplemental entries with independent coordinates | 18 |
| Candidate original source entries in 93 official destination-guide audit | 412 |
| Of those candidates, represented in public export | 312 |
| Of those candidates, absent from export | 100 |

These counts describe recorded evidence and source coverage, not proof of every scene, exact branch or current operating status. The initial audit's 458 distinguishable public references includes 46 missing or misidentified source references; some have since been resolved. A missing evidence field is **unverified**, not proof of absence. See [initial episode-reconciliation audit](../data/episode-reconciliation.csv).

## Corrective controls

1. **Discovery:** maintain separate source-candidate and official-guide reference inventories, with stable IDs. Treat duplicate fan catalogs as one source, not independent confirmation.
2. **Episode evidence:** check name, alias, venue/area and branch in the actual episode's guide, footage or contemporaneous production source. Record an explicit URL; label production-only, broad areas and uncertain references separately. Do not bulk award verification based on fuzzy candidate matches.
3. **Spatial identity:** check current or historical address independently; document closure, relocation, exact branch vs area, and coordinate provenance. Where search returns a later business at an original property, label the property as historical. Do not substitute a near match. Exclude private homes and unidentified stops.
4. **Synchronization:** identify the stable source record and the actual saved place before any edit. Confirm the exact public name/category/address, verify the saved entry and any notes after reload, and reconcile public export separately. Never mistake the UI count or an optimistic toast for evidence of venue identity.
5. **Validation:** maintain a single canonical point set for CSV, GeoJSON and KML; check stable IDs, coordinates, record equality and exact published readback. Update README counts. Keep candidate, episode evidence, coordinate evidence, location precision and live business status separate.
6. **Completion:** classify each remaining original row and missing guide reference as verified, approximate-area, historical, unresolved or intentionally excluded. Reconcile all source candidates and all 93 guides; acknowledge residual scene-level gaps even after all identified candidates are reviewed.

## Priority

First correct known identity mistakes and guide-confirmed places absent from the export. Next resolve the original guide-catalog gaps, then enrich existing guide-linked candidates with explicit episode and coordinate evidence. Finally audit fan-only candidates against independent sources and carry a clear reason for every unresolved/excluded entry. Counts of pins alone are not a success metric.
