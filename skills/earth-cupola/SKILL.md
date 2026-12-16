---
name: earth-cupola
description: >-
  Use this skill when installing, configuring, running, debugging, or publishing
  EarthCupola (`earth-cupola`) 4K GPU ray-traced 3D atmospheric and coastal ocean
  animations (WRF-Chem + ROMS -> sparse OpenVDB -> Blender 5.2+ LTS Cycles OptiX),
  building interactive Live Viewport `.blend` scenes, synthesizing 8K satellite day/night
  basemaps, automating starred-cycle rendering via systemd, or integrating the `/3d/`
  web showroom with Dusty Earth. All paths are parameterized; ask the user for any missing paths.
---

# EarthCupola — 4K GPU Ray-Traced 3D Atmosphere & Ocean Visualization

Runbook for configuring, executing, and publishing **`earth-cupola`** (**WRF-Chem** `10 km d01` + `2 km d02` + **ROMS** $\rightarrow$ sparse **OpenVDB** $\rightarrow$ **Blender 5.2+ LTS Cycles OptiX** $\rightarrow$ 4K MP4 & `/3d/` showroom).

> **CRITICAL AGENT INSTRUCTION (Path Parameterization & Interactive Disambiguation):**
> All paths below are parameterized (`${VAR}`). Never hardcode user- or host-specific paths. Verify or ask the user for `${EARTH_CUPOLA_DIR}`, `${BLENDER_BIN}`, `${OPER_FORECAST_DIR}`, `${DUSTY_EARTH_DIR}`, `${WRF_OUTPUT_DIR}`, `${ROMS_OUTPUT_DIR}`, `${CUPOLA_WORK_ROOT}`, `${PORTAL_WEB_DIR}`, and `${CONDA_ENV}` before running.

---

## 1. Environment Variables & Path Glossary

| Variable | Description |
| :--- | :--- |
| `${CONDA_ENV}` | Dedicated Python 3.12 Mamba environment (`py312` with `openvdb`, `netCDF4`, `numba`, `Pillow`, `scipy`) |
| `${EARTH_CUPOLA_DIR}` | Local checkout of `EarthCupola` (`src/earth_cupola/`, `web/3d/index.html`, `scripts/`) |
| `${BLENDER_BIN}` | Blender 5.2+ LTS executable supporting Cycles OptiX and native OpenVDB volumes |
| `${OPER_FORECAST_DIR}` | Pipeline orchestrator (`systemd/oper-earth-cupola@.service`, `postproc/serve_portal.py`, `scripts/master_forecast_wrapper.sh`) |
| `${DUSTY_EARTH_DIR}` | 2D WebGL portal (`web/index.html`, `web/js/app.js`, `web/css/styles.css`) linking `/3d/` & unified Tour |
| `${WRF_OUTPUT_DIR}` | Per-cycle WRF-Chem outputs containing `wrfout_d01_*` (and optional `wrfout_d02_*`) |
| `${ROMS_OUTPUT_DIR}` | Per-cycle ROMS outputs containing `roms_arabian_gulf_*.nc` (`ocean_ssh`, surface currents) |
| `${CUPOLA_WORK_ROOT}` | Scratch work root for cycle `${CYCLE_ID}` (`assets/`, `vdb_d01/`, `vdb_d02/`, `scenes/`, `frames/`, `videos/`) |
| `${PORTAL_WEB_DIR}` | Published web root serving `/` (Dusty Earth) and `/3d/` (`3d/cycles/<CYCLE_ID>/`, `3d/manifest.json`) |

---

## 2. Editable Installation (`${CONDA_ENV}`)

Install `EarthCupola` without touching compiled C/Fortran geospatial libraries in `${CONDA_ENV}`:

```bash
"${CONDA_PYTHON}" -m pip install --no-deps --no-build-isolation -e "${EARTH_CUPOLA_DIR}"
```

---

## 3. Core Architecture & Verified Technical Rules

1. **Sparse OpenVDB Conversion (`wrf_to_vdb.py`):**
   - Interpolates WRF `d01` (`10 km`) and optional feathered (`2.5 BU`) `d02` (`2 km`) onto regular ASL Cartesian grids (`1 BU = 10 km` horizontally, `z_top_km = 14.0`, `z_exaggeration = 16.5` -> `1.65 BU/km`, `nz = 140` at `100 m` uniform spacing so upper-tropospheric `8–13.5 km` cirrus tapers naturally without ceiling slicing).
   - Separates 7 grids: `dust`, `sulfate`, `organics`, `black_carbon` (dedicated `VolumeAbsorption` + `exp(-1.1 * d_bc)` glow suppression), `qvapor` (sapphire-to-azure), `qcloud` (warm ivory-white liquid clouds LWC `[g/m³]`, floor `0.003`), and `qice` (translucent **Crystalline Periwinkle** cirrus/ice clouds IWC `[g/m³]`, floor `0.0003`).
   - **Strict Cloud Microphysics Contract (No `CLDFRA` Fallback):** `convert_wrf_to_vdb` converts prognostic `QCLOUD` and `QICE` (`kg/kg * rho_d * 1000 -> g/m³`) instead of diagnostic `CLDFRA` (which freezes every `radt` min and snaps near binary `0/1`). If `QCLOUD` or `QICE` is missing from `wrfout`, conversion fails fast with `KeyError` — ensure `QCLOUD,QICE` are retained in WRF-Chem `iofields` (`templates/wrfchem/iofields_oper.txt`) and re-run WRF-Chem.

2. **Satellite Surface, Shallow Coral Reefs & Physical ROMS Sun Glint (`textures.py`):**
   - Fuses `4x4` (`8192x8192`) EOX `s2cloudless-2024` tiles with NASA GIBS `BlueMarble_NextGeneration` shallow bathymetric reefs onto `5200x6000` curvilinear WRF UVs (`day_albedo_8k.png`), paired with `30"` `GMTED2010` elevation (`1033x1193` mesh).
   - Default `--ocean-mode roms_glint` preserves 100% of satellite coral reefs while driving Cox-Munk surface roughness, 3D `Bump` wave normals, Clearcoat, and subtle translucent `SCREEN` Sun Glint filaments from 10-min interpolated ROMS `ocean_ssh`, speed, and vorticity (`ocean_XXXX.png`).

3. **8K Dual-Spectrum Night City Lights (`synthesize_cupola_night_lights_8k` -> `night_lights_8k.png`):**
   - Region-agnostically stitches `500 m` NASA `BlackMarble_2016_{A..D}{1..2}.jpg` tiles (cached once in `${CUPOLA_WORK_ROOT}/../_shared_basemaps/`) with `4x4` (`8192x8192`) `10 m` DLR `WSF_2019` and `2x2` (`4096x4096`) DLR `WSF3D_V02_BUILDINGFRACTION`, plus VIIRS-gated `2024` Sentinel-2 road micro-contrast and `2300K` sodium-amber / `4200K` downtown LED / orange offshore flare spectral grading (`--night-emission-strength 2.15`).
   - **DLR WMS Encoding Pitfall:** `WSF_2019` with `TRANSPARENT=TRUE` returns `RGB = [0, 0, 0]` and stores the `10 m` built-up fraction exclusively in the **RGBA Alpha channel (`rgba[..., 3]`)**; `WSF3D_V02_BUILDINGFRACTION` uses `luma * alpha`.

4. **Blender 5.2+ Headless & Interactive Live Viewport Rules (`blender_scene.py`):**
   - **NEVER** call `bpy.ops.wm.read_factory_settings(use_empty=True)` — that deletes GUI `VIEW_3D` workspace screens and causes live `.blend` files to open grey/clipped. Always use `use_empty=False` + object/datablock purge, and set `eevee.volumetric_end = 450.0`.
   - Use `Standard` sRGB view transform (zero AgX desaturation), `OPTIX` GPU compute + denoiser (`RGB_ALBEDO_NORMAL`, `filter_width=1.05`, `preview_samples=32`), saved default `frame 199` (midday), and `memory_cache_limit = 1024` MB.
   - Use `--night-albedo-path`, `--night-emission-strength`, `--output-tag`, and `--no-save-blend` for isolated visual A/B render tests without overwriting production `.blend` files or frame sequences.

5. **4K Batch Execution, Systemd Isolation & OOM Safety (`cli.py`, `oper-earth-cupola@.service`):**
   - Defaults to **4K UHD (`3840x2160`)**, `cycles_samples = 18`, `volume_bounces = 4`, `volume_step_rate = 1.35`, `CRF = 15`, `--chunk-size 0` (single continuous Blender process with resolution-aware `(3840, 2160)` `_find_pending_ranges` frame resume and `--min-free-ram-gb 18.0`).
   - **OOM / Terminal Cgroup Pitfall:** Interactive GNOME `ptyxis` terminal scopes set `OOMPolicy=stop`; if concurrent CPU NWP solvers (`ICON-ART` / `WRF`) spike host RAM while Blender holds ~7 GiB RSS, kernel OOM kills the terminal scope and supervisor. Always prefer triggering long batch renders via `systemctl --user start --no-block "oper-earth-cupola@${CYCLE_ID}.service"` (serialized via `/tmp/earth_cupola_gpu.lock`).
   - Wrap automated `★ starred` triggers cleanly after compute completion in `master_forecast_wrapper.sh` using `oper_forecast.utils.path_utils.load_starred_cycles`.

6. **Portal Integration, Attribution & Streaming (`hud_overlay.py`, `web/3d/index.html`, `serve_portal.py`):**
   - Composites frameless, shadow-free **`URW Gothic Book`** tabular timestamps (`YYYY-MM-DD HH:MM`, `38 * scale`), a vertical spacer, and compact resolution-only model rows (`19 * scale`, narrower than the date stamp) top-right, clean species labels bottom-left (never raw Fortran/NetCDF variable names), and a single-line institutional acknowledgment bottom-right (`Environment Center, QEERI (HBKU)`, `20 * scale`, on both regional WRF-Chem+ROMS and PALM-4U urban videos with the same dark cosmic camera background as WRF-Chem), then atomically publishes MP4s + posters to `${PORTAL_WEB_DIR}/3d/cycles/${CYCLE_ID}/` and rebuilds `3d/manifest.json`.
   - Ensure the portal server handles **HTTP/1.1 `206 Partial Content` Byte-Range requests** for MP4 seeking/streaming (`postproc/serve_portal.py`).
   - Integrated with Dusty Earth (`1 + 3`): top-left **`3D`** button (`3` key) and unified **`2D -> 3D -> 2D`** Presentation Tour (`?from_tour=1`).
   - Urban PALM-4U 4K batch CLI tiers: `earth-cupola --cycle-id "${CYCLE_ID}" --tier palm_100m|palm_10m --preset both --publish-portal --sync-web`.

---

## 4. Standard Execution & Verification Commands

```bash
# 1. Full 4K batch render (default) + atomic /3d/ publish (resumes missing/non-4K frames)
earth-cupola --cycle-id "${CYCLE_ID}" --preset both --quality 4k --chunk-size 0 --publish-portal --sync-web

# 2. Asynchronous systemd execution (isolated from interactive terminal cgroup)
systemctl --user start --no-block "oper-earth-cupola@${CYCLE_ID}.service"

# 3. Single-frame test render without touching production .blend or raw frames
"${BLENDER_BIN}" -b --python-exit-code 1 --python "${EARTH_CUPOLA_DIR}/src/earth_cupola/blender_scene.py" -- \
  --work-root "${CUPOLA_WORK_ROOT}" --preset air_pollution --samples 24 \
  --res-x 3840 --res-y 2160 --frames 199 --output-tag test_check --no-save-blend

# 4. Rebuild interactive Live Viewport .blend & launch GUI
"${BLENDER_BIN}" -b --python-exit-code 1 --python "${EARTH_CUPOLA_DIR}/src/earth_cupola/blender_scene.py" -- \
  --work-root "${CUPOLA_WORK_ROOT}" --preset air_pollution --build-only --blend-suffix _live
bash "${EARTH_CUPOLA_DIR}/scripts/launch_live_viewport.sh" air_pollution "${CYCLE_ID}"

# 5. Verify unit tests, published 4K MP4 streams, and HTTP 206 Byte-Range support
pytest "${EARTH_CUPOLA_DIR}"
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,width,height,nb_frames,duration \
  -of default=noprint_wrappers=1 "${PORTAL_WEB_DIR}/3d/cycles/${CYCLE_ID}/ag_${CYCLE_ID}_air_pollution.mp4"
curl -sI -H "Range: bytes=0-1023" "${PORTAL_URL}/3d/cycles/${CYCLE_ID}/ag_${CYCLE_ID}_air_pollution.mp4"
```
