# Monthly Water Balance - GEE
 
## Notebook Summary

- **File:** `Monthly_Water_Balance-GEE.ipynb`
- **Purpose:** Compute and visualize a basin-scale water balance using Google Earth Engine (GEE). The notebook runs a simple water-balance model over a user-selected HydroBASINS basin and a point of interest, producing time-series and spatial summaries.
- **Key features:**
	- Interactive map (via `geemap`) to select a basin and point of interest from HydroBASINS.
	- Uses TerraClimate (`IDAHO_EPSCOR/TERRACLIMATE`) inputs (precipitation, PET, runoff) and custom assets for water-holding capacity and recession constants.
	- Implements a monthly water-balance iteration (via `otherfunctions.water_balance`) to compute variables such as effective precipitation, AET, soil storage, percolation, baseflow and water yield.
	- Produces point-level `pandas` dataframes, annual and monthly spatial composites, plots, and video thumbnail URLs for visual inspection.
- **Requirements:**
	- Python packages: `earthengine-api`, `geemap`, `pandas`, `matplotlib` and supporting IPython widgets (see [Tested environment](#tested-environment) for the exact versions used).
	- The helper module `otherfunctions` (provides `water_balance`, `ee_array_to_df`, `determine_period`).
	- An authenticated GEE account and access to the `ee-jvg` project assets used in the notebook.
- **How to run (high-level):**
	1. Authenticate and initialize GEE in the notebook (`ee.Authenticate()` then `ee.Initialize(project='ee-jvg')`).
	2. Open the interactive map and click a basin/point of interest (required before continuing).
	3. Set the analysis period and warm-up years, then run the cells sequentially.
	4. Inspect resulting dataframes, plots, and exported image collections/video thumbnails.
- **Notes & caveats:**
	- The notebook includes a `SystemExit` guard that stops execution until a basin/point is selected interactively.
	- A warm-up period (recommended ~5 years) is advised for model equilibration.
	- Converting large multi-year results to a point dataframe can fail for very long simulations (the notebook warns about ~>11 years monthly output causing large data retrievals).
	- **Based on:** Implementation of the Thornthwaite-Mather procedure to map groundwater recharge — Google Earth Engine community tutorial: https://developers.google.com/earth-engine/tutorials/community/groundwater-recharge-estimation

## Tested environment

The notebook was developed and run on Windows with **Python 3.11.11**, in a conda environment cloned from ArcGIS Pro's default environment (`arcgispro-py3-clone`). Package versions:

| Package | Version | Used for |
|---|---|---|
| `earthengine-api` | 1.5.20 | GEE access (`import ee`) |
| `geemap` | 0.35.3 | Interactive map |
| `ipyleaflet` | 0.20.0 | Map click handling (basin / point selection) |
| `ipywidgets` | 8.1.5 | Interactive widgets |
| `pandas` | 2.3.0 | Dataframes (`otherfunctions.ee_array_to_df`) |
| `numpy` | 1.26.4 | Dependency of `pandas` / `matplotlib` |
| `matplotlib` | 3.9.4 | Plots |
| `python-dateutil` | 2.9.0.post0 | Month counting (`otherfunctions.calculate_months`) |
| `ipykernel` | 6.29.5 | Jupyter kernel |
| `jupyterlab` | 4.2.5 | Notebook interface |

To reproduce these versions in a new environment:

```bash
pip install earthengine-api==1.5.20 geemap==0.35.3 ipyleaflet==0.20.0 ipywidgets==8.1.5 \
    pandas==2.3.0 numpy==1.26.4 matplotlib==3.9.4 python-dateutil==2.9.0.post0 \
    ipykernel==6.29.5 jupyterlab==4.2.5
```

Newer versions will probably work, but these are the ones the notebook was tested with.

