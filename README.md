# 👨‍🍳 Anthony Bourdain: Parts Unknown — places

A work-in-progress, importable index of public places appearing in Anthony Bourdain: Parts Unknown. This is an independent fan project, not an official show resource.

**Current snapshot (December 25, 2026): 298 public map points; Seasons 1–7 first pass. Seasons 8–12 and episode-by-episode reconciliation are in progress.** A map match is not independent proof that Bourdain visited the exact point. The collection includes public restaurants, markets, hotels, bars, cultural sites and geographic references, not just restaurants.

## Download & import

- [CSV](https://raw.githubusercontent.com/jonathancyu/bourdain/main/data/parts-unknown.csv) — spreadsheet or Google My Maps.
- [KML](https://raw.githubusercontent.com/jonathancyu/bourdain/main/data/parts-unknown.kml) — Google My Maps, Google Earth, GIS (grouped by season).
- [GeoJSON](https://raw.githubusercontent.com/jonathancyu/bourdain/main/data/parts-unknown.geojson) — GIS and map applications.

Open [Google My Maps](https://www.google.com/mymaps), create a new map, choose **Import**, upload the KML or CSV, and select latitude/longitude and name for CSV. My Maps is separate from the personal Google Maps Saved Lists feature; ordinary Saved Lists do not have a bulk-file import. Every CSV record also includes a Google Maps link that opens the source coordinates. The dated historical points are not guaranteed to be today's business locations.

## Methodology

1. **Discovery:** start with the public, episode-organized Google My Maps by [u/deannd](https://www.reddit.com/r/AnthonyBourdain/comments/mwvh1g/parts_unknown_map_completed/). Treat their pins as leads, not an authoritative record. Compare episode material where available, including [Explore Parts Unknown](https://www.explorepartsunknown.com/). The first pass has matched names and localities in Google Maps; full independent scene-by-scene verification and official-source crosschecking remain unfinished.
2. **Matching:** search the public place name with the city/region; compare the returned name/branch and locality. Exclude ambiguous, missing, private, or unidentifiable stops rather than assigning a nearby business. Public historical sites and broadly named geographic areas can be included as area references. Some venues have closed or moved.
3. **Coordinates:** preserve the source map’s factual coordinates as historical leads. They are **not** independently geocoded or confirmed exact contemporary business coordinates. Known moved/historical entries are marked; uncertain matches held out of this release. Some points may be approximate, or a public area rather than a particular restaurant. Check the episode and current venue before using the data to plan a trip.
4. **Privacy:** no private home pins, personal addresses, viewer account data, or unidentifiable meals in the download. The public export is deliberately narrower than the working map. No episode transcripts, photos, or other show content included.
5. **Validation:** require a unique stable season/source index ID and valid WGS84 coordinate bounds; generate all formats from the same set. Iterate through remaining seasons, reconcile moved/closed venues, deduplicate and add episode-source links as evidence permits.

### Source Google Maps data

- [Parts Unknown — Seasons 1–6 (Google My Maps)](https://www.google.com/maps/d/viewer?mid=1D9EZ9x7M_fZai0FApdoqkwlSxGBTvW90)
- [Parts Unknown — Seasons 7–12 (Google My Maps)](https://www.google.com/maps/d/viewer?mid=1OWBVG0VoE1aPNa4SlmMtO3KTqbfeaOqC)
- [Original map creator's announcement](https://www.reddit.com/r/AnthonyBourdain/comments/mwvh1g/parts_unknown_map_completed/)
- [Explore Parts Unknown — episode guides and reporting](https://www.explorepartsunknown.com/)

Credit to the map creator and show sources for the underlying leads. This repo records factual place identifiers, coordinates and provenance and does not claim rights in source maps, imagery, show footage, or third-party content.

## Data schema

| Field | Meaning |
|---|---|
| `id` | Stable season/source index identifier (not episode number). |
| `season` | Season inferred from the source map's season layer. |
| `name` | Place name, lightly normalized. |
| `latitude`, `longitude` | WGS84 source coordinates, potentially approximate/historical. |
| `source_map` | Public Google My Maps source. |
| `coordinate_status` | Source coordinate not independently surveyed, or known historical/relocated location requiring review. |
| `match_status` | Public place name and locality matched; not a definitive episode verification. |
| `google_maps_url` | Public coordinate search in Google Maps. |

## Coverage

| Season | Points in this snapshot |
|---:|---:|
| 1 | 46 |
| 2 | 45 |
| 3 | 44 |
| 4 | 47 |
| 5 | 40 |
| 6 | 33 |
| 7 | 43 |
| 8 | 0 |
| 9 | 0 |
| 10 | 0 |
| 11 | 0 |
| 12 | 0 |

Contributions and corrections welcome: include the season/episode, place name, location, and a source supporting the correction. A zero count does not mean a season has no places; it means it hasn't been processed in this snapshot.
