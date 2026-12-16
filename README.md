# UAB WiFi Dataset Analysis — UAB THE HACK! 2025

Hackathon project: exploration and visualisation of the UAB campus WiFi network (access points and connected devices).

- **Event:** UAB THE HACK!, 8–9 November 2025
- **Challenge provided by:** DTIC (UAB IT services), category *data analysis + AI/ML*
- **Status:** hackathon prototype, not maintained. The analysis notebook and the heatmaps work on a data sample; the web dashboard
  is incomplete (see [Status](#status-what-is-and-is-not-implemented)).

The original challenge statement (levels, evaluation criteria, field descriptions) is kept unchanged in
[`docs/CHALLENGE.md`](docs/CHALLENGE.md); the data dictionary is in [`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md).
Those texts are organiser material, not a description of what was built here.

## What the team built

| Part | Location | Description |
|---|---|---|
| Analysis notebook | `starter_kits/01_rookie_basic_analysis.ipynb` | Based on the organisers' *Rookie* starter notebook. It loads a sample of AP and client snapshots, summarises them, and plots busiest APs, activity by hour, signal strength, network (UAB vs eduroam) and band. A final cell extends it with a Folium heatmap over the geolocated APs. |
| Data loading helpers | `starter_kits/utils/data_loader.py` | `load_aps`, `load_clients`, `print_dataset_summary`, `get_top_aps` (from the starter kit). |
| Heatmaps | `starter_kits/heatmap_*.html`, `web/templates/heatmap*.html` | Static Folium maps: AP positions and client density at selected hours (04:00, 08:00, 09:00, 10:00, 11:00). Generated from the data, saved as HTML. |
| Web dashboard | `web/` | Flask app (`app.py`) with a single-page front end (`templates/index.html`, `static/`) that shows network figures and embeds the heatmaps. |
| Geolocation package | `geolocation_package/` | Provided by the campus GIS service: GeoJSON with the positions of 958 APs (ETRS89 and WGS84), field docs and three example scripts. |

## Status: what is and is not implemented

I read the code; I did not run it for this documentation.

**Works as far as the repository shows**

- Notebook analysis at the *Rookie* level: counts, top APs, hourly activity, signal and band distributions, one AP heatmap.
- Precomputed heatmap HTML files.

**Incomplete or placeholder**

- **The web app cannot load data from this repository.** `web/app.py` imports `app`, `init_data`, `get_network_data` and
  `analyze_data` from a module called `init`, but none of those functions are defined anywhere in the repository
  (`starter_kits/init.py` only imports libraries and the loader helpers). Without them the import fails, Flask falls back to
  an empty app and the data endpoints return their error branches. The missing module was probably never committed.
- **Dashboard figures are placeholders.** `/api/dashboard-data` hard-codes the device-type split (45/25/15/10/5 %), the
  repeater-status counts, "98.5 %" availability and "2.4 Gbps" bandwidth. They are not computed from the dataset.
- **The "chatbot" endpoint is a stub.** `/api/chatbot` returns a fixed success message; there is no language model or retrieval behind it.
- The heatmap routes read `templates/heatmap_APs.html` relative to the working directory, so they only find the files when the
  app is started from `web/`.
- The *Intermediate* and *Advanced* levels (mobility flows, anomaly detection, demand prediction, LLM/RAG, agents, digital twin)
  were suggestions in the challenge; **none is implemented**. The notebook's "Insights" section still contains the template prompts.
- No tests.

## Data

The full dataset (about 10 GB of AP snapshots and 3,205 client snapshots, April–July 2025, anonymised with HMAC-SHA256) belongs to
the UAB and was provided for the event only; it is **not** in this repository. The challenge rules say not to redistribute it and
not to try to reverse the anonymisation. `data/` contains two anonymised sample files (an AP snapshot and a client snapshot), and
`geolocation_package/data/` the AP coordinates.

> The notebook expects `data/aps/` and `data/clients/` folders of JSON snapshots, which are not present. To rerun it you need the
> organisers' data or to adapt the paths to the two sample files.

## Running it

Python 3.8+ (the challenge statement); the committed bytecode shows 3.11 and 3.14 were used.

```bash
pip install -r requirements.txt            # pandas, numpy, tqdm; plotting libraries are commented out
pip install matplotlib seaborn folium geopandas jupyter flask
jupyter notebook starter_kits/
```

`requirements.txt` was written for the organisers' anonymisation scripts and does not list the plotting, mapping or Flask packages,
so they are installed separately above. Versions were not recorded.

The geolocation package ships its own examples (`geolocation_package/examples/`, see its `QUICK_START.md`); I have not run them.

## Repository layout

```
docs/                 challenge statement and data dictionary (organisers)
data/                 two anonymised sample files
geolocation_package/  AP coordinates and examples (campus GIS service)
starter_kits/         notebook, helpers, generated heatmaps
web/                  Flask dashboard prototype
etc/                  event and UAB logos, evaluation criteria image
USAGE_GUIDE.md        organisers' guide to the dataset
```

## Authors

Team commits are by François Liraud ([Francois0405](https://github.com/Francois0405)) and Chenyu ([Chenyu244](https://github.com/Chenyu244)),
who wrote the web front end. The challenge text, starter kit, data and geolocation package were provided by DTIC and the campus GIS service.

## License

The challenge statement says the processing scripts are under the MIT licence, but the repository has no `LICENSE` file, and the
data belongs to the UAB for educational use at the event only. Treat the repository as all rights reserved until a licence file is added.
