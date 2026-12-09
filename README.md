# Saint Helena, Ascension, and Tristan da Cunha — OpenStreetMap places and cities

The named places and the cities of **Saint Helena, Ascension, and Tristan da Cunha** (SH), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 1,268 places in 1 part(s) of this repository
- 115 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **1 town** and 113 smaller settlements, 115 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Jamestown | city | -15.9277 | -5.7161 |
| Georgetown | town | -7.9290 | -14.4134 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
