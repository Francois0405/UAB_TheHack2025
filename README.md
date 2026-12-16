# UAB WiFi Data Analysis — THE HACK! 2025

A university hackathon project exploring campus WiFi access-point and client snapshots through Python data analysis and geospatial visualisation. The team extended organiser-provided starter materials with exploratory plots and Folium heatmaps, and built a Flask dashboard prototype to present the analysis.

## Project work

- **Exploratory analysis:** the adapted notebook in `starter_kits/01_rookie_basic_analysis.ipynb` summarises access-point and client snapshots, including activity by hour, signal strength, network and band.
- **Geospatial visualisation:** generated Folium maps show access-point locations and selected time slices. Existing HTML maps are in `starter_kits/` and `web/templates/`.
- **Data helpers:** `starter_kits/utils/data_loader.py` contains loaders and summary helpers based on the challenge starter kit.
- **Dashboard prototype:** `web/` contains a Flask interface and API routes intended to present network metrics and embed maps. It is incomplete; some charts return hard-coded illustrative values, and the chatbot endpoint is a placeholder rather than an LLM integration.
- **Organiser materials:** `docs/`, `USAGE_GUIDE.md`, `starter_kits/` and `geolocation_package/` include challenge documentation, starter code and GIS data. These are supplied materials, not all team-authored implementation.

## Technology

Python, Pandas, NumPy, Jupyter, Flask and Folium, with organiser-provided geospatial data in GeoJSON.

## Data access

The full WiFi dataset was supplied for the event and is not included. The repository does contain anonymised sample snapshots and geolocation materials, whose redistribution permissions are not established. The sample data schema includes network/device identifiers and operational fields. **Do not promote this repository publicly until the data owner confirms permission.** See [DATA_PRIVACY_REVIEW.md](DATA_PRIVACY_REVIEW.md) for affected paths and field categories; it contains no sample values.

The analysis notebook expects snapshot folders such as `data/aps/` and `data/clients/`, which are not present in the checkout. Re-running the analysis requires authorised challenge data or adapting the input paths to permitted samples. Do not attempt to reverse anonymisation.

## Running the prototype

The project has no pinned, complete environment specification. Install the packages needed for the component you intend to explore (for example, Pandas/NumPy for the loaders, Jupyter for the notebook, and Flask for the dashboard). The Flask app currently imports functions from `init` that are not implemented in the repository, so the complete dashboard data flow is not operational. It is presented as a prototype rather than a finished analytics platform.

No automated test suite is included. The static heatmap files can be opened in a browser without starting the Flask app.

## Team and attribution

Team commits are by François Liraud ([Francois0405](https://github.com/Francois0405)) and Chenyu ([Chenyu244](https://github.com/Chenyu244)); the README records Chenyu's contribution to the web front end. Challenge brief, starter kit, sample data and geolocation package were provided by DTIC and the campus GIS service.

## License

No license file is included. The challenge materials describe educational-use restrictions for data; confirm the rights for code and supplied materials before redistribution.
