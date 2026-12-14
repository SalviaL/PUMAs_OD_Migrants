# Interstate migrants at PUMA level

Open **visualization.ipynb** for an already-rendered example. Run it from this
folder to explore a different ACS window, Top-K, or origin/destination STATE FIPS.

```bash
python -m pip install -r requirements.txt
jupyter lab visualization.ipynb
```

- `OD_matrices/`: six final 2,336×2,336 integer OD matrices and their mixed-scale constraints.
- `Boundaries/`: PUMA, MIGPUMA and STATE GPKG layers, all EPSG:5070. Full geometries are retained.
- `Index/`: canonical ID tables; PUMA coordinates are interior representative points in EPSG:5070.
- `figures/`: optional previews produced when preparing the notebook, not required inputs.

Every project/data reference is relative to this folder. No original processing
project, server, online basemap, API, credentials or external script is required.
Python and the listed libraries are software dependencies; raw PUMS/NLCD are not needed.

The notebook displays national PUMA inflow/outflow with a shared P95 color scale,
then a Top-K directed corridor map and its top-ten table. Set YEAR to a window end
year (2016–2021), TOP_K to a positive integer, and optional ORIGIN_STATE and
DESTINATION_STATE to two-digit FIPS strings (e.g. 06 and 32 for CA→NV).

These are MuSCL model allocations calibrated to observed origin-MIGPUMA ×
destination-PUMA point estimates. PUMA inflows and aggregate MIGPUMA/STATE OD
are exact constraints, not independent validation. Origin-PUMA allocation remains
modeled. Only CONUS48+DC interstate routes are included; same-state/self cells
are outside-scope placeholders. Five-year ACS estimates are not cumulative
five-year mover counts. No fine-scale uncertainty intervals are provided.

## Plotly alternative

Open `visualization_plotly.ipynb` and Run All for polygon hover values, zoom/pan,
and directed Top-K corridors. It shares the same local inputs and parameters.
Plotly 6.3.0 is included in the dependency list. MapLibre uses a white background:
there are no online tiles, API keys or remote geographic assets. A WebGL-capable
browser is needed. Display geometry is simplified to 500 m by default, without
changing the shipped boundaries or matrix values.

Each Plotly cell also saves a **standalone, offline HTML** under `figures/`, with
Plotly itself embedded. Open these HTML files directly if the notebook viewer
does not execute interactive HTML. The Matplotlib notebook remains available
for static viewing and paper-style figures.
