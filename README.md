# curly-sniffle: Free Parking Finder data pipeline

DSP Group 3. This pipeline finds **free and time-limited off-street car parks** for visitors in a pilot of three Lake District towns: Windermere & Bowness, Ambleside and Kendal. It uses OpenStreetMap data, enriched with council open data.

Research question: *Can open, crowdsourced map data, enriched with council open data, reliably identify free and time-limited car parks for visitors to UK towns?*

## Quick start

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cd src
python -m fpf.pipeline              # rebuild outputs from the raw files in data/raw
python -m fpf.pipeline --fetch      # re-download OSM + council data first
python -m fpf.pipeline --all-towns  # include the 5 non-pilot candidate towns
cd .. && python -m pytest           # run the tests
```

If Overpass is down or blocked, add `--backend osm_api`. Even without it, the pipeline falls back to the OSM API automatically.

## What it does

| Step | Module | Output |
|---|---|---|
| 1. Ingest OSM `amenity=parking` per town bbox | `fpf/osm.py` | `data/raw/osm/<town>_<date>.json` |
| 1. Ingest council car parks | `fpf/council.py` | `data/raw/council/*.csv` |
| 2. Clean: standardise fee, maxstay, access and capacity; drop private and on-street parking; de-duplicate | `fpf/clean.py` | `osm_parking_clean.csv`, `cleaning_log.csv` |
| 3. Enrich: BNG to WGS84, nearest match within 120 m, fill unknown fees, flag conflicts, confidence tier, last verified | `fpf/enrich.py` | `car_park.csv` |
| 4. Profile: tag completeness, enrichment uplift | `fpf/profile.py` | `tag_completeness.csv`, `enrichment_summary.csv` |

Towns, bounding boxes and sources are set in `config/towns.toml`. To add a town, add a `[towns.<key>]` block and set `pilot = true`.

### Tariff classes (`fee_class`)

* **Free**: `fee=no` with no max stay
* **Time-Limited**: `fee=no` with a `maxstay`
* **Paid**: `fee=yes`, or fee only at certain times
* **Unknown**: no fee information from any source. These are never assumed to be free (risk register, item 1).

### Confidence tiers

* **High**: OSM and the council agree on the fee
* **Medium**: one source has a fee
* **Low**: no fee data, or OSM and the council disagree

## Docs

* [Data inventory (ID 8)](docs/data_inventory.md)
* [Pilot town selection](docs/pilot_town_selection.md)
* [ERD and architecture (ID 10 / 29)](docs/erd.md)
* [Dashboard tech stack (ID 10)](docs/tech_stack.md)
* [Design Review slides 7 & 9 content](docs/design_review_slides_7_9.md)

## Data licences and attribution

* Map data © OpenStreetMap contributors, available under the [Open Database Licence (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/). Derived car park data in `data/processed` is shared under the ODbL.
* South Lakeland District Council car park data, from [data.gov.uk](https://www.data.gov.uk/dataset/car-parks-in-south-lakeland), is used under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/). It contains Ordnance Survey data © Crown copyright and database right. This is a **2019 extract**. SLDC was replaced by Westmorland and Furness Council in April 2023, so re-check tariffs before relying on them.
* No personal data is stored. OSM `user`, `uid` and `changeset` fields are dropped at ingest.
