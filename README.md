# Botswana — OpenStreetMap places and cities

The named places and the cities of **Botswana** (BW), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 15,956 places in 2 part(s) of this repository
- 693 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 364 transport stops and 2 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **9 cities**, **28 towns** and 656 smaller settlements, 693 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Francistown | city | -21.1664 | 27.5025 |
| Gaborone | city | -24.6581 | 25.9089 |
| Ghanzi | city | -21.6968 | 21.6457 |
| Kanye | city | -24.9766 | 25.3359 |
| Maun | city | -19.9861 | 23.4224 |
| Mochudi | city | -24.3829 | 26.1489 |
| Serowe | city | -22.4051 | 26.7194 |
| Serowe | city | -22.3978 | 26.7033 |
| Tsabong | city | -26.0218 | 22.4010 |
| Bokaa | town | -24.4261 | 26.0169 |
| D'kar | town | -21.5192 | 21.9437 |
| Gabane | town | -24.6669 | 25.7803 |
| Groblersbrug | town | -23.0011 | 27.9460 |
| Jwaneng | town | -24.6004 | 24.7303 |
| Kasane | town | -17.7992 | 25.1565 |
| Kopong | town | -24.4732 | 25.8945 |
| Letlhakeng | town | -24.1000 | 25.0295 |
| Lobatse | town | -25.2101 | 25.6820 |
| Mahalapye | town | -23.1116 | 26.8327 |
| Masunga | town | -20.6207 | 27.4451 |
| Mmadinare | town | -21.8692 | 27.7503 |
| Mmopane | town | -24.5673 | 25.8738 |
| Mogoditshane | town | -24.6282 | 25.8692 |
| Molepolole | town | -24.4058 | 25.5152 |
| Moshupa | town | -24.7782 | 25.4155 |
| Nata | town | -20.2107 | 26.1805 |
| Orapa | town | -21.3362 | 25.3650 |
| Palapye | town | -22.5369 | 27.1235 |
| Pandamatenga | town | -18.5507 | 25.6335 |
| Ramotswa | town | -24.8710 | 25.8652 |
| Selebi Phikwe | town | -21.9785 | 27.8374 |
| Shakawe | town | -18.3633 | 21.8398 |
| Sowa Town | town | -20.5636 | 26.2215 |
| Thamaga | town | -24.6758 | 25.5442 |
| Tlokweng | town | -24.6674 | 25.9720 |
| Tonota | town | -21.4378 | 27.4634 |
| Tutume | town | -20.4885 | 27.0368 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
