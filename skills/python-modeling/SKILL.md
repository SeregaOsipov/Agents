---
name: python-modeling
description: Runbook for Python workflows in environmental, atmospheric, and ocean modeling (WRF, ICON, PALM-4U, ROMS/COAWST, CAMS, CMEMS). Enforces environment activation via gogomamba, package management with mamba over pip, modern airblender.ocean replacements for deprecated pyROMS, daily 1-file-per-24h NetCDF handling with xarray, xoak, and netCDF4, and mandatory inline scientific rationale comments on physical approximations, grid/layer-thickness changes, and boundary closures.
---

# Python for Environmental & Atmospheric Modeling

This skill provides operational standards for developing and running Python workflows in atmospheric and environmental modeling on HPC clusters and cloud instances.

> [!CRITICAL]
> **DEDICATED ENVIRONMENT RULE (NO SYSTEM PYTHON):**
> **NEVER** use, install into, or modify the host OS system Python (`/usr/bin/python3`, `/usr/lib/python3*`, or `--user` installations under `~/.local` tied to system Python).
> All modeling tools, workflows, batch scripts, and Fortran/C Python extensions **MUST** run within a dedicated Conda/Mamba environment.
> The standard modeling environment is **`py312`**, initialized via `gogomamba` in `~/.commonrc`.

> **CRITICAL INSTRUCTION (Path Parameterization & Asking Rule):**
> Never hardcode user home paths or mounts. Use parameterized paths (`${HOME}`, `${SCRATCH}`, `${DATA_ROOT}`).
> If any required environment script, repository path, or directory is undefined or ambiguous, **prompt and ask the user** before proceeding.

---

## 1. Environment Activation (`gogomamba` & `py312`)

Always activate the designated scientific Python environment through the user environment loader:

```bash
# Sourcing environment and initializing mamba
source "${ENV_SCRIPT:-$HOME/.commonrc}"
gogomamba

# Target environment default is py312 (or activate project-specific env if needed)
mamba activate "${CONDA_ENV:-py312}"
```

### Slurm Jobs & Subshells
In batch scripts (`.slurm`, `.sh`) and Python subshells (`subprocess.run`), explicitly source the loader:

```bash
#!/bin/bash
source "${ENV_SCRIPT:-$HOME/.commonrc}"
gogomamba
mamba activate "${CONDA_ENV:-py312}"
```

---

## 2. Package Management: Mamba-First Policy

Environmental modeling relies on native C/Fortran shared libraries (`libnetcdf`, `eccodes`, `hdf5`, `proj`, `geos`). Mixing system pip can cause severe ABI incompatibilities and host contamination.

* **Dedicated Environments Only**: Environments reside under `${MINIFORGE_DIR:-${HOME}/apps/miniforge3}/envs/` or `${CONDA_ENVS_DIR}`. System Python must remain completely untouched.
* **Primary (`mamba`)**: Always install packages via conda-forge:
  ```bash
  mamba install -n "${CONDA_ENV:-py312}" -c conda-forge <package-name>
  ```
* **Secondary (`pip`)**: Only use `pip` if the package is unavailable on conda-forge or for compiling local repository extensions (e.g. `pyPDAF`, `mpi4py` against cluster Intel MPI):
  ```bash
  # ALWAYS ensure the dedicated environment is active before running pip
  mamba activate "${CONDA_ENV:-py312}"
  pip install --no-deps --no-build-isolation -e .
  ```
* **No ad-hoc virtualenvs**: Do not create throwaway virtualenvs or pip user-installs in `$HOME/.local`.

---

## 3. Core Geospatial & Modeling Libraries

### `xarray` (Primary Data Model)
* Use `xarray.Dataset` / `DataArray` for all NetCDF and GRIB operations.
* Preserve CF conventions, coordinates (`lat`, `lon`, `time`, `level`), and staggered grid coordinates (`bottom_top_stag`, `south_north_stag`).
* Use `dask` chunking when dealing with large 3D/4D atmospheric fields (e.g. 137 vertical model levels from CAMS or high-resolution ICON grids):
  ```python
  import xarray as xr
  ds = xr.open_dataset(nc_path, chunks={"time": 1, "level": 10})
  ```

### `xoak` (Unstructured & Curvilinear Indexing)
* Standard rectilinear xarray indexing fails on irregular grids (WRF 2D `XLAT`/`XLONG`, ICON geodesic triangular cells, satellite swaths like TROPOMI).
* Use `xoak` with KD-tree / BallTree indexes for fast spatial lookups:
  ```python
  import xoak
  ds = xr.open_dataset(wrf_or_emissions_path)
  ds.xoak.set_index(["XLAT", "XLONG"], "sklearn_geo_balltree")
  ```

### Direct I/O & Formats
* **NetCDF4**: `netCDF4.Dataset` for in-place binary mutations (e.g. `airblender` updating `wrfinput`/`wrfbdy`).
* **GRIB / GRIB2**: `eccodes` and `cfgrib` (or `wgrib2` CLI for batch preprocessing).
* **Regridding**: `scipy.interpolate` (`RectBivariateSpline`, `interp1d`) and CDO (`cdo-python` or `cdo remapcon`).

---

## 4. Workspace Repositories & Package Installation

`AirBlender` (`airblender`) is a standalone installable package with zero `ClimPy` or `wrf-python` runtime dependencies. When referencing source checkouts via environment variables:

| Variable | Description | Default / Example Location |
| :--- | :--- | :--- |
| `$AIRBLENDER_DIR` | Unified atmosphere/chemistry/ocean coupler & donor fetcher (`cams2wrf`, `merra2wrf`, `emac2wrf`, `cams2wps`, `wrf2palm`, `cams2icon`, `build-roms-grid`, `fetch-ocean`, `prep-roms-icbc`, `prep-roms-nest`, `prep-roms-frc`, `prep-roms-tides`, `fetch-*`) | `${HOME}/workspace/AirBlender` |
| `$CLIMPY_DIR` | ClimPy utilities library (optional, e.g. ICON namelist tools) | `${HOME}/workspace/ClimPy` |

Install `airblender` editable in your mamba env (`pip install --no-deps --no-build-isolation -e "${AIRBLENDER_DIR}"`, or `"${AIRBLENDER_DIR}[fetch]"` when donor download dependencies are needed) and run via CLI or Python API:
```bash
airblender fetch-cams ...
airblender fetch-merra2 --preset wrfchem ...   # presets: wrfchem | zittis_aot
airblender cams2wrf ...
```

### Ocean Modeling Standards (`py312`, `copernicusmarine`, & `1 File = 24 Hours`)
* **Avoid legacy `ESMG/pyroms` on Python 3.12:** `pyroms` relies on removed `numpy.distutils` (PEP 632) and fragile `libgridgen`/`scrip` binaries. Use **`airblender.ocean`** (`scipy`, `netCDF4`, `xarray`, `copernicusmarine` installed via `mamba`) for region-agnostic curvilinear grids, connected-basin masking, `EOT20` tidal harmonics, `CMEMS/HYCOM/RTOFS` IC/BCs, and `ROMS2ROMS` nesting.
* **Strict `1 File = 24 Hours` Output Slicing:** All daily ocean donor slices (`OCEAN_<provider>_YYYYMMDD.nc`), raw ROMS `ocean_{qck,his,avg}_*.nc` streams (`NDEFQCK == NDEFHIS == NDEFAVG == NRST == 86400 / DT`), and post-processed CF-1.8 NetCDFs (`roms_<domain>_YYYYMMDD.nc`) enforce `1` UTC calendar day per file.

---

## 5. Platform-Independent Configuration Architecture

Python modeling frameworks should strictly separate scientific domain definitions from cluster platform infrastructure:

1. **Model Configuration (`config/models/*.yaml`)**: Contains domain dimensions, physics options, chemical mechanisms, cycle dates, and relative input paths.
2. **Cluster Platform Configuration (`config/clusters/*.yaml`)**: Contains cluster filesystem mounts (`scratch_dir`, `data_dir`), Slurm scheduler specifications (partitions, node counts, tasks per node), environment module activations, and MPI runtime flags (`I_MPI_DEBUG` vs `UCX_NET_DEVICES`).
3. **Unified Loader (`config_loader.py`)**: Merges model and cluster YAMLs at runtime, injecting platform base paths into `${SCRATCH}` and `${DATA_DIR}` so the scientific model configuration remains 100% cloud- and platform-agnostic.

---

## 6. Publication Figure Standards (Nature Guidelines)

When generating figures intended for journal submission (Nature / Nature Portfolio style):

1. **No Main / Super Titles**:
   * **Never** include a main figure title or `fig.suptitle(...)` / `ax.set_title(...)` for the overall figure canvas.
   * Titles and detailed explanations belong strictly in the figure caption within the manuscript text.

2. **Panel Labeling**:
   * Multi-panel figures should label subpanels with lowercase letters: `a`, `b`, `c`, `d`, etc. (e.g., `(a)`, `(b)` or `a`, `b` anchored in the upper-left corner of each panel).
   * Panel titles should be unbolded, concise, and minimal.

3. **Geospatial Context & Backgrounds**:
   * For domain maps, observation swaths, and cruise tracks, include realistic surface reflectance backgrounds (e.g., NASA GIBS MODIS Aqua L3 Surface Reflectance or BlueMarble) to ground models in real-world geography.
   * Coordinate axes, coastlines, and national borders should use subtle, high-contrast line styles (e.g. white or thin dark lines) over satellite imagery.
   * **Cartopy Reprojection Resolution & Ordering**: Cartopy's `GeoAxes.imshow` defaults `regrid_shape` to 750 pixels and internally queries `ax.get_extent()` to define the target warp bounds. If `ax.set_xlim` and `ax.set_ylim` (or `ax.set_extent`) are not established **before** `ax.imshow(...)`, Cartopy regrids across the default hemispheric extent (~38,000 km), wasting >95% of the pixel density outside the modeling domain. Always set domain limits on the axes *before* `ax.imshow(...)`, specify `regrid_shape=4000`, and use `interpolation='lanczos'` to preserve full native resolution without quality loss.

4. **Colorbars & Layout**:
   * Colorbars must be strictly contained within individual panel bounds (never span wider than the panel width or create trailing white gaps).
   * Explicitly display both variable name and units (e.g. `Emissions [kg / h]`, `Relative Change`).
   * Diverging colorbars must center neutral/white at 0 (for differences) or 1.0 (for ratios/scaling factors).

5. **Export & Resolution**:
   * Minimum resolution: 300 DPI for raster (`.png`), or export as vector (`.pdf`, `.svg`).
   * Always save with `bbox_inches='tight'`.
   * Standard typography: Helvetica/Arial or sans-serif, 7–9 pt for ticks, legends, and labels; 9–10 pt for panel identifiers.

---

## 7. Scientific Rationale & Physical Context in Code Comments

Scientific modeling code is often revisited months later during paper revisions or inversion debugging. When writing or modifying scientific Python code (observation operators, vertical regridding, emission injection, QA filtering, unit conversions), **always explain the physical/mathematical WHY inline next to the implementation**, not merely *what* the syntax does.

Specifically, inline comments and docstrings **MUST** document:

1. **Physical Assumptions & Boundary Closures**:
   * Whenever code modifies vertical layer thickness (`dP`, `dz`), clamps model bounds (`p_top`, `PSFC`), or applies stratospheric/lateral/surface closure (e.g., filling layers above `p_top = 50 hPa` with satellite a-priori so `A_l * (x_mod - x_a) = 0`, or extending PBL concentration when `P_sfc^{sat} > P_sfc^{mod}`), explain why that choice preserves mass/closure and what happens if omitted.
2. **Primary Literature, Constants & Unit Equations**:
   * Cite PUM/ATBD document IDs, section/equation numbers, or physical standards alongside formulas (e.g., `SRON-S5P-LEV2-MA-001 Sec. 9.1.1 / 8.4.1`, CIPM-2007 `M_dry = 28.96546e-3 kg mol-1`), and explicitly state units (`mol m-2`, `mol m-3`, `ppmv`, `Pa`).
3. **Intensive vs. Extensive Quantities**:
   * Document whether a variable is **intensive** (`VMR`, `q_v`, concentration per unit air) or **extensive** (layer mass `dP/g`, `dry_air_subcolumns`, `DV`), and state why conservative overlap integration vs. weighted averaging is required.
4. **Algorithmic & Experimental Tradeoffs (CLI Flags / Options)**:
   * When exposing switches that alter physical assumptions (e.g., `--dvair_source {tropomi,wrf}`), document both in the script comments and CLI `--help` which option is physically preferred for reference comparisons vs. sensitivity studies, and why.

