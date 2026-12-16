---
name: openoil
description: >-
  Use this skill when installing, configuring, running, or post-processing
  operational 3D oil spill trajectory, NOAA ADIOS weathering, and SAR
  backtracking forecasts using OpenDrift / OpenOil (`adios_db`) coupled to
  nested ROMS ocean currents (`qatar_250m` -> `arabian_gulf_1km`), WRF-Chem /
  ROMS surface winds, and keyless ECMWF OpenData `ifs/0p25/wave` Stokes drift,
  and exporting dual Eulerian + Lagrangian particle layers to Dusty Earth.
  All paths are parameterized; ask the user for any missing paths.
---

# Operational 3D Oil Spill Forecasting (`OpenOil / OpenDrift` + `adios_db`)

Runbook for configuring and executing **`OpenDrift` (`OpenOil`)** with **`adios_db`** coupled to native curvilinear ROMS (`reader_ROMS_native`), WRF-Chem / ROMS winds, and ECMWF OpenData waves.

> **CRITICAL AGENT INSTRUCTION (Path Parameterization & Interactive Disambiguation):**
> All paths below are parameterized (`${VAR}`). Never hardcode user- or host-specific paths. Verify or ask the user for `${AIRBLENDER_DIR}`, `${OPER_FORECAST_DIR}`, `${DUSTY_EARTH_DIR}`, `${ROMS_WORK_DIR}`, `${OIL_WORK_DIR}`, `${WAVE_DATA_DIR}`, and `${CONDA_ENV}` before running.

---

## 1. Environment Variables & Path Glossary

| Variable | Description |
| :--- | :--- |
| `${CONDA_ENV}` | Dedicated Python 3.12 Mamba environment (`py312`) |
| `${AIRBLENDER_DIR}` | Coupler repository (`airblender.ocean.wave_fetch`, `airblender.ocean.openoil_coupler`) |
| `${OPER_FORECAST_DIR}` | Pipeline orchestrator (`config/models/oil_*.yaml`, `postproc/oil_spill_postproc.py`, `oper_forecast.pipeline.oil_spill_runner`) |
| `${DUSTY_EARTH_DIR}` | WebGL exporter & frontend (`dusty.cli --oil-root`, `web/js/oil-particles-layer.js`) |
| `${ROMS_WORK_DIR}` | Active ROMS workspace containing `<domain>/<CYCLE_ID>/run/ocean_his_*.nc` |
| `${OIL_WORK_DIR}` | Scratch output root for trajectories (`<scenario>/<CYCLE_ID>/run/`) and derived NetCDF/JSON (`derived/<CYCLE_ID>/`) |
| `${WAVE_DATA_DIR}` | Cache directory for keyless `ECMWF-IFS-0p25_wave_<YYYYMMDD>_<HH>Z.nc` |

---

## 2. Installing `opendrift` + `adios_db` Without Library Downgrades

Always pin existing compiled GIS libraries when adding `opendrift` to `${CONDA_ENV}` so shared C/Fortran libraries (`proj`, `libgdal-core`, `netcdf4`, `eccodes`) are **never** downgraded while active services run:

```bash
mamba install -y -n "${CONDA_ENV:-py312}" -c conda-forge \
    opendrift adios_db "proj>=9.8" "libgdal-core>=3.13"
```

---

## 3. Verified Physical Coupler & Reader Precedence

1. **Wave & Stokes Drift (`airblender.ocean.wave_fetch`):**
   - Keyless HTTP `.index` byte-range download of `ifs/0p25/wave` (`swh`, `mwp`, `mp2`, `pp1d`, `mwd`) across ECMWF OpenData mirrors.
   - Because public `0p25/wave` `.index` omits raw `ust`/`vst`, `compute_surface_stokes_drift` derives deep-to-intermediate surface Stokes drift $(u_{\text{st}}, v_{\text{st}})$ from $(H_s, T_{m2}, \text{mwd})$ (`theta_to = (mwd + 180) mod 360`) and writes exact OpenDrift CF standard names (`sea_surface_wave_stokes_drift_x_velocity`, etc.).
2. **Hydrodynamics (`reader_ROMS_native`):**
   - Pass ordered ROMS run directories (`[${ROMS_CHILD_RUN_DIR}, ${ROMS_PARENT_RUN_DIR}]`). Check if `lon_rho`/`lat_rho` are already inside `ocean_his_*.nc` before passing `gridfile=ocean_grd.nc` to avoid duplicate variable warnings.
3. **Winds (`build_wind_adapter_nc`):**
   - Prioritizes Earth-rotated `WRF-Chem d02/d01` (`U10, V10`) with fallback to ROMS `ocean_frc.nc` (`Uwind, Vwind`) converted into a CF-1.6 regular NetCDF (`x_wind`, `y_wind`).
4. **OpenDrift `seed_elements` Duration Pitfall:**
   - OpenOil calculates parcel mass as `m3_per_hour * duration_hours / number * density`, defaulting `duration_hours = 1.0` when `time` is instantaneous (`duration_hours == 0`). Always set `m3_per_hour = volume_m3` for instantaneous releases and `volume_m3 / duration_hours` for continuous releases.

---

## 4. Mode A (Preparedness) & Mode B (Emergency / SAR Backtrack) Commands

```bash
# Mode A: Preparedness suite reusing active cycle ROMS + wave cache
python -m oper_forecast.cli run-oil-spill \
    --date "${CYCLE_DATE}" \
    --configs "${OIL_CONFIGS}" \
    --cluster "${CLUSTER_PROFILE}" \
    --roms-root "${ROMS_WORK_DIR}" \
    --oil-work-dir "${OIL_WORK_DIR}" \
    --wave-dir "${WAVE_DATA_DIR}"

# Mode B: Backward SAR slick attribution (--backtrack uses negative dt & rollback coastline)
python -m oper_forecast.cli run-oil-spill \
    --date "${SAR_ISO_TIME}" \
    --roms-cycle "${OCEAN_CYCLE_ID}" \
    --lat "${LAT}" --lon "${LON}" \
    --hours 24 --backtrack \
    --oil-work-dir "${OIL_WORK_DIR}"
```

---

## 5. Dual Eulerian + Lagrangian Post-Processing & Dusty Earth Export

1. **Post-Deactivation Forward-Fill:** `OpenDriftSimulation.deactivate_elements` masks trajectories on timesteps after stranding (`status > 0`). Always parse `status.flag_values` / `status.flag_meanings` dynamically and forward-fill stranded `(lon, lat, mass_oil)` across `t > t_last` before computing Eulerian splats (`oil_thickness_um`, `oil_submerged_ppb` in `2–12 m`, `oil_stranded_gm2`, `oil_toa_hours`) and 5-component ADIOS mass balance.
2. **Dusty Earth Export (`--oil-root`):**
   ```bash
   python -m dusty.cli \
       -i "${PRIMARY_CYCLE_OUTPUT}" \
       -o "${PORTAL_OUTPUT_DIR}" \
       -c "${CYCLE_ID}" \
       --roms-root "${ROMS_WORK_DIR}" \
       --oil-root "${OIL_WORK_DIR}" \
       --merge-models
   ```
   - `oil_spill` models remain strictly **opt-in** (excluded from auto-zoom and default presentation tours) with `float32` `log10` Bonn Agreement thickness rasters **and** interactive per-timestep Lagrangian `oil_particles/sXXXXXX.bin` overlays (`O` key).

---

## 6. Mode C: Operational Live Sentinel-1 SAR Multi-Spill Surveillance (`mode: "live_sar"`)

1. **SAR Detection Ingestion (`airblender.ocean.sar_slick_fetch` / `airblender fetch-sar-slicks`):**
   - Queries SkyTruth Cerulean OGC API (`https://api.cerulean.skytruth.org/collections/public.slick_plus/items`) + optional local GeoJSON overrides over `${SAR_BBOX}` (`47.5–57.0E, 23.0–30.5N` for Arabian Gulf + Strait of Hormuz).
   - Filters `machine_confidence >= 0.70`, applies a C-band Bragg wind gate (`2.5 <= |U10| <= 12.0 m s-1`) sampled from `openoil_wind_cf.nc` before OpenOil runs, deduplicates overlapping adjacent swath frames within `12 h`, and maps each slick to one of 3 verified ADIOS oils using source metadata + Bonn Agreement OAC thicknesses:
     - Vessel / AIS wake -> `GENERIC INTERMEDIATE FUEL OIL 180` (`50 um`)
     - North Field offshore infrastructure -> `QATAR NORTH FIELD CONDENSATE (NFR-1), MOBIL` (`10 um`)
     - Unattributed crude / other offshore slick -> `QATAR MARINE` (`25 um`)
2. **Grouped Multi-Polygon Simulation (`run_multispill_openoil_simulation`):**
   - Loads `ROMS + WRF + ECMWF Wave` readers once, partitions active slicks (`max_slicks=40`) across up to 3 ADIOS oil-class runs (`seed_within_polygon` with `origin_marker = 0..K-1`), projects all trajectories onto a unified chronological UTC master timeline (clamping pre-cycle lookback detections onto `t0`), and computes selective `-24 h` backward attribution tracks for unattributed slicks within `85 km` of Qatar (`run_backtracks_near_qatar=True`).
3. **Post-Processing & Dusty Earth Provenance Overlay:**
   - `oil_gulf_live_sar.yaml` (`config/models/oil_gulf_live_sar.yaml`) triggers `sar_polygons_<scenario>_<cycle>.geojson`, stratified per-marker particle selection conserving mass per slick, and `origin_marker` propagation into `oil_particles_*.nc`.
   - `dusty.exporter` exports stride-6 particles (`[lon, lat, depth_m, state, mass_kg, origin_marker]`), copies `sar_polygons.geojson`, and sorts `oil_gulf_live_sar` (`🛰️ Live SAR`) first in the `oil_spill` family so users see SAR detection polygons, `-24 h` dotted backtrack lines, hover provenance tooltips, and click-to-zoom SAR slick tables.
