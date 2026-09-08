# Benin Administrative Divisions / Bénin

Open dataset of Benin's complete administrative hierarchy — 12 departments, 77 communes, 545 arrondissements, and 3,770 villages/quartiers. French reference data with geographic coordinates at every level. Designed for developers, researchers, government agencies, and AI agents.

Licensed under CC-BY-4.0. Browse the hierarchy through GitHub's folder navigation, download aggregate files in JSON/CSV/NDJSON, or integrate directly via raw URLs.

## Overview

| Item | Details |
|------|---------|
| Department | 12 |
| Commune | 77 |
| Arrondissement | 545 |
| Village | 3,770 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-09-08 |
| Website | [openadmindata.org/bj](https://openadmindata.org/bj/) |
| API | [openadmindata.org/api/bj](https://openadmindata.org/api/bj/) |
| Flag | [PNG](https://onlygames.me/flags-png/bj/) · [CDN](https://www.freeflags.org/cdn/) · [CSS](https://www.freeflags.org/css/) · [Collections](https://www.freeflags.org/collections/) |
| National Anthem | [🎵 Listen & Download Benin National Anthem MP3](https://onlygames.me/national-anthems/bj/) |
| Statistics | [GDP](https://nationdata.org/gdp/country/ben) · [Population](https://nationdata.org/population/country/ben) — via [NationData.org](https://nationdata.org) |

## Browse by Department

| # | Department | Communes | Arrondissements | Villages | Link |
|---|----|----|----|----|------|
| 1 | Alibori | 6 | 41 | 229 | [Browse](divisions/alibori-bj01/) |
| 2 | Atacora | 9 | 47 | 384 | [Browse](divisions/atacora-bj02/) |
| 3 | Atlantique | 8 | 74 | 495 | [Browse](divisions/atlantique-bj03/) |
| 4 | Borgou | 8 | 43 | 269 | [Browse](divisions/borgou-bj04/) |
| 5 | Collines | 6 | 60 | 290 | [Browse](divisions/collines-bj05/) |
| 6 | Couffo | 6 | 51 | 372 | [Browse](divisions/couffo-bj06/) |
| 7 | Donga | 4 | 26 | 179 | [Browse](divisions/donga-bj07/) |
| 8 | Littoral | 1 | 13 | 82 | [Browse](divisions/littoral-bj08/) |
| 9 | Mono | 6 | 35 | 305 | [Browse](divisions/mono-bj09/) |
| 10 | Oueme | 9 | 51 | 503 | [Browse](divisions/oueme-bj10/) |
| 11 | Plateau | 5 | 29 | 223 | [Browse](divisions/plateau-bj11/) |
| 12 | Zou | 9 | 75 | 439 | [Browse](divisions/zou-bj12/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-department.json](data/all-department.json) | JSON | All 12 department records |
| [all-commune.json](data/all-commune.json) | JSON | All 77 commune records |
| [all-arrondissement.json](data/all-arrondissement.json) | JSON | All 545 arrondissement records |
| [all-village.json](data/all-village.json) | JSON | All 3,770 village records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-3 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-department.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['commune']} communes")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-department.json", "utf-8"));
console.log(`Total: ${data.length} departments`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=department, 2=commune, 3=arrondissement, 4=village |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{department-slug}/
divisions/{department-slug}/{commune-slug}/
divisions/{department-slug}/{commune-slug}/{arrondissement-slug}/
```

Villages are listed inline in each arrondissement's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-department links
- [Per-department data](docs/llms-full/) — Full data by department

## Citation

```
Benin Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/benin-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
- [FreeFlags.org](https://www.freeflags.org) — Free flag images for every country
- [Flag CDN](https://www.freeflags.org/cdn/) — Hotlink flag images directly
- [Flag CSS](https://www.freeflags.org/css/) — CSS flag sprites for web projects
- [Flag Collections](https://www.freeflags.org/collections/) — Curated flag image packs
