---
name: coawst-roms
description: >-
  Use this skill when compiling, configuring, nesting, executing, or debugging
  COAWST (v3.9+) and Rutgers ROMS (v4.3+) ocean and regional coastal forecast
  models. Covers Intel oneAPI (mpiifx) compilation, shallow-shelf LIMIT_BSTRESS
  stability patches, routine region-agnostic grid/15" bathymetry/GSHHS_f_L1
  vector shoreline masking/EOT20 tide/ECMWF-0.1° forcing/IC-BC generation via
  airblender.ocean & oper_forecast.cli build-roms-grid, CMEMS/HYCOM/RTOFS global
  donor waterfalls, 1-way barotropic/baroclinic split ROMS2ROMS nesting (1 km
  basin parent -> 250 m shelf child without tidal double-counting), Qout vs Hout
  vs Aout output streams (strict 1 file = 24 hours), autonomous systemd runs,
  compute-lock serialization, starred demo cycles, and Dusty Earth WebGL
  export. All paths are parameterized; ask the user for any missing paths.
---

# COAWST / ROMS Operational Ocean Modeling Runbook

Operational runbook for **COAWST (`v3.9`+, `DOI-USGS/COAWST`)** and bundled **Rutgers ROMS (`v4.3`)** offline regional & nested coastal ocean forecasting (`1 km` basin parents $\rightarrow$ `250 m` coastal shelves) and future online WRF/SWAN coupling.

> **CRITICAL AGENT INSTRUCTION (Path Parameterization & Interactive Disambiguation):**
> All paths in this runbook are parameterized (`${VAR}`). **Never hardcode workstation- or user-specific directories** (such as `/home/username` or fixed `/scratch` mounts).
> Verify that `${COAWST_ROOT}`, `${ROMS_WORK_DIR}`, `${OCEAN_DATA_DIR}`, `${AIRBLENDER_DIR}`, `${OPER_FORECAST_DIR}`, `${DUSTY_EARTH_DIR}`, and `${NETCDF_FORTRAN_ROOT}` are defined in config or environment; **if any required path is missing or ambiguous, prompt and ask the user** before executing.

---

## Environment Variables & Path Glossary

| Variable | Description | Typical / Parameterized Location |
| :--- | :--- | :--- |
| `${COAWST_ROOT}` | `DOI-USGS/COAWST` source & build tree (`main`, ROMS 4.3 + `varinfo.yaml`) | `${HOME}/Models/COAWST` |
| `${NETCDF_FORTRAN_ROOT}` | Intel oneAPI compiled NetCDF-4 / HDF5 / NetCDF-Fortran prefix | `${HOME}/WRF_LIBS/intel` |
| `${ROMS_WORK_DIR}` | Scratch root for cycle `run/` workspaces & daily `output/${CYCLE_ID}/` CF files | `${WORK_DIR}/ROMS_run/operational_forecast` |
| `${OCEAN_DATA_DIR}` | Cached ocean static grids, `15"` `ETOPO 2022` / `GEBCO` & `SRTM30+` bathymetry, `GSHHS_f_L1` coastlines, `EOT20` tides, `HYCOM`/`CMEMS`, & `ECMWF 0.1°` forcing | `${DATA_DIR}/Ocean` |
| `${OPER_FORECAST_COMPUTE_LOCK}` | Shared workstation compute mutex serializing heavy CPU/MPI runs across atmo & ocean contours | `/tmp/oper_forecast_compute.lock` |
| `${AIRBLENDER_DIR}` | Coupler repository containing `airblender.ocean` (`roms_grid`, `roms_icbc`, `roms_nest`, `roms_frc`, `roms_tides`, `ocean_fetch`) | `${HOME}/PycharmProjects/AirBlender` |
| `${OPER_FORECAST_DIR}` | Pipeline orchestrator (`config/models/roms_*.yaml`, `scripts/run_roms_forecast.sh`, `config/roms/patches/`) | `${HOME}/Models/operational-forecasting` |
| `${DUSTY_EARTH_DIR}` | Interactive WebGL visualizer exporter (`dusty-export` / `dusty.cli`) | `${HOME}/Models/dusty-earth` |

---

## 1. Compiling COAWST v3.9 / ROMS 4.3 with Intel oneAPI (`mpiifx`)

Legacy `COAWST v3.7` (`Linux-ifort.mk`) fails under Intel oneAPI `2025+/2026+` because `ifort` was retired in favor of LLVM **`ifx` / `mpiifx`**. Use upstream `DOI-USGS/COAWST` with archived patches under `${OPER_FORECAST_DIR}/config/roms/patches/`:

1. **Compiler Fix (`Compilers/Linux-ifx.mk` <- `Linux-ifx.patch`):**
   - Replace `mpifort` / `mpiifort` with `mpiifx` (`USE_MPIF90=on`), preserving NetCDF-4 / HDF5 `DEFLATE` flags.
2. **Shallow-Shelf Stability Fix (`ROMS/Nonlinear/set_vbc.F` <- `set_vbc_limit_bstress.patch`):**
   - Upstream COAWST gates bottom stress limiting behind `#ifdef WET_DRY`, causing explicit step-by-step velocity reversal blowups when `UV_LOGDRAG` (`Zob = 0.004 m`) acts on shallow `3.5–5 m` tidal flats.
   - Patch `set_vbc.F` to enable `#if defined WET_DRY || defined LIMIT_BSTRESS` so `LIMIT_BSTRESS` caps bottom stress magnitude at `0.75 * Hz / dt * |u|` standalone without requiring `wetdry_mask_*` NetCDFs.
3. **Universal Zero-Recompile Offline Header (`Projects/Operational_ROMS/roms_operational.h`):**
   - Because ROMS 4.3 sets grid dimensions (`Lm, Mm, N`), `LBC(...)`, advection (`Hadvection, Vadvection`), vertical stretching, `Zob`, and I/O at **runtime in `ocean.in`**, compile only **two** universal binaries via `build_roms_oper.sh`:
     - **`coawstM_oper_tides`**: for basin parents (`tides: true`, defines `-DOPER_TIDES` -> `SSH_TIDES`, `UV_TIDES`, `ADD_FSOBC`, `ADD_M2OBC`, `RAMP_TIDES`), plus `UV_LOGDRAG`, `DRAGLIM_DAVIS`, `LIMIT_BSTRESS`, `OMEGA_IMPLICIT` (Shchepetkin 2015 Courant-adaptive implicit vertical advection preventing steep-sill vertical CFL blowups), `GLS_MIXING` (`KANTHA_CLAYSON`, `N2S2_HORAVG`, `RI_SPLINES`), `BULK_FLUXES` (`LONGWAVE_OUT`, `COOL_SKIN`, `WIND_MINUS_CURRENT`, `ATM_PRESS`, `EMINUSP`, `SOLAR_SOURCE`), `AVERAGES`, `HDF5`/`DEFLATE`.
     - **`coawstM_oper_notides`**: identical physics **without `-DOPER_TIDES`**, mandatory for nested child domains (`tides: false`) receiving parent tidal sea level and transports via `ocean_bdy.nc` so tides are **never double-counted**.

---

## 2. Region-Agnostic Preprocessing (`airblender.ocean`) & `1 File = 24 Hours`

Deploying ROMS to any region requires **one YAML** (`config/models/roms_<region>.yaml`, e.g., with `bathy_file: "auto"`, `coastline_file: "auto"`) and zero Fortran edits:

1. **Routine New-Region Grid, `15"` Bathymetry & `GSHHS_f_L1` Vector Masking (`oper_forecast.cli build-roms-grid` / `airblender build-roms-grid`):**
   - Run `python -m oper_forecast.cli build-roms-grid --config "${OPER_FORECAST_DIR}/config/models/roms_<region>.yaml" [--force]` standalone (parallel to WRF `run-geogrid` / ICON `fetch-zonda`), or let `setup-workspace` / `prep-icbc` / `run_roms_forecast.sh` build it automatically when missing or whenever YAML `lat_min..lon_max` / `dx_km` changes (`_cached_grid_matches` invalidation).
   - **3-Tier Global Bathymetry Waterfall (`ensure_bathymetry_file`):**
     1. **Tier 1 (`15"`, `~450 m`):** NOAA NCEI `ETOPO 2022 v1 15s` OPeNDAP tiles (`surface_elev_netcdf`).
     2. **Tier 2 (`15"` Fallback):** Ifremer `GEBCO 2021` `15s` ERDDAP (`gebco2021.nc`).
     3. **Tier 3 (Coarse Fallback):** PacIOOS `SRTM30+` `30s` ERDDAP.
     - Automatically scans regional caches first and writes bbox-keyed `etopo2022_15s_<la0>_<la1>_<lo0>_<lo1>.nc` files without ever overwriting an existing different-region archive.
   - **Full-Resolution Vector Shoreline Mask (`GSHHS_f_L1.shp`, `~50 m`):** `ensure_coastline_shapefile` auto-downloads/caches `GSHHS` full-resolution (`f/GSHHS_f_L1.shp`) land polygons and `compute_vector_ocean_mask` tests grid vertices (`shapely.prepared` STRtree) against true land polygons, clamping shallow intertidal sea pixels to `hmin` (`3.5–5.0 m` instead of mis-masking shallow shoals/harbors as land, cutting `250 m` coastal mask error by `~20×` vs coarse `SRTM30+` elevation thresholding).
   - Smooths slope stiffness to `rx0 <= 0.22` (`0.20` on coastal nests) and runs `clean_connected_ocean_mask` (**BFS flood-fill from active `open_boundaries` + dead-end pocket & exposed open-boundary corner pruning**).
   - *Critical safeguard:* Disconnected coastal dead-end lagoons under `EMINUSP` evaporate to runaway salinity (`>800,000 PSU`) if not pruned.
2. **Vertical Coordinates (`vgrid.py`):**
   - Keep `THETA_B = 0.1` (`Vtransform = 2, Vstretching = 4`) rather than overly compressed bottom layers (`THETA_B = 2.0`) on shallow `3.5–5 m` flats so `Hz[0]` remains numerically safe under `UV_LOGDRAG`.
3. **Global Donor IC/BC Waterfall (`airblender fetch-ocean` + `prep-roms-icbc`):**
   - **Priority 0 (Operational cycles):** Warm-start `ocean_ini.nc` from previous cycle's finite `ocean_rst.nc` (`warm_restart: true`) with an automatic **wet-cell sanity check (`min(salt_wet) < 5.0 PSU` or non-finite values reject the stale restart and fall back to cold start so upgraded grids/masks never inherit zero-salinity dry cells)**.
   - **Global Cold-Start & Boundary Waterfall (`icbc_provider: "auto"`):**
     1. **Tier 1:** `cmems_glo12` (`copernicusmarine` API — activated automatically whenever `~/.copernicusmarine/.copernicusmarine-credentials` or `COPERNICUSMARINE_SERVICE_USERNAME`/`PASSWORD` exists; best thermohaline accuracy).
     2. **Tier 2 (Keyless Default):** `hycom_espcd` (`HYCOM ESPC-D-V02` via `tds.hycom.org`).
     3. **Tier 3 (Keyless Backup):** `noaa_rtofs_s3` (`s3://noaa-nws-rtofs-pds`).
4. **Surface Forcing & Tides (`prep-roms-frc`, `prep-roms-tides`):**
   - `roms_frc.py`: Uses keyless **ECMWF IFS `0.1°` OpenData S3 Byte-Range** (`10u, 10v, msl, 2t, 2d, ssr, strd, tp`, de-accumulating radiation/precip fluxes and ensuring `South -> North`, `West -> East` monotonic axes) so ocean forecasts start without waiting on atmospheric CAMS/WRF cycles.
   - `roms_tides.py`: Extracts 8 primary `DGFI-TUM EOT20` tidal constituents (`M2, S2, N2, K2, K1, O1, P1, Q1`) with exact `set_tides.F` phase/ellipse conventions (`amplitude` converted `cm -> m`, zeroed on land).
5. **1-Way Offline `ROMS2ROMS` Nesting (`airblender prep-roms-nest` / `roms_nest.py`):**
   - Driven by `nesting: {enabled: true, parent_config: ..., bdy_interval_minutes: 30}` (`tides: false` on child):
   - Crops parent `ocean_his` / `ocean_qck` spatially to child bbox + margin, rotates parent staggered `u/v` onto `RHO` geographic `(east, north)`, flood-fills coastal land cells, and applies a **barotropic/baroclinic split** — interpolating high-frequency (`30-min`) `(zeta, ubar, vbar)` from parent `ocean_qck` while linearly bracketing 3D `(temp, salt, u, v)` from `3-hourly` parent `ocean_his` and matching the vertical integral of `(u_bdy, v_bdy)` identically to parent barotropic transport.
6. **Stream Roles (`Qout` vs `Hout` vs `Aout`) & Standing `1 File = 24 Hours` Rule:**
   - **`Qout` (`ocean_qck_*.nc`, `wrt_quick.F`):** High-frequency (`10-min`, `qck_interval_minutes: 10`) instantaneous 2D surface fields (`temp_sur, salt_sur, zeta`) plus Fortran-rotated **`u_sur_eastward, v_sur_northward` at `RHO`-points** (`~1/30th` size of 3D `Hout`, `<1.5%` I/O overhead).
   - **`Hout` (`ocean_his_*.nc`):** `3–6 hourly` full 3D staggered C-grid snapshots required for subsurface budgets and **parent-to-child nesting**.
   - **`Aout` (`ocean_avg_*.nc`):** `24-hour` time-averaged 3D+2D daily means.
   - Always keep `NDEFQCK == NDEFHIS == NDEFAVG == NRST == 86400 / DT` (`1` calendar day per raw and CF file), and ensure `DT` evenly divides `10 min`, `1 h`, `6 h`, and `24 h` (e.g. `DT = 30 s`, `20 s`, or `75 s`).

---

## 3. Execution, Operational Cascade & Visualization Integration

* **Multi-Domain Cascade (`scripts/run_roms_forecast.sh`):**
  - Default operational cascade: `roms_arabian_gulf_1km.yaml` (`1 km` Gulf + Oman parent, `6×4 = 24` ranks, `DT = 30 s, NDTFAST = 30`, `3h` `Hout`, `10-min` `Qout`) $\rightarrow$ `roms_qatar_250m.yaml` (`250 m` full Qatar Peninsula child, `4×6 = 24` ranks, `DT = 15 s, NDTFAST = 20, VISC2 = 12.5`, `tides: false`, `30-min` nested BCs, `10-min` `Qout`) $\rightarrow$ `openoil` 3D preparedness scenarios.
  - **Compute-Lock Serialization & Resumability:** Runs serialized via `${OPER_FORECAST_COMPUTE_LOCK}` (`flock`) at native `24` cores (`ROMS_YIELD_ACTIVE=1` available for optional `6`-rank co-execution), protected by `${ROMS_LOCK_FILE}` (`/tmp/oper_roms_forecast.lock`, supporting `--wait-lock` for queued historical backfills), `TimeoutStartSec=172800` (48h) in `${OPER_FORECAST_DIR}/systemd/oper-roms-forecast.service`, `oper-roms-forecast.timer` (`09:30` & `11:30 UTC` daily), and idempotent `ROMS: DONE` resume in `roms.log` (jumping straight to `postproc-roms`).
  - **Retention & Starred Demo Cycles (`★`):** `ROMS_RETENTION_CYCLES` (`3` by default) prunes old cycles automatically via `compute_cycles_to_prune`, exempting any cycle pinned with `of star <CYCLE>` (`starred_cycles.json`).
* **Incremental Portal & Dusty Earth Coexistence:**
  - `oper_forecast.cli postproc-roms` writes daily `1 file = 24h` CF-1.8 NetCDFs (`roms_<domain>_YYYYMMDD.nc`).
  - `run_roms_forecast.sh` calls `generate_portal_products.py --merge-products` + `dusty.cli --merge-models` **immediately after each completed domain** (publishing the `1 km` Gulf without waiting hours for `250 m` Qatar / `OpenOil`, and coordinating `pgrep` locks so concurrent atmospheric exports never collide on `manifest.json`), exporting `10-min` `float32`/`uint16` WebGL fields across multiple coarse-to-fine `roms` domains (`min_auto_zoom: 0.0` on parent Gulf $\rightarrow$ `7.8 / 7.3` hysteresis switch onto `250 m` Qatar).
