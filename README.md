# Relative land productivity, Brazil 2020 to 2024

Compare crop and pasture greenness across Brazil in 2020 and 2024. The map suggests
where to restore land, improve yields or convert existing pasture to crops.

[Open the map](https://tristangrupp.github.io/relative-land-productivity/)

Each field is compared with nearby fields of the same crop. Scores use growing-season
satellite greenness, adjusted for rainfall and temperature. Area scores compare crops and
pasture with the same uses across Brazil. Use the results to choose where to investigate.

## Status

The map covers 24,554,482 fields across all 27 states, plus 748,022 abandoned fields from
2020. Every state uses 30 m Sentinel-2 data. Of the fields, 37.0 percent have low confidence
because they are too small or have too few clear images.

Pasture scores use greenness alone. The weather model explains little of the variation,
and correlations with municipal yields are weak. See the site's Methods page for limits
and validation results.

## Folder layout

```
BRIEF.md                 the project brief every agent reads first
README.md                this file
docs/                    the published static site, served by GitHub Pages from main /docs
  index.html             the map
  app.js                 map, layers, legend, field card, confidence control
  config.js              tile URLs, attribute names, class definitions, state list
  style.css              tokens and layout
  methods.html           the methods page, written from methods/METHODS.md and pipeline/ANALYZE.md
  about.html             purpose, what the release holds, data sources, caveats
  STYLE.md               what the site takes from the two sites it matches
  DATA_CONTRACT.md       the attribute contract between the tiles and the page
  data/                  the placeholder tiles and statistics (kept for development)
pipeline/                numbered stages, one script each, each resumable per state
methods/METHODS.md       the productivity method, written before extraction started
data/calendars/          CONAB calendar tables (small, committed)
data/summaries/          weather_fit.csv and validation.csv (small, committed)
serve.py                 local static server with HTTP range support
```

Bulk data is stored in `F:\relative-land-productivity-data`. The public tile prefix is
`https://wri-datalab-sandbox.s3.amazonaws.com/trazofields/trazo4/relative-land-productivity/tiles/`.
It contains `fields.pmtiles`, `summary.pmtiles` and `stats.json`.

## Running the site locally

```powershell
python serve.py            # http://127.0.0.1:8810
```

The server supports the byte-range requests PMTiles needs. The map reads public S3 tiles
and online basemaps, so it needs an internet connection.

Set URLs and attributes in `docs/config.js`. Set `USE_PLACEHOLDER: true` to use the test
data in `docs/data/`.

## Pipeline

| stage | script | what it does |
|---|---|---|
| s01 | `pipeline/s01_*` | prepare field GeoParquet per state and year from the Trazo4 seamfix copy, with valid geometries |
| s02 | `pipeline/s02_*` | the extraction grid and tile index |
| s03 | `pipeline/s03_*` | per-field greenness (MODIS MOD13Q1; Sentinel-2 in `s03g` and `s03h`), MapBiomas class and weather extraction, resumable per state; see `pipeline/EXTRACT.md` and `pipeline/EXTRACT_S2.md` |
| s04 | `pipeline/s04_*` | metrics, relative productivity, weather adjustment, change classes, decisions, validation; see `pipeline/ANALYZE.md` |
| s05 | `pipeline/s05_*` | PMTiles with tippecanoe, summary layer, stats.json, upload to S3 |
| s06 | `pipeline/s06_ecoregion_peers.py` | RESOLVE 2017 ecoregion scores: field against ecoregion, cell against ecoregion (the area term), ecoregion against nation; see `pipeline/EXPLORE_ECOREGIONS.md` |
| s07 | `pipeline/s07_weather_refit.py`, `pipeline/s07_decisions.py` | field and area recommendations, native vegetation and CAR context; see `pipeline/DECISIONS_V2.md` |
| s08 | `pipeline/s08_s2_compare.py` | compare Sentinel-2 with MODIS and calibrate change thresholds; see `pipeline/S2_MATO_GROSSO.md` |
| s09 | `pipeline/s09_swap_state_to_s2.py --state <State>` | assemble and publish a state using Sentinel-2; preserve the MODIS tables |
| site | `docs/` | the map, wired to the tiles through `docs/config.js` |

Agent instructions are in AGENTS.md. Project history is in WORKLOG.md and DECISIONS.md.
