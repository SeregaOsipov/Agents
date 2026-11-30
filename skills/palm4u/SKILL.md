---
name: palm4u
description: >-
  Use this skill when configuring, compiling, executing, or debugging the PALM-4U (Parallelized Large-Eddy Simulation Model for Urban Applications, v25.10.1+) urban microscale atmospheric and chemistry/aerosol (phstatp + SALSA + RRTMG) modeling system driven by mesoscale WRF-Chem forecasts. Covers public release acquisition, Intel oneAPI compilation (mpiifx + RRTMG + NetCDF4), SALSA aerosol-chemistry coupling patches, WRF-Chem to PALM dynamic driver conversion (PIDS_DYNAMIC), mass-conserving lateral/top boundary conditions, and MPI execution. All paths are parameterized; ask the user for any missing paths.
---

# PALM-4U Urban Microscale Execution & WRF-Chem Coupling

This skill serves as the primary operational runbook for compiling, configuring, and running **PALM-4U** (release `v25.10.1`) urban microscale simulations coupled offline to mesoscale **WRF-Chem** forecasts.

> **CRITICAL AGENT INSTRUCTION (Path Parameterization & Interactive Disambiguation):**
> All paths in this runbook are parameterized and platform-independent. **Do NOT assume hardcoded user paths or cluster mounts** (such as `/home/username` or specific `/scratch` mounts) when deploying to a new system.
>
> **Before executing or generating scripts for any step**, verify that the necessary paths are defined in the active YAML configuration (`config/models/palm_*.yaml`), environment variables, or user context.
> **If any path is missing, not defined, or ambiguous, YOU MUST PROMPT AND ASK THE USER for the path rather than making assumptions.**

---

## Environment Variables & Path Glossary

| Variable | Description | Typical / Example Location |
| :--- | :--- | :--- |
| `$PALM_ROOT` | Official PALM-4U release source root (`v25.10.1`) | `${HOME}/Models/palm_model_system-v25.10.1` |
| `$PALM_BUILD_DIR` | Compiled PALM-4U depository (`palm`, `rrtmg/rrtmg.so`, `combine_plot_fields.x`) | `${PALM_ROOT}/packages/palm/model/build/MAKE_DEPOSITORY_default` |
| `$PALM_WORK_DIR` | Working scratch directory for PALM-4U operational cycles | `${WORK_DIR}/PALM_run/operational_forecast` |
| `$PALM_STATIC_FILE` | PIDS-compliant PALM static driver (`_static` NetCDF with topography, buildings, pavement, vegetation, soil, street types) | `${WORK_DIR}/PALM_run/static/DohaForecast_19km_100m_static` (or `DohaForecastChem_static`) |
| `$PALM_SLURB_FILE` | PIDS SLUrb urban-canopy driver (`_slurb` NetCDF, required for `100 m` SLUrb tier) | `${WORK_DIR}/PALM_run/static/DohaForecast_19km_100m_slurb` |
| `$WRF_OUTPUT_DIR` | Directory containing parent `wrfout_d02_*` (`2 km`, preferred) or `wrfout_d01_*` (`10 km`) files | `${WORK_DIR}/WRF_run/operational_forecast/ag_weekly_7day_cycle` |
| `$NETCDF_FORTRAN_ROOT` | Intel-compiled NetCDF C/Fortran installation prefix | `${HOME}/WRF_LIBS/intel` |
| `$ENV_SCRIPT` | HPC environment / module loader script | `${HOME}/.commonrc` |
| `$MODULE_ENV_CMD` | Environment initialization command or alias | `gogowrfchem` |

### Active Doha Multi-Scale Tiers
- **Tier 3 — `100 m` Urban SLUrb (`config/models/palm_doha_100m.yaml`, default active tier)**:
  - Domain: `192 × 192 × 32` (`nx=191, ny=191, nz=32`), `dx = dy = 100 m`, `dz = 25 m` uniform (top `800 m` AGL).
  - Promoted config (`P6_cpu_sp_fast`): `MAKE_DEPOSITORY_sp_fast` (mixed `REAL32/REAL64`) + `PALM_RK3_ANISO_DIFF=0` + SLUrb (`PIDS_SLURB`) + RRTMG (`dt_radiation = 60 s`) + `phstatp` + 2-species Gulf hygroscopic `SALSA` (`['DU', 'SO4']`, `dt_salsa = 15 s`) + parallel NetCDF-4 (`deflate = 1`, portal-pruned) at `1-minute` (`60 s`) output (`npex = 6, npey = 4` = `24` physical ranks; **`3.23×` speedup**, `0.069×` real time, **`11.53×` output reduction**, `min R = 0.9978`).
- **Tier 4 — `10 m` Building-Resolving LES (`config/models/palm_doha_10m.yaml` / `palm_doha_chem.yaml`)**:
  - Domain: `200 × 200 × 48` (`nx=199, ny=199, nz=48`), `dx = dy = 10 m`, `dz = 3 m` stretched (`1.20`) above `51 m` to `dz_max = 30 m`.
  - Promoted config (`P7_cpu_sp_rk3diff`): `MAKE_DEPOSITORY_sp_fast` (mixed `REAL32/REAL64`) + `PALM_RK3_ANISO_DIFF=1` (3D anisotropic RK3 diffusion stability bound) + USM + PCM (`&plant_canopy_parameters`) + RRTMG (`dt_radiation = 60 s`) + `phstatp` + 3-species Gulf hygroscopic `SALSA` (`['DU', 'SS', 'SO4']`, `dt_salsa = 5 s`) + parallel NetCDF-4 (`deflate = 1`, `DATA_3D` stripped) at `1-minute` (`60 s`) output (`npex = 10, npey = 2` = `20` dedicated physical ranks; **`3.84×` speedup**, **`0.727×–0.734×` sub-real-time**, `min R = 0.9973`). Can be chained after `100 m` via comma-separated `PALM_MODEL_CONFIGS`.

---

## 1. Acquiring & Compiling Official PALM-4U (`v25.10.1`)

### A. Public Tarball Acquisition (No GitLab Account Required)
`gitlab.palm-model.org` prompts for credentials on HTTPS `git clone`, but official release archives are publicly downloadable without authentication:
```bash
curl -fL "https://gitlab.palm-model.org/releases/palm_model_system/-/archive/v25.10.1/palm_model_system-v25.10.1.tar.gz" \
  -o /tmp/palm_model_system-v25.10.1.tar.gz
tar -xzf /tmp/palm_model_system-v25.10.1.tar.gz -C "$(dirname "${PALM_ROOT}")"
```

### B. Required Source & Build Patches for `v25.10.1`
Before compiling PALM-4U `v25.10.1` with SALSA aerosol physics, gas-phase chemistry, RRTMG radiation, and modern CMake (`>= 4.0`):

1. **CMake 4.x Compatibility & Preprocessor Macros (`packages/palm/model/share/cmake/CMakeLists.txt`)**:
   - Update `cmake_minimum_required (VERSION 2.8)` to `cmake_minimum_required (VERSION 3.5)`.
   - Ensure `list(APPEND PALM_CPP_OPTIONS __netcdf4)` is added inside `if(NETCDF)` so NetCDF-4 parallel/chunked output routines (`data_output_netcdf4_module.f90`) are compiled.
2. **SALSA, Absolute Input & SLUrb Nighttime Patches (`config/palm/patches/salsa/` and `config/palm/patches/salsa_absolute/`)**:
   - Apply the audited patches into `${PALM_ROOT}/packages/palm/model/src/` (and register `salsa_absolute_input_mod.f90` in `Makefile`):
     - `salsa_absolute_input_mod.f90` + `salsa_mod.f90`: Implement `absolute_mass_number_v1` NetCDF ingestion (`salsa_absolute_mass_input`, `salsa_allow_research_input`) for independent 10-bin aerosol number (`#/m³`) and 7-species dry mass (`kg/m³`), drive SALSA alongside `phstatp` (`salsa_independent_gases = .TRUE.`), bound concentrations, and fix sectional boundary indexing in `salsa_nesting_offl_bc` without stdout `WRITE(*,*)` spam.
     - `slurb_mod.f90` (`calc_rad_sw`): Guard `surf%albedo_urb(m) = surf%rad_sw_out_urb(m) / surf%rad_sw_in_urb(m)` behind `IF ( surf%rad_sw_in_urb(m) > 0.0_wp )` to prevent `0/0` NaN blow-up during nighttime SLUrb cycles.
     - `advec_ws.f90` (`ws_init_flags_scalar`): Clear and recompute southern non-cyclic scalar advection flags from atmospheric `topo_flags(k,nys,i)` bit 2 (`advc_flag(k,nys-1,i)`).
     - `netcdf_data_input_mod.f90`, `timestep.f90`, `time_integration.f90`: Support dynamic driver SALSA input and safe sub-stepping/BC updates during RK3 integration.
   - **Important (`bc_cs_t = 'dirichlet'` & Compiler Flags)**:
     - In `DohaForecastChem_p3d.template` (`&chemistry_parameters`), when offline chemistry nesting is enabled (`nesting_offline_chem = .TRUE.`) without domain-wide 3D nudging (`nudging = .FALSE.`), **always** set `bc_cs_t = 'dirichlet'` explicitly. If omitted, PALM defaults to `bc_cs_t = 'initial_gradient'` (`ibc_cs_t = 2`), which reads the uninitialized array `bc_cs_t_val` (only populated when `nudging = .TRUE.`) at `k = nzt + 1` on Runge-Kutta substep 1 (`chemistry_model_mod.f90:634`).
     - In `.palm.config.default`, compile with `-O2 -fp-model source -fno-alias -ftz -nbs -diag-disable 8290,8291` (do **not** enable `-fpe0` or `-O3 -no-prec-div`).
     - Do **not** include the literal substring `rrtmg` (e.g. `-Wl,-rpath,.../rrtmg`) inside `%compiler_options` or `%linker_options` in `.palm.config.default`, because `palmbuild` greps those lines for `rrtmg` and skips building the bundled `rrtmg.so` library if found. Instead, export `LD_LIBRARY_PATH="${PALM_BUILD_DIR}/rrtmg:${LD_LIBRARY_PATH}"` in `runPalm.sh`.

### C. Intel oneAPI (`mpiifx`) Build Configuration (`.palm.config.default`)
Configure `${PALM_ROOT}/packages/palm/model/build/.palm.config.default`:
```ini
%base_directory      ${PALM_ROOT}/packages/palm/model/build
%base_data           ${PALM_ROOT}/packages/palm/model/build/JOBS
%source_path         ${PALM_ROOT}/packages/palm/model/src
%user_source_path    ${PALM_ROOT}/packages/palm/model/build/JOBS/$run_identifier/USER_CODE
%fast_io_catalog     ${PALM_ROOT}/packages/palm/model/build/tmp
%restart_data_path   ${PALM_ROOT}/packages/palm/model/build/tmp
%output_data_path    ${PALM_ROOT}/packages/palm/model/build/JOBS
%local_jobcatalog    ${PALM_ROOT}/packages/palm/model/build/JOBS/$run_identifier/LOG_FILES
%local_ip            127.0.0.1
%local_hostname      fedora
%local_username      ${USER}
%c_compiler_name         /usr/bin/cc
%compiler_name           /opt/intel/oneapi/mpi/2021.18/bin/mpiifx
%compiler_name_ser       /opt/intel/oneapi/mpi/2021.18/bin/mpiifx
%cpp_options             -fpp -D__intel_compiler -D__parallel -DMPI_REAL=MPI_DOUBLE_PRECISION -DMPI_2REAL=MPI_2DOUBLE_PRECISION -D__netcdf -D__netcdf4 -D__rrtmg
%make_options            -j 56
%c_compiler_options      -Ofast -Wno-format -Wno-unused-result
%compiler_options_rrtmg  -O2 -fp-model source -fno-alias -ftz -nbs -diag-disable 8290,8291 -I ${NETCDF_FORTRAN_ROOT}/include
%compiler_options        -O2 -fp-model source -fno-alias -ftz -nbs -diag-disable 8290,8291 -I ${NETCDF_FORTRAN_ROOT}/include
%linker_options_rrtmg    -O2 -fp-model source -fno-alias -ftz -nbs -diag-disable 8290,8291 ${NETCDF_FORTRAN_ROOT}/lib/libnetcdff.so -L${NETCDF_FORTRAN_ROOT}/lib -lnetcdf
%linker_options          -O2 -fp-model source -fno-alias -ftz -nbs -diag-disable 8290,8291 ${NETCDF_FORTRAN_ROOT}/lib/libnetcdff.so -L${NETCDF_FORTRAN_ROOT}/lib -lnetcdf -Wl,-rpath,${NETCDF_FORTRAN_ROOT}/lib
%execute_command         mpirun -n {{mpi_tasks}} ./palm
```

### D. Building `rrtmg.so`, `palm`, and `combine_plot_fields.x`
1. **Full Build via `palmbuild`**:
   ```bash
   source /opt/intel/oneapi/setvars.sh --force
   cd "${PALM_ROOT}/packages/palm/model/build"
   ../bin/palmbuild -v -c default
   ```
2. **Fast Incremental Rebuild (When Modifying a Single `.f90` File)**:
   - Instead of re-running `palmbuild` (which re-copies and recompiles all 140+ files), copy only the modified `.f90` file into `${PALM_BUILD_DIR}/` and run `make -j 56 -C "${PALM_BUILD_DIR}" palm ...`.

### E. Isolated Fast Depository (`MAKE_DEPOSITORY_fast`) & Compression / SALSA Optimizations
To accelerate advection and SALSA microphysics without disturbing upstream `src/` (`MAKE_DEPOSITORY_default`) or breaking KPP Rosenbrock / SLUrb numerics:
1. **Isolated Fast Source (`${PALM_ROOT}/packages/palm/model/src_fast` + `.palm.config.fast`)**:
   - Tracked patches reside in `config/palm/patches/fast_salsa/` (`Makefile.patch`, `salsa_mod.patch`, `salsa_absolute_input_mod.patch`, `.palm.config.fast`).
   - Compiles with `-O3 -xCORE-AVX512 -qopt-zmm-usage=high -fp-model fast=1 -fno-alias -ftz -nbs` globally while overriding `chem_gasphase_mod.o slurb_mod.o: override F90FLAGS := ... -O2 -fp-model source` (`override` is required because `palmbuild` passes `F90FLAGS=...` on the `make` CLI).
   - `salsa_mod.f90` skips dead standalone `salsa_gas` 3D advection/halo swaps when `salsa_step_gases = .FALSE.`, precomputes `inv_rho_spec(1:maxspec)`, replaces the post-deposition duplicate `salsa_diagnostics` sweep with `salsa_clamp_column`, and enables `1..7` dry components in `listspec` (`SAL0090`).
2. **Parallel NetCDF-4 (`deflate = 1`) & Portal Pruning (`io:` in YAML)**:
   - Setting `io.netcdf_data_format: 5`, `io.netcdf_compression_method: "deflate"`, `io.netcdf_compression_level: 1`, `io.prune_portal_outputs: true`, and `io.dynamic_complevel: 1` writes compressed `DATA_*_NETCDF` directly from all MPI ranks (skipping `combine_plot_fields.x`), drops unused `do3d_at_begin=.true.` / `biometeorology` / `pcm_*` / unreferenced `salsa_*` fields, and shrinks `OUTPUT/` by `~11×` (`37.9–38.6 MiB` vs `426.3 MiB` per 30 min on `100 m`). Avoid `zstd` unless `hdf5`/`netcdf-c` explicitly enables `NF90_DEF_VAR_ZSTANDARD` (otherwise fails `NCF0000`).
3. **Mass-Conserving `1..7` Species SALSA Lumping (`chemistry.salsa_mass_species`)**:
   - `AirBlender` (`_reduce_salsa_mass_components` in `airblender.palm_dynamic`) conserves total dry mass when projecting 7 WRF–SALSA species onto `2–3` active components (prioritizing hygroscopic `'SO4' -> 'OC' -> 'SS'` lump targets so `'DU'` stays uncorrupted):
     - **`100 m` SLUrb**: `['DU', 'SO4']` + `dt_salsa: 15.0` cuts 3D PDEs from `85` to `30` (`2.61×` in `REAL64` -> `3.23×` / `0.069×` real time in `sp_fast`, `min R = 0.9978`).
     - **`10 m` USM/PCM**: Keep `['DU', 'SS', 'SO4']` (`dt_salsa: 5.0`) so coastal coarse sea salt retains its hygroscopicity/density in street-canyon dry deposition (`2.38×` in `REAL64` -> **`3.84×` / `0.73×` real time** in `sp_fast` + `PALM_RK3_ANISO_DIFF=1`, `min R = 0.9973`); full `['SO4', 'OC', 'BC', 'DU', 'SS', 'NO', 'NH']` remains available in YAML.
     - Keep `radiation.dt_radiation: 60.0` (coarsening to `300 s` saves `< 0.1%` CPU while shifting convective eddy phases `R = 0.9675`).

### F. Mixed-Precision (`MAKE_DEPOSITORY_sp_fast`), RK3 Anisotropic Diffusion & OpenACC GPU Findings (`v25.10.1`)
1. **Isolated Mixed-Precision Build (`${PALM_ROOT}/packages/palm/model/src_sp_fast` + `.palm.config.sp_fast`, tracked in `config/palm/patches/sp_fast/`)**:
   - Compiles with `-D__single_precision` + `-O3 -xCORE-AVX512 -qopt-zmm-usage=high -fp-model fast=1 -fno-alias -ftz -nbs` (doubling AVX-512 SIMD width to `16` floats/register and halving 3D bandwidth), while retaining `REAL(dp)` internally for KPP gas-phase chemistry (`wp_kpp => dp` in `chem_gasphase_mod.f90` + `override F90FLAGS -O2 -fp-model source` on `chem_gasphase_mod.o` and `slurb_mod.o`), `equilibration` convergence (`1.0E-12_dp` in `salsa_mod.f90`), and PRNG seed/Box-Muller math:
     - **`random_generator_parallel_mod.f90` seed fix**: Uses exact `INT(..., idp)` arithmetic at lines `129` and `176` instead of `REAL(wp)` `-1E9` arithmetic (which quantized every 64 grid columns onto duplicate seeds in `REAL32`), plus `REAL(dp)` `amm` / `gasdev_s` / `random_function_mod.f90` / `random_gauss.f90`.
     - **`slurb_mod.f90` subnormal clamp**: Clamps non-negative `hw_can` / `z0_urb < 1.0E-30_wp` (flushed by `-ftz` from `float64` NetCDF drivers) to `1.0E-30_wp` before `check_grid_variable_1d_real` (`SLU0019`).
     - **`chemistry_model_mod.f90` (`chem_statistics`)**: Uses local `tn_l` instead of writing to `INTENT(IN)` `tn`.
2. **RK3 3D Anisotropic Diffusion Limit (`PALM_RK3_ANISO_DIFF`, `src_sp_fast/timestep.f90`)**:
   - Under `timestep_scheme == 'runge-kutta-3'`, uses `dxyz2_min(k) = 0.50 / (1/dx2 + 1/dy2 + 1/dzw(k)**2)` (scaled afterwards by `cfl_factor`) instead of the isotropic Euler bound `MIN(dx2, dy2, dzw(k)**2) * 0.125`.
   - Enable **`PALM_RK3_ANISO_DIFF=1`** on stretched urban `10 m` grids (`dx=10 m, dz=3 m` -> **`0.727×–0.734×` sub-real-time**, `min R = 0.9973`), and set **`PALM_RK3_ANISO_DIFF=0`** on coarse `100 m` grids (`dx=100 m, dz=25 m`) to avoid coarse convective plume drift.
3. **Experimental GPU OpenACC Build (`MAKE_DEPOSITORY_gpu_sp`, `config/palm/patches/gpu_sp/`)**:
   - Compiles with NVHPC (`mpif90` / `nvfortran`) using `-O3 -acc=gpu -gpu=cc<ARCH>,mem:managed -Mbackslash -Kieee` linked against NVHPC parallel HDF5/NetCDF-4 (`--with-zlib=/usr`; do not shadow system `libz.so.1`).
   - Requires `npex >= 2` and `npey >= 2` (`STG0013` with `nesting_offline = .TRUE.`), `UCX_TLS=sm,self` (`OMPI_MCA_coll_hcoll_enable=0`, `PGI_ACC_NOTIFY=0`) to avoid `localized_raytracing` `MPI_BOTTOM` Bsend stalls, and a `slurb` host-execution guard (`run_on_device`) in `surface_layer_fluxes_mod.f90` (`calc_rib`, `calc_ol`).
   - Because `chem.reactions`, `salsa processes`, `urban_surface`/`slurb`, and `offline nesting` remain host-bound in `v25.10.1`, running `>= 4` MPI ranks on a **single GPU** is ~`12×–14×` slower (`8.72×` real time on `10 m`) than `20–24` AVX-512 mixed-precision CPU cores due to Unified Memory page faults in `poismg` / `exchange_horiz_rb`; multi-rank GPU acceleration requires `1` dedicated GPU per MPI rank.

---

## 2. WRF-Chem to PALM-4U Dynamic Driver Conversion (`_dynamic`)

Implemented in `AirBlender` (`airblender.palm_dynamic` + conservative modal-to-sectional kernel in `airblender.physics.salsa_remap`, exposed via `airblender wrf2palm` and thin `oper_forecast.preprocessing.palm` shims), supporting both `100 m` SLUrb (`palm_doha_100m.yaml`) and `10 m` building-resolving (`palm_doha_10m.yaml` / `palm_doha_chem.yaml`) tiers.

### A. Parent Domain Selection, Grid Mapping & Sub-Cropping
- Automatically selects `${WRF_OUTPUT_DIR}` **`wrfout_d02_*`** (`2 km`) when it encloses the PALM bounding box and covers the forecast window, falling back cleanly to **`wrfout_d01_*`** (`10 km`), and crops the WRF horizontal window around the PALM target box (`pad_cells = 3`).
- Reads grid geometry (`origin_x`, `origin_y`, `origin_z`, `origin_lat`, `origin_lon`, `rotation_angle`, `crs`) directly from `${PALM_STATIC_FILE}` and domain parameters (`nx`, `ny`, `nz`, `dx`, `dy`, `dz`, `dz_stretch_level`, `dz_stretch_factor`, `dz_max`) from YAML.
- Projects PALM staggered (`xu`, `yv`, `zw`) and cell-center (`x`, `y`, `z`) coordinates onto the WRF LCC grid, performing bilinear horizontal interpolation and vector wind rotation (`u`, `v`) to PALM local coordinates.

### B. Near-Ground Vertical Adaptation (`PALM-meteo` GMD 2026 Methodology)
- Reference: Krč et al. (2026), *PALM-meteo 2.8: Processor of PALM meteorological input data*, Geosci. Model Dev., 19, 4071–4093, `https://gmd.copernicus.org/articles/19/4071/2026/`.
- Shifts WRF geopotential heights (`(PH + PHB)/g`) relative to local WRF terrain (`HGT`) onto PALM height above ground (`z_agl`), clamps scalar and wind profiles smoothly below the lowest WRF half-level, and hydrostatically reduces surface pressure to `origin_z`.

### C. 3-Mode Chemistry & 7-Species Absolute WRF–SALSA Coupling (`CHEM_OPT = 100`)
- **Strict Mechanism Validation**: Inspects the `CHEM_OPT` global attribute in every `wrfout_*` file against `chemistry.wrf_chem_opt` (`100`: `RACM_KPP_MADE_SORGAM_GOCART`), raising a `ValueError` on mismatch.
- **YAML-Selectable Simulation Modes (`chemistry.palm_mode`)**:
  1. **`phstatp-salsa` (default, `115` fields, `absolute_mass_number_v1` schema)**:
     - **Meteorology + PHSTATP**: LOD2 `u`, `v`, `w`, `pt`, `qv`, `surface_forcing_surface_pressure`, plus `no`, `no2`, `o3` (`ppmv` $\rightarrow$ `ppm`) and `PM10` ($\mu\text{g/m}^3 \rightarrow \text{kg/m}^3$, set `bc_cs_t = 'dirichlet'`).
     - **Conservative 7-Species × 10-Bin WRF–SALSA Remapping (`airblender.physics.salsa_remap`)**: Maps 41 WRF MADE/SORGAM+GOCART mass fields and 3 modal numbers (`nu0`, `ac0`, `corn`) onto 10 sectional SALSA bins (`3–50 nm`, `50 nm–10 µm`) and **7 dry components (`SO4, OC, BC, DU, SS, NO, NH`)** in `kg/m³` and `#/m³`.
     - **`antha` Exclusion & Audit Budgets**: Excludes unspeciated coarse anthropogenic `antha` (`antha_policy: exclude`), writes `*_unresolved_aerosol_mass` diagnostics, and floors the 5 SALSA precursor gases (`H2SO4`, `HNO3`, `NH3`, `OCNV`, `OCSV`) at `1.0 #/m³` when `nlcnd = .FALSE.`, `nsnucl = 0`.
  2. **`phstatp` (`55` fields)**: Strips `&salsa_parameters` and `salsa_*` outputs for gas-phase chemistry + passive `PM10` only.
  3. **`meteorology` (`31` fields)**: Strips both `&chemistry_parameters` and `&salsa_parameters` for pure 3D urban flow/thermodynamics.
  *(Legacy `legacy_3spec` (`97` fields, `mass_fracs_a` `['OC', 'DU', 'SS']`) remains supported for archival comparisons.)*

---

## 3. Operational Execution, 1-Minute Cadence & Output Processing

Implemented in `src/oper_forecast/preprocessing/palm/palm_setup.py` and wired into `src/oper_forecast/cli.py` (`model: "palm"`). Supports comma-separated chained tiers via `PALM_MODEL_CONFIGS` / `--palm-configs` (e.g. `100 m` SLUrb followed by `10 m` USM/PCM).

### A. CLI Commands
```bash
# 1. Generate PALM dynamic driver from WRF-Chem wrfout (auto-selects d02 -> d01 fallback)
PYTHONPATH=src "${PYTHON_BIN}" -m oper_forecast.cli prep-icbc \
    --config "${PALM_CONFIG}" \
    --date "${START_DATE}"

# 2. Scaffold PALM cycle workspace (INPUT/, MONITORING/, run/, OUTPUT/), render PARIN (1-min output), generate runPalm.sh
PYTHONPATH=src "${PYTHON_BIN}" -m oper_forecast.cli setup-workspace \
    --config "${PALM_CONFIG}" \
    --date "${START_DATE}"

# 3. Execute PALM-4U MPI simulation and combine_plot_fields.x
bash "${PALM_WORK_DIR}/${RUN_NAME}/${CYCLE_ID}/run/runPalm.sh"
```

### B. Workspace Layout, File Activation Table & Graceful Mid-Run Stop
Inside `${PALM_WORK_DIR}/${RUN_NAME}/${CYCLE_ID}/`:
- `INPUT/${CASE_NAME}_p3d` — Rendered namelist (`origin_date_time`, `end_time`, `npex`, `npey`, `dt_data_output = 60.0 s`, mode-filtered `&chemistry_parameters` / `&salsa_parameters`).
- `INPUT/${CASE_NAME}_static` — Symlink to `${PALM_STATIC_FILE}` (and `_slurb` -> `${PALM_SLURB_FILE}` for `100 m` SLUrb).
- `INPUT/${CASE_NAME}_dynamic` — Generated PIDS dynamic driver (`24h` operational window).
- `run/` — Execution directory where `runPalm.sh` removes stale `DO_STOP_NOW` / `DO_RESTART_NOW` / `PLOT*` files and links:
  - `PARIN -> ../INPUT/${CASE_NAME}_p3d`
  - `PIDS_STATIC -> ../INPUT/${CASE_NAME}_static`
  - `PIDS_SLURB -> ../INPUT/${CASE_NAME}_slurb` *(when configured)*
  - `PIDS_DYNAMIC -> ../INPUT/${CASE_NAME}_dynamic`
  - `RRTMG_LW -> ${PALM_ROOT}/packages/palm/model/lib/rrtmg/share/data/rrtmg_lw.nc`
  - `RRTMG_SW -> ${PALM_ROOT}/packages/palm/model/lib/rrtmg/share/data/rrtmg_sw.nc`
  - `palm -> ${PALM_BUILD_DIR}/palm`
  - `combine_plot_fields.x -> ${PALM_BUILD_DIR}/combine_plot_fields.x`
- `OUTPUT/` — Final combined 1-minute NetCDF outputs (`DATA_1D_PR_NETCDF`, `DATA_2D_XY_NETCDF`, `DATA_MASK_NETCDF_M001`, `DATA_3D_NETCDF`).
- **Graceful Early Termination (`DO_STOP_NOW`)**: Creating `touch "${PALM_WORK_DIR}/${RUN_NAME}/${CYCLE_ID}/run/DO_STOP_NOW"` triggers PALM's native end-of-timestep exit (`PAC0004`), cleanly flushing open NetCDFs so `combine_plot_fields.x` and downstream portal export preserve all completed 1-minute steps without corruption.

### C. Known Gotchas, Multigrid Decomposition & Troubleshooting
1. **Optimal MPI Decomposition for Multigrid Pressure Solver**:
   - PALM's geometric multigrid solver (`psolver = 'multigrid'`) halves the local subdomain dimensions `(nx+1)/npex`, `(ny+1)/npey`, `nz` at each coarsening level:
     - **`100 m` SLUrb (`192 × 192 × 32`)**: `npex = 6, npey = 4` (`24` physical ranks) gives `32 × 48 × 32` subdomains, paired with `loop_optimization: "cache"`, `mg_switch_to_pe0_level: -1`, `cycle_mg: "v"`, `mg_cycles: 2` (`ws-scheme` forbids `call_psolver_at_all_substeps = .FALSE.` via `PAC0034`).
     - **`10 m` USM/PCM (`200 × 200 × 48`)**: On `24`-core single-socket workstations, **`npex = 10, npey = 2` (`20` dedicated physical P-cores)** outperforms `npex = 5, npey = 5` (`25` ranks pinned `0-23,47`) because PALM executes synchronous 3D `exchange_horiz` halo barriers every RK3 substep — placing 1 rank on an SMT sibling stalls all ranks on that core (`exchange_horiz` inflated `5.2×`: `40.4 s -> 208.5 s`). Reserve `npex = 5, npey = 5` (`40 × 40 × 48` square MG subdomains) strictly for nodes with `>= 25` physical cores.
2. **Intel oneAPI `vars.sh` Unbound Variable (`OCL_ICD_FILENAMES`)**:
   - Never place `set -u` (`set -euo pipefail`) *before* `source "${ENV_SCRIPT}" && ${MODULE_ENV_CMD}` in `runPalm.sh`; always enable `set -euo pipefail` *after* environment activation.
3. **Intel Fortran `-fpe0` False Positive Traps in Vectorized Loops**:
   - Avoid `-fpe0` in `%compiler_options` when compiling PALM-4U with `mpiifx` (`QNaN` in SIMD lanes raises `forrtl: error (65): floating invalid`). Use `-O2 -fp-model source -fno-alias -ftz -nbs`.
4. **Post-Run `combine_plot_fields.x` & `PLOT2D_XY_*` Hygiene**:
   - Always run `./combine_plot_fields.x` immediately after `mpirun ./palm` finishes and purge leftover per-rank binary chunks (`PLOT2D_XY_*`, `PLOT3D_DATA_*`) once `DATA_*_NETCDF` files are archived in `OUTPUT/`.
5. **Nocturnal High-RH `SAL0029` Oscillation & Parallel HDF5 `MPI_FINALIZE` Deadlock**:
   - Under nocturnal supersaturation (`PAC0201`, clamped `zrh = 0.98`), `salsa_mod.f90:equilibration` (subrange 1a) can hit 1,000 undamped Picard iterations (`SAL0029`) on a single MPI rank; under default `abort_mode = 1`, `local_stop` invokes `MPI_FINALIZE`, which deadlocks inside parallel HDF5 collective close (`H5F_try_close -> PMPI_Barrier`) while peer ranks wait in `exchange_horiz`. Terminate hung runs via process/service stop rather than `DO_STOP_NOW` (which is only polled between completed steps).
