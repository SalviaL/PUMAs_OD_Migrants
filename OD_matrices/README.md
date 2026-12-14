# Final PUMA interstate flow matrices

Six ACS five-year windows ending 2016–2021. All matrices use the same 2,336 PUMA
IDs for rows (origin) and columns (destination), with nonnegative int64 values.

From the project root:

```python
import numpy as np
with np.load("OD_matrices/MuSCL_PUMA_mixed_finucan_2021.npz", allow_pickle=False) as data:
    flow = data["flow"]
    puma_ids = data["puma_ids"]
```

`puma_to_MIGPUMA` indexes the ordered MIGPUMA IDs included in the same archive.
`puma_STATE_owners` indexes `Index/STATE_index.csv` in the project root.
Node coordinates, full IDs and crosswalk fields are in `Index/PUMA_index.csv`.
All corresponding vector boundaries are in `Boundaries/`, in EPSG:5070.

`constraints/` contains the direct origin-MIGPUMA × destination-PUMA ACS point
estimates used by Finucan. Their rows/columns carry explicit geographic IDs.
The integer PUMA allocation preserves these constraints exactly; it therefore
also preserves PUMA inflows, MIGPUMA OD and STATE OD by construction. This is
not independent fine-OD validation. Origin-PUMA allocation remains inferred.

Only CONUS48+DC interstate movements are included. Same-state/self zero cells
are outside-scope placeholders. ACS five-year estimates are not cumulative
five-year mover counts. No fine-scale uncertainty intervals are provided.
See `manifest.json` for per-window filenames, totals and SHA-256 hashes.
