---
name: hermes
description: >-
  Use this skill when configuring, preprocessing, executing, or debugging the HERMESv3_GR (High-Elective Resolution Modelling Emission System) anthropogenic and biomass-burning emission modeling system and preparing gridded/point emission datasets (EDGAR GHG/AP/VOC, CAMS-GFAS, CAMS-GLOB-SHIP, OMI-HTAPv2, Wiedinmyer, Caseiro, Bourtsoukidis, IASI) for WRF-Chem (including RADM2/MADE-SORGAM + CO2/CH4). All paths are parameterized; ask the user for any missing paths.
---

# HERMESv3_GR Emission Inventory Generation Runbook

This skill documents the end-to-end operational workflow for downloading raw inventories, preprocessing them to CF-1.6 NetCDF inputs, configuring speciation and temporal/vertical profiles, and running MPI-parallel **HERMESv3_GR** to generate WRF-Chem `wrfchemi` / `HERMESv3_*.nc` emission files.

> **CRITICAL AGENT INSTRUCTION (Path Parameterization & Interactive Disambiguation):**
> All paths in this runbook are parameterized. **Do NOT assume hardcoded user paths or cluster mounts.**
> Verify `${EMISSIONS_REPO}`, `${EMISSIONS_DATA_ROOT}`, `${HERMES_WORK_DIR}`, and `${CONDA_ENV}` from the active config (`config.yaml`), environment variables, or user prompt before executing commands. Ask the user if any required path is missing.

---

## Environment Variables & Directory Layout

| Variable | Description | Default / Example Location |
| :--- | :--- | :--- |
| `${EMISSIONS_REPO}` | Unified project repo containing `config.yaml`, `cli/`, `conf/`, `data/`, `downloading/`, `preproc/`, `jobs/`, `postproc/`, and `models/hermesv3_gr` | `${HOME}/workspace/emissions-inventory` |
| `${HERMES_REPO}` | HERMESv3_GR core source submodule (`Serega.Osipov/hermesv3_gr`, branch `middle_east_branch`) | `${EMISSIONS_REPO}/models/hermesv3_gr` |
| `${EMISSIONS_DATA_ROOT}` | Dedicated high-capacity storage root for raw & preprocessed emissions | `/HDD1/Data/emissions` |
| `${HERMES_WORK_DIR}` | HERMES runtime root holding `HERMES_IN/`, `datasets/`, `HERMES_OUT/` | `${EMISSIONS_DATA_ROOT}/hermes` |
| `${CONDA_ENV}` | Mamba environment (`python=3.11`, `esmpy`, `esmf`, `mpi4py`, `netcdf4`, `cdo`, `python-cdo`, `geopandas`, `cf-units`, `timezonefinder`, `cdsapi`, `eccodes`, `lftp`, `gh`) | `py311_hermes` |

### Runtime Symlink Wiring under `${HERMES_WORK_DIR}`

Keep repository code cleanly separated from large data on `${EMISSIONS_DATA_ROOT}`:
- `${HERMES_WORK_DIR}/HERMES_IN/conf` -> `${EMISSIONS_REPO}/conf`
- `${HERMES_WORK_DIR}/HERMES_IN/data/global_attributes.csv` -> `${EMISSIONS_REPO}/data/global_attributes.csv`
- `${HERMES_WORK_DIR}/HERMES_IN/data/profiles` -> `${EMISSIONS_REPO}/data/profiles`
- `${HERMES_WORK_DIR}/HERMES_IN/data/gadm_country_mask/` hosts the large `gadm_country_ISO3166.*` shapefile (~515 MB; symlinked back to `${EMISSIONS_REPO}/data/gadm_country_mask` and gitignored)
- `${HERMES_WORK_DIR}/datasets/`:
  - `ecmwf/gfas` -> `${EMISSIONS_DATA_ROOT}/CAMS-GFAS/hermesv3_gr_pp`
  - `EDGAR/2024_GHG` -> `${EMISSIONS_DATA_ROOT}/EDGAR/EDGAR_2024_GHG`
  - `EDGAR/v81_AP` -> `${EMISSIONS_DATA_ROOT}/EDGAR/v81_FT2022_AP`
  - `EDGAR/v81_VOC` -> `${EMISSIONS_DATA_ROOT}/EDGAR/v81_FT2022_VOC_spec`
  - `cams_glob_shipv32` / `cams_glob_shipv33` -> `${EMISSIONS_DATA_ROOT}/ECCAD/CAMS-GLOB-SHIP/v3.{2,3}/hermes_pp`
  - `FIOLETOV_SO2_v2` -> `${EMISSIONS_DATA_ROOT}/FIOLETOV_SO2_v2`
  - `viirs_flaring` -> `${EMISSIONS_DATA_ROOT}/VIIRS_Flaring/hermes_pp`
  - `IASI_NH3_v4` -> `${EMISSIONS_DATA_ROOT}/IASI_NH3_v4/hermes_pp`
  - `OMI-HTAP`, `IASI`, `caseiroetal` -> kept for 2017 AQABA legacy reproduction
  - `ucar` -> `${EMISSIONS_DATA_ROOT}/ucar`
  - `bourtsoukidisetal` -> `${EMISSIONS_DATA_ROOT}/bourtsoukidisetal`
- `${HERMES_WORK_DIR}/HERMES_OUT/`: output NetCDFs, `logs/`, and cached `auxiliary_files/WRF_CHEM_<domain_type>_<resolution>_<nx>_<ny>/`.

---

## 1. Environment Setup

```bash
cd "${EMISSIONS_REPO}"
git submodule update --init --recursive
mamba env create -f environment.yml
mamba activate "${CONDA_ENV}"
pip install --no-deps -e ./models/hermesv3_gr
```

Verify core dependencies (`cdo` and `grib_ls`/`grib_copy` must be on `PATH`):
```bash
python -c "import esmpy, hermesv3_gr, geopandas, cf_units, timezonefinder, cdo; print('OK')"
hermesv3_gr --help
```

---

## 2. Inventory Matrix, Reference Years & Speciation

Active WRF-Chem Middle East / THOFA configurations (`conf/hermes_THOFA_2023.conf` + `conf/EI_configuration_THOFA_WRF_Chem_2023.csv`, and full-year `conf/hermes_2023.conf` + `conf/EI_configuration_WRF_Chem_2023.csv`) combine:

| Inventory | Frequency | Type | Ref Year (2023 runs) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `GFASv12` | daily | point | target year (`2023` / `2024-01-01` if 366 steps) | Uses `ga_YYYYMMDD.nc` with `apt` (`sovief`) plume injection |
| `EDGAR_2024_GHG` | monthly / yearly | area | `2023` | 2D monthly disaggregated fluxes (`co2`, `ch4`: `E700` both, `E701` `ch4`-only, `E702` `co2`-only: `nmm`, `pro_fff`) |
| `EDGARv81_AP` | monthly / yearly | area | `2022` | 2D monthly air pollutants (`nox_no2`, `co`, `so2`, `nh3`, `pm10`, `bc`, `oc`, `pm25`) |
| `EDGARv81_VOC` | monthly / yearly | area | `2022` | 2D monthly `voc1`–`voc25`; 2022 lacks `voc11` in `fuel_exploitation` (`E960`) and `voc16`,`voc20` in `waste` (`E961`) |
| `CAMS-GLOB-SHIP_v32` / `_v33` & `_voc` | daily | area | `2022` (`v3.2`) / `2023` (`v3.3`) | `v3.2` ends `2022-12-31`; ADS `v3.3` covers `2023–2024` (`E190` `co2`/`ch4`/APs; `E959` VOCs; `V009` elevated) |
| `FIOLETOV_SO2_v2` | yearly / monthly | area | `2023` | `Catalogue_SO2_2025.xls` `so2` (`power` `V001`, `oil_gas` `V006`, `smelter` `V002` + 30/50/90 km masked `edgar_bg_*`) |
| `OMI-HTAPv2` | monthly | area | `2017` | `so2` (`surface`, `elevated`; kept for 2017 AQABA baseline) |
| `wiedinmyer` | yearly | area | `2010` | Open trash burning (`E009`; keep `active=1` since `EDGARv81_AP;swd_inc` covers only controlled incinerators) |
| `bourtsoukidis` | yearly | point | `2020` | Red Sea trace gases (`ch4`, alkanes) |
| `IASI_NH3_v4` | yearly / monthly | point / area | `2023` | ESA/ULB ANNI-NH3 v4 point CSVs (`nh3_industrial` `V002`, `nh3_agriculture` surface) + 25 km masked EDGAR backgrounds (`E4833..E4841` clear EDGAR `NH3`) |
| `iasi` | yearly | point | `2016` | Legacy Red Sea `nh3` (2017 AQABA baseline) |
| `viirs_flaring` | yearly | point | `2023` | Resolution-independent EOG VIIRS Nightfire `MYC25Q4` point-source flaring `BC` (`0.57 g BC m-3`, `V006` 3D allocation) |
| `caseiro` | yearly | area | `2017` | Legacy `0.025°` gridded SLSTR flaring (`bc` + `so4`; kept for 2017 AQABA baseline) |

### `CO2` & `CH4` (`E_CO2`, `E_CH4`) Configuration
`data/profiles/speciation/Speciation_profile_radm2_madesorgam_WRF_CHEM_AQABA.csv` defines `33` `E_*` output species, including `E_CO2` (`mol.h-1.km-2`):
- **`E190`**: `CAMS-GLOB-SHIP_v32` maps `co2 -> E_CO2`, `ch4 -> E_CH4`.
- **`E700`**: `EDGAR_2024_GHG` joint sectors (`ags`, `che`, `ene`, `ind`, `iro`, `rco`, `ref_trf`, `swd_inc`, `tnr_aviation_lto`, `tnr_other`, `tro`) map both `co2 -> E_CO2` and `ch4 -> E_CH4`.
- **`E701`**: `EDGAR_2024_GHG` CH4-only sectors (`awb`, `enf`, `mnm`, `pro_coal`, `pro_gas`, `pro_oil`, `swd_ldf`, `wwt`) map `ch4 -> E_CH4`.
- **`E702`**: `EDGAR_2024_GHG` CO2-only sectors (`nmm`, `pro_fff`) map `co2 -> E_CO2`.
  *(In `EDGAR_2024_GHG`, `CO2` publishes fuel exploitation only under the aggregate `PRO_FFF` (`description = "Fuel exploitation"`), whereas `CH4` publishes BOTH the aggregate parent `PRO_FFF` (`99.57 Mt CH4/yr` globally) AND its disaggregated subsectors `PRO_COAL` (`46.59 Mt`), `PRO_OIL` (`31.69 Mt`), and `PRO_GAS` (`21.15 Mt`, plus `0.14 Mt` coal-seam fires = `99.57 Mt`; global non-overlapping 2023 total = `349.58 Mt CH4/yr`). Therefore `pro_fff` MUST use `co2` + `E702`, never `co2,ch4` + `E700`, whenever `pro_coal`/`pro_gas`/`pro_oil` are active.)*
*(Note: Earlier runs without `EDGAR_2024_GHG` / `E_CO2` produced `32` `E_*` species.)*

---

## 3. Dataset Acquisition & Preprocessing

Ensure `${CONDA_ENV}/bin` is on `PATH` (for `cdo`, `unzip`, `grib_ls`, `grib_copy`) and `PYTHONPATH` includes `${EMISSIONS_REPO}:${HERMES_REPO}`.

### A. EDGAR (`EDGAR_2024_GHG`, `v81_FT2022_AP`, `v81_FT2022_VOC_spec` — Monthly & Yearly)
Top-level EDGAR `.zip` files only contain country-total `.xlsx` tables. Gridded HERMES inputs require per-sector `*_flx_nc.zip` fluxes from `jeodpp.jrc.ec.europa.eu`:
```bash
# Yearly fluxes
python -u "${EMISSIONS_REPO}/downloading/download_edgar_flx_nc.py" --workers 8
python -u "${EMISSIONS_REPO}/preproc/edgar_v81_preproc.py" --stream EDGAR_2024_GHG --years 2023
python -u "${EMISSIONS_REPO}/preproc/edgar_v81_preproc.py" --stream v81_FT2022_AP --years 2022
python -u "${EMISSIONS_REPO}/preproc/edgar_v81_preproc.py" --stream v81_FT2022_VOC_spec --years 2022

# 2D monthly fluxes (used by v4 operational 2023+ tables)
python -u "${EMISSIONS_REPO}/downloading/download_edgar_monthly_nc.py" --workers 8
PYTHONPATH=. python "${EMISSIONS_REPO}/preproc/edgar_monthly_disagg_preproc.py" --stream EDGAR_2024_GHG --years 2023
PYTHONPATH=. python "${EMISSIONS_REPO}/preproc/edgar_monthly_disagg_preproc.py" --stream v81_FT2022_AP --years 2022
PYTHONPATH=. python "${EMISSIONS_REPO}/preproc/edgar_monthly_disagg_preproc.py" --stream v81_FT2022_VOC_spec --years 2022
```

### B. CAMS-GFAS (`GFASv12`, ADS `cams-global-fire-emissions-gfas`)
> [!IMPORTANT]
> 1. **Multi-Day Chunk Packing**: Each day has `46` fields (~`1.19 GB` uncompressed GRIB1). Use `--chunk_days 4` (`184` fields / ~`4.4 GB` per request, avoiding ADS `IncompleteRead` connection drops seen on larger multi-GB chunks while staying well under ADS's `10,000`-field limit) and `grib_copy [dataDate]` splitting instead of single-day queue waits.
> 2. **Server-Side Duplicate GRIB Records**: On isolated dates (e.g., `2023-05-24` with `64` records and `2023-06-03` with `48` records), Copernicus ADS returns duplicate `paramId` messages that cause `cdo copy` to fail (`Parameter not defined at timestep 1`). Both `download_CAMS_GFAS.py` and `gfas12_preproc.py` run `ensure_unique_grib_params` (`grib_ls` + `grib_copy`) to retain the first record per `paramId` (`46` unique parameters).
> 3. **GRIB1 & GRIB2 Compatibility (`gfas12_preproc.py`)**: Maps GRIB2 variable names via NetCDF `param` code attributes when `cdo` does not emit `var<code>` names, and fills `mami` (`param 119`) from `apt` (`param 120`) when `119` is absent in GRIB2.
> 4. **366th Timestep**: Full-year runs configured with `output_timestep_num = 366` (e.g., `2023/01/01` + `366` daily steps) also read `YYYY+1-01-01` (`ga_20240101.nc`).

```bash
python -u "${EMISSIONS_REPO}/downloading/download_CAMS_GFAS.py" --start_date 2023-01-01 --end_date 2024-01-01 --workers 4 --chunk_days 4
python -u "${EMISSIONS_REPO}/preproc/gfas12_preproc.py" --start_date 2023-01-01 --end_date 2024-01-01 --workers 8
```

### C. Point/Satellite Inventories (`FIOLETOV_SO2_v2`, `viirs_flaring`, `IASI_NH3_v4`), Shipping & Static Annual Inventories
```bash
# Satellite / flaring point-source catalogs + radius-masked monthly EDGAR backgrounds
python -u "${EMISSIONS_REPO}/downloading/download_fioletov_so2_v2.py"
PYTHONPATH=. python "${EMISSIONS_REPO}/preproc/fioletov_so2_v2_preproc.py" --years 2022 2023 --monthly
python -u "${EMISSIONS_REPO}/downloading/download_viirs_flaring.py"
PYTHONPATH=. python "${EMISSIONS_REPO}/preproc/viirs_flaring_bc_preproc.py" --years 2017 2022 2023 2024 2025
python -u "${EMISSIONS_REPO}/downloading/download_iasi_nh3_v4.py"
PYTHONPATH=. python "${EMISSIONS_REPO}/preproc/iasi_nh3_v4_preproc.py" --years 2022 2023

# Daily shipping (ADS v3.3 for 2023-2024 with +0.10 deg ECCAD lat fix; v3.2 kept for 2022/legacy)
python -u "${EMISSIONS_REPO}/downloading/download_cams_glob_ship_ads.py" --years 2023 2024 --version v3.3
PYTHONPATH=. python "${EMISSIONS_REPO}/preproc/cams_glob_ship_v33_preproc.py" --start_date 2023-01-01 --end_date 2023-12-31 --workers 4
python -u "${EMISSIONS_REPO}/preproc/cams_glob_ship_v32_preproc.py" --start_date 2022-01-01 --end_date 2022-12-31 --workers 8
python -u "${EMISSIONS_REPO}/preproc/cams_glob_ship_v32_voc_preproc.py" --start_date 2022-01-01 --end_date 2022-12-31

# Monthly / yearly static inventories
python -u "${EMISSIONS_REPO}/preproc/omi_htapV2_preproc.py"
python -u "${EMISSIONS_REPO}/preproc/wiedinmyer_preproc.py"
```

---

## 4. Running HERMESv3_GR & Output Verification

### Temporal Input-Frequency Guard (`HermesGr.__init__`)
Upstream `EmissionInventory` resolves `daily` (`CAMS-GLOB-SHIP_v32`, `GFASv12`) and `monthly` (`OMI-HTAPv2`) input NetCDFs **once** from `start_date`, then broadcasts that single snapshot across `output_timestep_num` via 3D temporal factors (`p_month`, `p_week`, `p_day`, `p_hour`). Running `output_timestep_num > 1` (daily) or `> 24` (hourly) in one invocation silently freezes daily/monthly inventories at `start_date`.

`HermesGr` enforces `validate_temporal_input_alignment()` automatically whenever `first_time=False`:
- **Active `daily` inventory spanning > 1 calendar day** (e.g., `hourly` with `output_timestep_num=25` or `12:00Z + 24h`, or `daily` with `num > 1`) -> raises `ValueError`.
- **Active `monthly` inventory spanning > 1 calendar month** -> raises `ValueError`.
- **Correct multi-day execution**: run one calendar day per HERMES invocation (e.g. `hermes.py` with `end_date > start_date`, or use `cli/generate_wrfchemi.py` / `cli/generate_icon_emissions.py` which automatically split into per-day chunks, run days concurrently via `--day-workers`, and concatenate/index the result).
- **Explicit override**: pass `--allow_frozen_inputs True` if intentionally freezing daily/monthly inputs to `start_date`.

### Direct Runner & Domain-Agnostic CLIs (`cli/`)
Launch via `${EMISSIONS_REPO}/jobs/` (auto-selects `srun` on Slurm or `mpirun -np "${NTASKS}"` locally):
```bash
NTASKS=24 bash "${EMISSIONS_REPO}/jobs/hermesv3_gr_thofa_2023.sh" > "${HERMES_WORK_DIR}/hermes_thofa_2023.log" 2>&1
# Or full-year 2023:
NTASKS=24 bash "${EMISSIONS_REPO}/jobs/hermesv3_gr_2023.sh" > "${HERMES_WORK_DIR}/hermes_2023.log" 2>&1
```

For WRF `geo_em.d0*.nc` grids (supports `--timestep-type daily|hourly`, `--hours`, `--vertical-mode surface|elevated` with 8-level `WRF_50lev_kemit8_vertical_description.csv` + surface fugitive `CH4`, `--exclude-sectors`, and `--day-workers` for parallel calendar days):
```bash
python "${EMISSIONS_REPO}/cli/generate_wrfchemi.py" \
  --start-date "${START_DATE}" \
  --timestep-type hourly \
  --hours "${HOURS}" \
  --vertical-mode elevated \
  --geo-em "${GEO_EM_FILE}" \
  --out-file "${OUT_FILE}" \
  --cluster "${CLUSTER_PROFILE}" \
  --ntasks "${NTASKS}" \
  --day-workers "${DAY_WORKERS:-1}" \
  --gfas-mode nrt_persist

# Native ICON-ART unstructured CF NetCDF-4 emission generation (11 species:
# SO2, NO2, CO, CO2, CH4, NH3, BC, OC, SO4, PM25, PM10 via output_model=ICON_ART):
python "${EMISSIONS_REPO}/cli/generate_icon_emissions.py" \
  --start-date "${START_DATE}" \
  --hours "${HOURS}" \
  --domain "${RES_STR}:${CART_SUFFIX}:${ICON_GRID_NC}" \
  --out-dir "${ICON_RUN_DIR}" \
  --ntasks "${NTASKS}" \
  --day-workers "${DAY_WORKERS:-1}" \
  --gfas-mode nrt_persist

# Build 366-day 2023 baseline fallback NetCDFs per domain:
python "${EMISSIONS_REPO}/cli/build_climatology_2023.py" \
  --geo-em-dir "${WPS_DOMAIN_DIR}" \
  --out-dir "${CLIM_OUT_DIR}" \
  --cluster "${CLUSTER_PROFILE}" \
  --ntasks "${NTASKS}" \
  --gfas-mode historical
```

### Known Pitfalls & Debugging
1. **First-Run `temporal_coords.nc` MPI Barrier Race Condition (`grid_lcc.py`)**:
   In `models/hermesv3_gr/hermesv3_gr/modules/grids/grid_lcc.py`, `settings.comm.Barrier()` is indented *inside* `if not os.path.exists(self.coords_netcdf_file):`. When launching with `NTASKS > 1` on a clean auxiliary directory (`erase_auxiliary_files = 1` or a new domain), a slower rank can see the initial file created by Rank 0 before Rank 0 overwrites it with `cell_area`, skip the barrier, hit `FileNotFoundError`, and leave remaining ranks deadlocked at `Barrier()`. Initialize once with `--first_time True` at `NTASKS=1`, or use `cli/generate_wrfchemi.py` / `cli/generate_icon_emissions.py` which automate cold-start initialization under `fcntl` locking.
2. **Geometry-Keyed Weight Cache, Bbox Pre-Cropping & RAM Guard**:
   Area regridding weight matrices are rank-independent and keyed by `(src_grid_hash, dst_grid_hash)` at `${HERMES_WORK_DIR}/HERMES_OUT/auxiliary_files/weight_cache/<dst_hash>/Weight_Matrix_<src_hash>.nc` (override via `HERMES_WEIGHT_CACHE_DIR`). Inventories sharing identical horizontal coordinates (`EDGARv81_AP/VOC`, `EDGAR_2024_GHG`, `OMI-HTAPv2`; and `CAMS-GLOB-SHIP_v32` / `_voc`) share one matrix, and changing `NTASKS` or vertical levels (`kemit`) reuses cached weights with zero rebuilds. Global regular grids targeting regional domains are automatically pre-cropped to the destination bounding box (`±pad`) before `ESMF.Regrid`, and ESMF objects are explicitly `.destroy()`ed, keeping cold weight builds around **~4.5 GiB/rank** (vs **~4 GiB/rank** warm). Both CLIs run `resolve_memory_aware_concurrency()` against live `MemAvailable` (keeping a `12 GiB` host reserve) to clamp `ntasks` and `--day-workers` (supporting `--day-workers auto`), and serialize Day-0 cold builds via `/tmp/hermes_weight_build.lock` plus an internal per-matrix `fcntl` lock. Both CLIs execute Day 0 synchronously before spawning `--day-workers > 1` concurrent chunks.
3. **Middle East Weekend Profile & Elevated vs Fugitive `CH4` Profiles**:
   Ensure `p_week = <input_dir>/data/profiles/temporal/TemporalProfile_Weekly_islamic.csv` is set in `.conf`; `temporal.py` dispatches country-aware regimes (`THU_FRI`, `FRI_SAT`, `SAT_SUN`) using `tz_world_country_iso3166.csv` + local simulation year (e.g., UAE shifted `FRI_SAT -> SAT_SUN` in Jan 2022; Saudi Arabia/Oman `THU_FRI -> FRI_SAT` in Jun/May 2013; Iran `THU_FRI`). When running `kemit=8` (`conf/EI_configuration_WRF_Chem_2023_elevated.csv`), keep `EDGAR_2024_GHG` fugitive `CH4` sectors (`pro_gas`, `pro_oil`, `pro_coal`) on near-surface layer 1 while combustion/flaring `CO2`/pollutant sectors (`V008` for `EDGARv81_VOC;fuel_exploitation`, `V009` for `CAMS-GLOB-SHIP_v32`, `V006` for `caseiro`, `V002`/`V001` for `ref_trf`/`pro_fff`/`swd_inc`/Fioletov `SO2`) remain elevated.
4. **Legacy 2017 AQABA Calibration vs Operational Defaults (`30*bc`, `15*nh3`, vs `pm25-oc`)**:
   - **Legacy 2017 AQABA Only (`Speciation_profile_radm2_madesorgam_WRF_CHEM_AQABA.csv`, `Speciation_profile_ICON_ART*_AQABA_2017.csv`)**: Keep `30*bc` in `E199` (`caseiro` flaring BC) and `15*nh3` in `E833` (`EDGARv81_AP;ags` soil `NH3`) strictly in `hermes_AQABA_2017.conf` / `EI_configuration_AQABA_WRF_Chem_2017.csv` for historical 2017 AQABA ship-campaign reproduction (Osipov et al., 2022).
   - **Operational Default (`Speciation_profile_radm2_madesorgam_WRF_CHEM_OPER.csv`, `Speciation_profile_ICON_ART*.csv`)**: All 2021–2023+ operational `.conf` files (`hermes_2023.conf`, `hermes_THOFA_2023.conf`, etc.) use unscaled **`1*bc` in `E199`** and **`1*nh3` in `E833`**. However, **preserve unspeciated `(pm25-oc) -> E_ECJ + E_ECI` without adding separate `bc` as the EDGAR default** (prevents black-carbon double counting).
5. **`EDGAR_2024_GHG` `PRO_FFF` `2.00x` `CH4` Double-Counting Trap**:
   In JRC `EDGAR_2024_GHG`, `PRO_FFF` is **NOT** a standalone "Fossil Fuel Fires" subsector — its metadata is `description = "Fuel exploitation"` (`99.57 Mt CH4/yr` globally), which is the **exact aggregate parent** of `PRO_COAL` (`46.59 Mt`) + `PRO_OIL` (`31.69 Mt`) + `PRO_GAS` (`21.15 Mt`) + `0.14 Mt` coal-seam fires. Leaving `EDGAR_2024_GHG;pro_fff` enabled with `co2,ch4;E700` alongside `pro_coal`/`pro_gas`/`pro_oil` (`ch4;E701`) double-counts oil, gas, and coal extraction `CH4` by **`2.00x`** (e.g., inflating `THOFA_d02` domain `E_CH4` from `15.66` to `28.95 Tg/yr`). Furthermore, in `kemit=8` elevated tables where `pro_fff` carries stack profile `V006` (layers 2–6), duplicate `pro_fff` `CH4` erroneously lofts ~50% of fugitive `CH4` above the surface layer. Across ALL `EI_configuration_*.csv` tables (WRF-Chem surface/elevated and ICON-ART tracer/CB05), always keep `EDGAR_2024_GHG;pro_fff` mapped strictly to `co2` with speciation `E702` whenever `pro_coal`/`pro_gas`/`pro_oil` (`ch4` + `E701`) are active (`status=1`).
5. **PROJ stderr noise**:
   `ERROR 1: PROJ: proj_create_from_database: Open of .../share/proj failed` may appear during `PointGfasEmissionInventory` regridding due to deprecated `{'init': 'epsg:4326'}` CRS syntax in upstream `point_gfas_emission_inventory.py`; verify `timezones.nc` and output `E_*` fields directly.
6. **Single-Invocation Multi-Day Failure (Guarded)**:
   Direct `hermes.py` invocations spanning multiple days with `CAMS-GLOB-SHIP_v32` / `GFASv12` (or crossing months with `OMI-HTAPv2`) fail immediately with `ValueError` unless split per day (`cli/generate_wrfchemi.py`, `cli/generate_icon_emissions.py`) or overridden via `--allow_frozen_inputs True`.

### Verification Checklist
- Run Phase D automated mosaic audit (`cli/validate_mosaic.py`) and repository `unittest` suite before emission generation:
  ```bash
  "${CONDA_ENV_BIN}/python" -m unittest discover -s tests -q
  "${CONDA_ENV_BIN}/python" cli/validate_mosaic.py --deep --date 2023-06-02 --cross-table conf/EI_configuration_WRF_Chem_2023_elevated.csv
  ```
- Confirm `***** HERMESv3_GR simulation finished successfully *****` in Rank 0 log under `${HERMES_WORK_DIR}/HERMES_OUT/logs/`.
- Inspect output NetCDF with `netCDF4`:
  - `Times` length matches `output_timestep_num`, starting at `start_date`.
  - All `33` `E_*` species present (`E_CO2`, `E_CH4`, `E_CO`, `E_NO`, `E_SO2`, `E_NH3`, `E_PM_10`, `E_ECJ`, `E_ORGJ`, RADM2 VOCs) with `0` NaNs.
  - Expected `0` species under `Speciation_profile_radm2_madesorgam_WRF_CHEM_AQABA.csv`: `E_CSL`, `E_PM25I`, `E_PM25J`, `E_NO3I`, `E_NO3J`, `E_SO4J`.
