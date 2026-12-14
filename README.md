# Interstate migrants at PUMA level

Choose **visualization.ipynb** for static Matplotlib maps or
**visualization_plotly.ipynb** for interactive Plotly maps. Both include rendered
examples and use the same bundled data. Run either notebook from this folder to
explore a different ACS window, Top-K, or origin/destination STATE FIPS.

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

## Interactive Plotly notebook and offline HTML

Open `visualization_plotly.ipynb` in JupyterLab and **Run All** for PUMA hover
values, zoom/pan, and directed Top-K corridors. It uses the same `YEAR`, `TOP_K`,
`ORIGIN_STATE` and `DESTINATION_STATE` parameters as the Matplotlib version.

```bash
jupyter lab visualization_plotly.ipynb
```

Plotly 6.3.0 is included in `requirements.txt`. Maps use local geometries and a
white background, without online basemaps, tile servers or API keys. A
WebGL-capable browser is required. Geometry is simplified to 500 m for display
only; the supplied full-resolution boundaries and flow values are unchanged.

Run the notebook locally to enable interactive outputs; only trust notebooks
whose contents you have reviewed. GitHub's static notebook preview does not run
interactive JavaScript. Each map also exports a standalone HTML into `figures/`
with Plotly and the geographic data embedded. Download and open these files in
a browser to interact without Jupyter, Python or an internet connection.

Pre-generated 2017-2021 examples are included:

- `plotly_PUMA_marginals_2021.html`: national PUMA inflow and outflow.
- `plotly_top200_corridors_2021_all_all.html`: Top-200 interstate corridors.
- `plotly_top1000_corridors_2021_all_all.html`: Top-1,000 interstate corridors.

These HTML files are fixed examples; change parameters and rerun the notebook
to generate other views. The original Matplotlib notebook remains available for
static viewing and paper-style figures.

## Downloading the complete dataset

The full-resolution GeoPackage boundaries are stored with **Git LFS**. With Git
and Git LFS installed, obtain the complete project using:

```bash
git lfs install
git clone https://github.com/SalviaL/PUMAs_OD_Migrants.git
cd PUMAs_OD_Migrants
git lfs pull
```

If downloading a ZIP instead, check that `Boundaries/*.gpkg` contains actual
GeoPackage files rather than small text LFS pointers. If it contains pointers,
use the clone procedure above before running the notebook. The notebook uses
only relative paths; keep the directory structure intact.
