# 👨‍🍳 Anthony Bourdain: Parts Unknown — places

A work-in-progress, importable index of public places appearing in Anthony Bourdain: Parts Unknown. This is an independent fan project, not an official show resource.

**Current snapshot (December 26, 2026): 532 public map points across all 12 seasons. First search pass and initial audit of all 93 official destination guides complete; 46 missing or misidentified source references have been identified. Corrections and historical location verification are in progress.** A map match is not independent proof that Bourdain visited the exact point. The collection includes public restaurants, markets, hotels, bars, cultural sites and geographic references, not just restaurants.

## Download & import

- [CSV](https://raw.githubusercontent.com/jonathancyu/bourdain/main/data/parts-unknown.csv) — recommended for Google My Maps or spreadsheets.
- [KML](https://raw.githubusercontent.com/jonathancyu/bourdain/main/data/parts-unknown.kml) — Google Earth or GIS (grouped by season); Google My Maps also accepts KML, but season folders may flatten.
- [GeoJSON](https://raw.githubusercontent.com/jonathancyu/bourdain/main/data/parts-unknown.geojson) — GIS and map applications.

Open [Google My Maps](https://www.google.com/mymaps), create a new map, choose **Import**, upload the CSV, choose latitude and longitude as location columns, then name as the label column. See [Google’s official import instructions](https://support.google.com/mymaps/answer/3024836). A live import smoke test has not yet been run. My Maps is separate from the personal Google Maps Saved Lists feature; ordinary Saved Lists do not have a bulk-file import. Every CSV record also includes a Google Maps link that opens the source coordinates. The dated historical points are not guaranteed to be today's business locations.

## Methodology

[Verification RCA and corrective controls](docs/verification-rca.md) documents the December 25 evidence gap, separates candidate coverage from verified identity, and defines the ongoing reconciliation checks.

1. **Discovery:** start with the public, episode-organized Google My Maps by [u/deannd](https://www.reddit.com/r/AnthonyBourdain/comments/mwvh1g/parts_unknown_map_completed/). Treat their pins as leads, not an authoritative record. Compare episode material where available, including [Explore Parts Unknown](https://www.explorepartsunknown.com/). The first pass has matched names and localities in Google Maps; an initial audit of all official destination guides is complete, but independent scene-by-scene and coordinate verification remain unfinished.
2. **Matching:** search the public place name with the city/region; compare the returned name/branch and locality. Exclude ambiguous, missing, private, or unidentifiable stops rather than assigning a nearby business. Public historical sites and broadly named geographic areas can be included as area references. Some venues have closed or moved.
3. **Coordinates:** preserve the source map’s factual coordinates as historical leads. They are **not** independently geocoded or confirmed exact contemporary business coordinates. Known moved/historical entries are marked; uncertain matches held out of this release. For corrected/supplemental points, the coordinate evidence URL identifies the independent public venue or property-level location source; these are still not surveyed coordinates. Some points may be approximate, or a public area rather than a particular restaurant. Check the episode and current venue before using the data to plan a trip.
4. **Privacy:** no private home pins, personal addresses, viewer account data, or unidentifiable meals in the download. The public export is deliberately narrower than the working map. No episode transcripts, photos, or other show content included.
5. **Validation:** require a unique stable season/source index ID and valid WGS84 coordinate bounds; generate all formats from the same set. The first search pass covered all twelve source season layers; reconcile moved/closed venues, deduplicate and add episode-source links as evidence permits.

### Source Google Maps data

- [Parts Unknown — Seasons 1–6 (Google My Maps)](https://www.google.com/maps/d/viewer?mid=1D9EZ9x7M_fZai0FApdoqkwlSxGBTvW90)
- [Parts Unknown — Seasons 7–12 (Google My Maps)](https://www.google.com/maps/d/viewer?mid=1OWBVG0VoE1aPNa4SlmMtO3KTqbfeaOqC)
- [Original map creator's announcement](https://www.reddit.com/r/AnthonyBourdain/comments/mwvh1g/parts_unknown_map_completed/)
- [Explore Parts Unknown — episode guides and reporting](https://www.explorepartsunknown.com/)

Credit to the map creator and show sources for the underlying leads. This repo records factual place identifiers, coordinates and provenance and does not claim rights in source maps, imagery, show footage, or third-party content.

## Data schema

| Field | Meaning |
|---|---|
| `id` | Stable season/source index identifier (not episode number); `X` suffix series denotes supplemental official-source records. |
| `season` | Season inferred from the source map's season layer. |
| `name` | Place name, lightly normalized. |
| `latitude`, `longitude` | WGS84 source coordinates, potentially approximate/historical. |
| `source_map` | Public Google My Maps source or official discovery guide for a supplemental record. |
| `coordinate_status` | Source coordinate not independently surveyed, or known historical/relocated location requiring review. |
| `match_status` | Public place name and locality matched; not a definitive episode verification. |
| `google_maps_url` | Public coordinate search in Google Maps. |
| `episode` | Episode code when independently supported by a source; blank where unverified. |
| `episode_evidence_url` | Episode-level evidence when available; blank otherwise. |
| `coordinate_evidence_url` | External public POI/property coordinate reference when available; blank for original fan-map coordinates. |

## Episode-source reconciliation

[Download the episode reconciliation audit (CSV)](data/episode-reconciliation.csv). It records the guide URL, counts, candidate source IDs, gaps and known holds for each of the 93 destination guides. Results against the initial December 25 snapshot (before the corrections below):

| Metric | Count |
|---|---:|
| Distinguishable public venue/area references in official guides | 458 |
| Candidate matches in original fan catalog | 412 (90%) |
| Already exported, excluding known identity/location holds | 301 (66%) |
| Original source candidates not exported or held | 111 |
| Missing or misidentified in original source | 46 |

The audit considers the episode-specific eating lists and other distinguishable public references, not general travel recommendations or private residences. Some official guides are partial and certain references are broad areas, aliases, or historical venues, not exact points. These figures describe overlap with that guide catalog, **not** an estimate of all filmed stops, exact-coordinate accuracy, or present-day operating status. The [Where Bourdain Ate catalog](https://www.anthonybourdainworldmap.com/persona/bourdain) reproduces the first 48 source entries in order, including non-food references; it is not counted as independent corroboration. Candidate matches and omissions will be corrected as evidence permits.

- [Season 5, Episode 1 — Korea episode facts](https://www.explorepartsunknown.com/korea/korea-episode-facts/) independently names Gwangjang Market, Jeongdaepo, Garak Market and Ggu Da Dak. All four now have external coordinate sources. The two market references represent market areas rather than exact filming stalls; Jeongdaepo is the Mapo branch at 52 Dohwa-gil, and Ggu Da Dak is a historical property only. Visit the first three; do not infer the historical chicken restaurant is still operating.
- Golmokjib (골목집), 40 Bongeunsa-ro 4-gil, Gangnam-gu, Seoul: [production account](https://www.foodrepublic.com/2015/04/27/what-its-like-to-film-anthony-bourdains-parts-unknown-in-korea-soju-consumed/) and [current address](https://www.diningcode.com/profile.php?rid=6miJACAMXuPy). [Public Google Maps search](https://www.google.com/maps/search/?api=1&query=40%20Bongeunsa-ro%204-gil%20Gangnam-gu%20Seoul) — production-listed, scene/coordinate verification pending, not yet in the point export.

### First corrections after the audit

- Corrected Elkano to the restaurant in Getaria, rather than the street in San Sebastián (S09-010).
- Added 545 Whampoa Prawn Noodles at the Tekka Centre branch named in the official Singapore guide, rather than the original Whampoa-area coordinate (S10-000).
- Added four verified public source matches in Indonesia and Mexico, plus three official-guide supplemental points: Kesar Da Dhaba, Himalaya Restaurant, and 12 Gage Restaurant (hotel property coordinate). Other audited additions remain pending precise independent coordinates.

### Additional reconciliation

- Added five season 1 source matches, and 13 official-guide supplemental references with independent coordinate evidence. Historical and broad-area pins are explicitly labeled; the Po’ Monkey’s marker is not an operating venue. Coordinates are derived from mapped public features, not scene surveys.
- Seoul: Ggu Da Dak (꾸다닭) historical property, 2615 Nambusunhwan-ro, Gangnam, first floor units 112–114. [Episode guide](https://www.explorepartsunknown.com/korea/korea-episode-facts/), [storefront licensing-data mirror](https://bizsurfing.com/l/64933778/말죽거리-옛날통닭), and [current storefront listing](https://polle.com/place/3xrivH/말죽거리%20옛날통닭). Current listing names 말죽거리 옛날통닭; historical identity, operator continuity and exact filming position are not established. Property-level geographic reference only.

### Further place-identity corrections

- Reconciled Miraflores (Guaviare), Second City Main Stage (not the training center), Yamanaka Onsen town (not the ryokan cooperative), Aqueduct Racecourse (not the subway station), and Mebartsho (the lake, not parking). Areas and shared properties remain approximate. Added La Taberna de Dolores as a historical property reference at 468 Aguilera in Santiago de Cuba; present operator and business status unconfirmed.

### Historical venue and relocation checks

- Five historical venue/property points added with external coordinate evidence: Dong Il Jang (closed), Swadesh (same-address later restaurant listing; continuity unconfirmed), Chez Wong, Ámaz, and Neighbourgoods Market (later The Playground). King Tacos, Kin Main Store, is now independently supported by the official Okinawa guide and a public map location at 4244-4 Kin.
- Chego remains intentionally held. The official Koreatown guide gives 727 North Broadway, but [contemporaneous reporting](https://www.latimes.com/food/dailydish/la-dd-roy-choi-on-chego-chinatown-20130501-story.html) shows the Chinatown location opened in May 2013, after the April 2013 broadcast. Original filming site still needs confirmation; do not use the later location as a direct filming pin.

- Tokyo: Mienoumi's episode-era restaurant was at 2-8-9 Monzennakacho, Teito Fukagawa Building 2F ([2014 TV Tokyo listing](https://www.tv-tokyo.co.jp/adomachi/backnumber/20141122/108398.html), [historical restaurant listing](https://tabelog.com/tokyo/A1313/A131303/13018061/)). It moved in 2017 to 1-13-8 Tomioka; the original property is now [Keisei Richmond Hotel](https://richmondhotel.jp/monzennakacho/), whose embedded map provides the historical property coordinate. The pin does not represent an operating restaurant at the hotel.

- Added New York Grill on the 52nd floor of Park Hyatt Tokyo, a guide-confirmed stop at 3-7-1-2 Nishi-Shinjuku. The [restaurant's official website](https://restaurants.tokyo.park.hyatt.co.jp/en/newyorkgrill/) confirms the venue and floor; independent mapped coordinate is approximate. Added explicit episode references for 17 existing places in Tokyo, Chicago, Québec and Myanmar whose names are directly identified in the official guides. These additional episode references do **not** mark their original coordinates as independently verified.

- Recovered historical locations for temporarily unavailable or closed POIs by independently sourcing their former properties: original Robot Restaurant in Kabukicho (not the new show), Sushi Bar Yasuda at 4-2-6 Minamiaoyama, and Sze Chuan Cuisine at 2414 S Wentworth Ave, Chicago. [Yasuda closure listing](https://tabelog.com/en/tokyo/A1307/A130701/13134616/), [original Robot Restaurant address](https://www.hisgo.com/sg/static/contents/en/visitjapan/sp/jphn_his046.html), [Chicago historical restaurant report](https://chicago.eater.com/venue/23751/sze-chuan-cuisine), and [later Hunan Bistro tenant](https://hunanbistroil.com/). These are historical property-level points, not operating restaurant recommendations or exact scene coordinates.

- Added four guide-confirmed historical points: Sevichería Guapi (Cali, [municipal seafood directory](https://www.cali.gov.co/cali/publicaciones/47621/cocina-de-mar/) and [historical address listing](https://www.degusta.com.co/cali/restaurante/sevicheria-guapi_768.html)); El Tabernáculo (Granada, [historical venue directory](https://unilocal.es/espana/granada/el-tabernaculo)); Senator’s Place (Cleveland, Mississippi, [former restaurant property](https://www.partnershipprop.com/listings-entry/1028sdavis)); and Stella’s Kitchen (Ikeja, Lagos, [historic Ofadaa directory linked by the official episode guide](https://ofadaa.com/lagos/restaurants/stellas-kitchen)). Stella’s pin is the historical directory coordinate near Otigba Street, not the unsupported Francis Oremeji Street address. Exact storefronts and present operation remain unconfirmed. The Mississippi episode is S03E06, as confirmed by [the official streaming listing](https://www.hbomax.com/show/ddf35f20-7bc1-4b79-9133-4d1e3ff8ff55/s3/e6-mississippi/0e572b4d-23e3-4679-b4ca-dd29b99ae059).

- Reconciled all five named public food and drink venues in the [Georgia episode guide](https://www.explorepartsunknown.com/tbilisi/eat-like-bourdain-10/): Clouds Bar (now [Umami at Clouds](https://www.radissonhotels.com/en-us/hotels/radisson-blu-batumi/dining/clouds) at the same hotel), Café Gabriadze, Sofia Melnikova’s Fantastic Douqan, Culinarium, and Pheasant’s Tears. Sofia’s historical courtyard point is from [OpenStreetMap via Mapcarta](https://mapcarta.com/N3088997673), not the [2026 Mazniashvili Street relocation](https://wareontheglobe.com/2026/11/01/tbilisi-food-tour-culinary-backstreets/); current operation of the former courtyard is unconfirmed. Culinarium is the approximate historical 1/17 Lermontov property ([historical directory](https://relax.ge/en/cat/tbilisi/restaurants/culinarium/)), not the later Petriashvili Street school. The other cataloged Georgian locations are not all episode-verified.
- Recovered Birosca S2's original property at Rua Silvianópolis 483, Santa Tereza, from the [Minas Gerais episode guide](https://www.explorepartsunknown.com/minas-gerais/eat-like-bourdain-minas-gerais/) and its linked address; the restaurant [relocated in 2025](https://soubh.uai.com.br/noticias/gastronomia/antes-de-birosca-s2-mudar-de-bairro-soubh-conhece-restaurante-no-santa-tereza-confira/) to [Rua São Paulo 2003](https://portalbelohorizonte.com.br/o-que-fazer/comer-e-beber/restaurante/birosca-s2). The former property is a historical pin, not the current restaurant. Episode numbers follow the [complete series listing](https://play.google.com/store/tv/show/Anthony_Bourdain_Parts_Unknown?cdid=tvseason-YR9_WxruaYZ2TWdomwn1xA&gdid=tvepisode-glZRflIqWpc&id=DB-l_rRRnR8), with Minas Gerais as S08E08; some platforms list it as S08E07 due to alternate episode ordering.

- Completed reconciliation of the four named public eating venues in the [Minas Gerais guide](https://www.explorepartsunknown.com/minas-gerais/eat-like-bourdain-minas-gerais/): [Bar da Lora](https://portalbelohorizonte.com.br/o-que-fazer/comer-e-beber/bar/bar-da-lora-mercado-central) at Mercado Central, loja 115; [Bar do Careca](https://portalbelohorizonte.com.br/o-que-fazer/comer-e-beber/bar/bar-do-careca) at Rua Simão Tamm 395; the historical Birosca property; and [Nonô](https://portalbelohorizonte.com.br/virada/2021/noticias/nono-o-rei-do-caldo-de-mocoto) at Avenida Amazonas 840, which city tourism independently confirms as Bourdain's stop. Mercado Central is a separately marked market-area reference, not a second distinct meal or a guarantee of an exact stall coordinate. Private home and family-farm meals are excluded from these public venue claims.

- Myanmar: the [episode guide](https://www.explorepartsunknown.com/myanmar/eat-like-bourdain-myanmar/) identifies the original [Sarabha restaurant](https://mapcarta.com/N3147754112) near Tharabar Gate, distinct from Sarabha II; present operation is unconfirmed. Corrected Feel Myanmar Food from the original source coordinate near the airport to the [operator's confirmed 124 Pyidaungzu Yeiktha Street branch](https://www.feelrestaurant.com/Restaurant8) ([mapped point](https://mapcarta.com/N4515079792)); independently located [Min Lan at Parami](https://mapcarta.com/N2579929260) and [Seit Taing Kya at 44 Ma Po Street](https://walks.i-discoverasia.com/walks/sanchaung/locations/seik-taing-kya-teashop/). Morning Star Tea House is documented at [65 Saya San Road](https://www.myanmaryp.com/company/57434/MORNING_STAR_CAFE), but its exact location is imprecise and remains held from the public point export. [Kaung Myat](https://directory.coconuts.co/venues/yangon/restaurants/kaung-myat/) is confirmed at 110 19th Street by the official guide and a local directory; the public Google Maps restaurant coordinate is approximate, since other directories show slightly different locations on the same street. The unrelated Taung Htate Pan Street (S01-004) was removed; the official guide specifies the Wharf Bar at Aung Yadanat and Hledan Street in the downtown waterfront area, but the exact restaurant site remains unresolved. Other Myanmar leads are still under review.

- Tangier (S01E05): the [official episode eating guide](https://www.explorepartsunknown.com/morocco/eat-like-bourdain-morocco/) directly links Café Tingis, Saveur de Poisson and Grand Socco (market area). [Continents & Condiments](https://www.continentscondiments.com/tangier-all-of-the-restaurants-picked-by-anthony-bourdain-on-parts-unknown/) names and directly links Café Baba and Restaurant Andalus, so these two are labeled secondary episode attributions rather than primary-guide confirmed. The actual Andalus is in the old medina on Rue du Commerce near Petit Socco, corroborated by [a 2017 academic book](https://www.jstor.org/stable/j.ctv24trb65), not the unrelated Restaurant Al Andalous on Avenue Hafid Ibn Abdelbar. Other Tangier source entries have not all been episode-verified.

- Hawaii (S05E07): all three restaurant venues named in the [official episode guide](https://www.explorepartsunknown.com/hawaii/episode-intel-from-hawaii/) now have independently mapped properties: Town at 3435 Waialae Avenue (closed [November 21, 2020](https://www.bizjournals.com/pacific/news/2020/11/03/ed-kenneys-town-restaurant-to-permanently-close.html)); Ethel’s Grill at 232 Kalihi Street ([closed November 2024](https://www.honolulumagazine.com/ethels-grill-why-it-closed/)); and [Tasty Crust](https://www.tastycrustrestaurant.com/contact) at 1770 Mill Street. Keawanui Fishpond is a [national historic landmark](https://home.nps.gov/places/hokukano-ualapue-complex.htm) and cultural reference, not the exact meal position; [state tourism guidance](https://media.gohawaii.com/molokai/media-support/media-tips) states the land is private and permission is required. The source-map Kalaeloa Harbor is the [USGS-confirmed bay in southeast Molokai](https://edits.nationalmap.gov/apps/gaz-domestic/public/summary/359987), not Kaunakakai Harbor or Oahu’s port; the episode scene itself remains unverified, so the location is explicitly a geographic candidate, not a confirmed filming site. Private residences remain excluded.

- New Mexico (S02E03): the [official episode guide](https://www.explorepartsunknown.com/new-mexico/eat-like-bourdain-new-mexico/) directly links Five & Dime General Store, Horseman's Haven Cafe, Ladrón Peak (landscape only) and Zia Pueblo (locality only; private family meal location excluded). El Taco Loco #1 is independently reported at 100 Cagua Drive NE by the [Albuquerque Journal](https://www.abqjournal.com/news/whats-on-the-menu-in-the-international-district-10-restaurants-around-expo-new-mexico/440631) and [Roadtrippers](https://maps.roadtrippers.com/us/albuquerque-nm/food-drink/el-taco-loco-albuquerque-nm). This is an approximate mobile vendor parking area, not verified exact 2013 filming position or current operation, and not the Coors Boulevard #2 branch. The official Dead Horse Ranch link instead points to an Arizona state park, while the fan coordinate and similarly named New Mexico ranch listing also differ; the private matanza site remains unresolved and excluded. Do not enter private or culturally restricted areas without permission.

- Laos (S09E03): [Phosy Market](https://www.explorepartsunknown.com/laos/episode-intel-from-laos/) is explicitly named in the official guide; the mapped market area is not an exact noodle stall. The historic Villa Ban Lao Hotel meal is named in the [2017 Eater episode recap](https://www.eater.com/2017/5/14/15634456/anthony-bourdain-parts-unknown-laos-recap); [Vientiane Times](https://vientianetimes.org.la/freeContent/FreeConten2023_Mybanlao45.php) corroborates transformation of the same hotel property into MyBanLao after 2018. UXO visitor-center and Mekong Khem Kong exact filmed venue identities remain unresolved; do not substitute unrelated visitor centers or street pins.

- Southern Italy (S10E08): the [official episode eating guide](https://www.explorepartsunknown.com/southern-italy/eat-like-bourdain-8/) identifies all four named public food venues. Verified Ricciolandia as the [SP90 seafood restaurant](https://mapcarta.com/N2442972872), not the unrelated accommodation at Via Accademia Navale 61, and independently located Palazzo Margherita Hotel and Masseria Spina Resort at the guide’s exact addresses. Ricciolandia is currently marked temporarily closed in Google Maps; confirm opening before visiting. Alle Due Corti and the Monopoli port-area reference were already published with evidence. Private residence and unidentified beach picnic remain excluded.

- West Virginia (S11E01): the [official episode guide](https://www.explorepartsunknown.com/west-virginia/west-virginia-what-to-eat/) specifically names Pay Car Mine No. 58 near Kimball, not the Brooks Run Mining company branch in Iaeger. [MSHA-record mirror](https://minesnearme.com/mine/msha/4608884) and [West Virginia mine directory](https://minesafety.wv.gov/wp-content/uploads/2024/07/CY2023-Annual-Report.pdf#page=97) corroborate the historical mine identity. This is an approximate regulatory property reference, not an exact meal point or entrance: reported abandoned, hazardous/nonpublic, do not enter or visit without authorization.
- Kenya (S12E01): the [official guide](https://www.explorepartsunknown.com/kenya/eat-like-bourdain-kenya/) identifies Lewa Wildlife Conservancy and Il Ngwesi Community; the latter is **not** the Eco-Lodge as a confirmed filming location. Both are published only as approximate conservancy area references, supported by [Lewa research](https://pmc.ncbi.nlm.nih.gov/articles/PMC4756753/) and [Il Ngwesi public conservancy map](https://kesafaris.com/en/kenya/il-ngwesi-community-conservancy); [the Equator Initiative](https://www.equatorinitiative.org/2017/05/29/ranchi-ya-il-ngwesi-il-ngwesi-group-ranch/) corroborates the community-managed area. Exact meals and any private village locations are not identified; follow authorized community visitor arrangements.

- Greece and Georgia: the [Naxos episode intel](https://www.explorepartsunknown.com/greek-islands/greece-episode-facts/) identifies dive guide Panos of Blue Fin Divers; [the operator](https://www.bluefindivers.gr/dive-center-in-naxos/) and [PADI](https://www.padi.com/dive-center/greece/blue-fin-divers/) corroborate the address at Agios Prokopios beach. This is an associated operator's land-based location, not a confirmed on-camera storefront or underwater filming coordinate. Souvlucky's Maragkas/Plaka business matches the original fan-map point but has inconsistent third-party coordinates and no independently verified episode scene; held from the public export. [Continents & Condiments](https://www.continentscondiments.com/tbilisi-all-of-the-restaurants-picked-by-anthony-bourdain-on-parts-unknown/) identifies Sazandari at 78 Zurab Gorgiladze Street, corroborated by [Adjara tourism](https://visitajara.com/en/restaurants/304) and an OSM location. This is secondary episode attribution: [Bourdain's own field notes](https://www.explorepartsunknown.com/tbilisi/bourdains-field-notes-tbilisi/) say Zamir stood in for him in Batumi; do not infer Bourdain personally ate at Sazandari.

- West Virginia continued: recovered The Coffee Shop’s historical 14302 Rocket Boys Drive storefront in War ([historical map listing](https://opendatany.com/place.php?id=ChIJnUaC74DIT4gRSkrAO8p6lyE), [closure and address](https://www.tripadvisor.co.uk/Restaurant_Review-g59621-d21346119-Reviews-Coffee_Shop-War_West_Virginia.html)); current occupant unconfirmed, not the similarly named café next door. Independently located Keith’s Bar & Grille ([state business registry](https://apps.sos.wv.gov/business/corporations/organization.aspx?org=274087)), Lost Creek Farm ([operator’s public event address](https://www.lostcreekfarmwv.com/contact), [Clio cultural listing](https://theclio.com/entry/159694)), and the guide-named public school as an institutional reference only. The farm property point corrects the original misplaced coordinate; visit only as an authorized event guest. The school is not a visitor attraction. No private dining-room or home coordinates included.

## Coverage

| Season | Points in this snapshot |
|---:|---:|
| 1 | 59 |
| 2 | 54 |
| 3 | 47 |
| 4 | 50 |
| 5 | 44 |
| 6 | 35 |
| 7 | 49 |
| 8 | 47 |
| 9 | 39 |
| 10 | 45 |
| 11 | 38 |
| 12 | 25 |

Contributions and corrections welcome: include the season/episode, place name, location, and a source supporting the correction. A zero count does not mean a season has no places; it means it hasn't been processed in this snapshot.
