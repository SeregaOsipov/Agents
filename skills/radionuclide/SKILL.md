---
name: radionuclide
description: >-
  Use this skill when compiling, configuring, staging, executing, or post-processing operational WRF-Chem radionuclide dispersion simulations (`WRF-middle-east-tracer` branch `oper-isotope-v4.6.1`, `chem_opt=100` + `tracer_opt=0` + `rn_opt=1`). Covers `WRF_DIR` compile isolation, Fukushima-reference I-131/Cs-137 source terms, Fuchs-Sutugin gas-to-aerosol adsorption (`rn_upt_opt=2`, Noguchi 1990 `rn_upt_gamma=0.012`), host aerosol wet washout (`rn_wdep_host_opt=1`), land vs two-film sea-water iodine dry deposition (`rn_iodg_ddep_opt=3`), Option 1A donor CAMS IC/BC transfer, derived 2D budget/impact post-processing, and Dusty Earth `log_scale` `float32` export. All paths are parameterized; ask the user for any missing paths.
---

# Operational Radionuclide Dispersion Modeling (`WRF-radionuclide`)

Runbook for configuring, compiling, running, and visualizing `I-131` and `Cs-137` dispersion simulations coupled to full `MADE-SORGAM` + dust chemistry (`chem_opt = 100`) on `WRF-middle-east-tracer` (`oper-isotope-v4.6.1`).

> **CRITICAL AGENT INSTRUCTION (Path Parameterization & Interactive Disambiguation):**
> All paths below are parameterized (`${VAR}`). Never hardcode workstation- or user-specific directories. Verify or ask the user for `${WRF_RN_DIR}`, `${RN_WORK_DIR}`, `${RN_TEMPLATE_DIR}`, `${MAIN_WRF_WORK_DIR}`, `${MAIN_WPS_DIR}`, `${CAMS_DIR}`, and `${DUSTY_EARTH_DIR}` if missing.

---

## 1. Environment Variables & Path Glossary

| Variable | Description |
| :--- | :--- |
| `${WRF_RN_DIR}` | Source & compiled build root of `WRF-middle-east-tracer` (branch `oper-isotope-v4.6.1`) |
| `${RN_WORK_DIR}` | Radionuclide scenario root (`<plant_id>/run`, `<plant_id>/output/<cycle>`, `derived/<cycle>`) |
| `${RN_TEMPLATE_DIR}` | Dedicated isolated template directory linked to `${WRF_RN_DIR}/main/*.exe` |
| `${MAIN_WRF_WORK_DIR}` | Operational air-quality `WRF-Chem` workspace supplying donor `wrfinput_d01`, `wrfbdy_d01`, `wrfchemi_d01*` |
| `${MAIN_WPS_DIR}` | Main cycle WPS directory supplying `met_em.d01.*.nc` |
| `${CAMS_DIR}` | Regional CAMS/IFS raw NetCDF directory (`AirBlender` fallback) |
| `${DUSTY_EARTH_DIR}` | Dusty Earth visualization exporter & frontend checkout |
| `${ENV_SCRIPT}` | Compiler/module bootstrap script (e.g., `${HOME}/.commonrc`) |
| `${MODULE_ENV_CMD}` | Environment loader (`gogowrfchem`) |

---

## 2. Compilation (`WRF-middle-east-tracer`, `oper-isotope-v4.6.1`)

Always keep `${WRF_RN_DIR}` separate from the standard air-quality `${WRF_DIR}` and `${RN_TEMPLATE_DIR}` separate from `${TEMPLATE_DIR}` so standard air-quality builds are never overwritten.

```bash
export MODULES_PAGER=""
export PAGER="cat"
source "${ENV_SCRIPT}"
${MODULE_ENV_CMD}

# CRITICAL: gogowrfchem typically exports WRF_DIR to the main WRF checkout and J="-j 24".
# Override BOTH explicitly after calling ${MODULE_ENV_CMD}:
export WRF_DIR="${WRF_RN_DIR}"
export J="-j 6"

cd "${WRF_RN_DIR}"
cp "${MAIN_WRF_DIR}/configure.wrf" configure.wrf   # Ensure zero references to main WRF tree
./compile em_real >& log.compile_wrf_rn
ls -lh main/{wrf,real,ndown,tc}.exe
```

**Important source characteristics on `oper-isotope-v4.6.1`**:
- `chem/emissions_driver.F`: routes host dust emissions via `module_aerosols_soa_vbs_het` (`02335bbe`).
- `chem/chem_driver.F` & `chem/module_input_tracer.F`: accept `REAL*8` `curr_secs` and `curr_secs + DBLE(grid%dt)` in `rn_decay`, `rn_release`, and `set_isotope_tracer` for exact timing across adaptive `dt` (`use_adaptive_time_step = .true.`) and segmented warm restarts.
- `Registry/registry.chem`, `chem/module_dep_simple.F`, `chem/dry_dep_driver.F`: implement `rn_iodg_ddep_opt = 3` (`rn_iodg_rc_sea`, `rn_iodg_sea_alpha`), selecting land `rn_iodg_rc` vs. dynamic Wanninkhof (2014) + Sander (2023) two-film sea-water `r_c` across both USGS (`iswater_temp`) and MODIS (`ISWATER`, `ISLAKE`) water masks.

---

## 3. Physics Switches & Point-Source Naming Rules

### Recommended Physics (`&dynamics` + `&chem`)
```fortran
&dynamics
 tracer_opt                          = 0,        ! Operational run omits Stage-0 passive isotope1/2 tracers
 tracer_adv_opt                      = 2,
/

&chem
 chem_opt                            = 100,
 ne_area                             = 123,      ! Accommodate gas + aer + 5 RN chem species
 conv_tr_wetscav                     = 0,        ! Required with rn_wdep_opt > 0 to avoid double scavenging
 iso_conv_wetscav                    = 0,
 rn_opt                              = 1,
 rn_init_aj                          = 0.,
 rn_iod_frac_part                    = 0.5,      ! 50% iodg / 50% iodaj I-131 partitioning
 rn_coag_opt                         = 1,        ! Fine -> coarse dust coagulation (iodaj->iodac, csaj->csac)
 rn_coag_factor                      = 1.,
 rn_upt_opt                          = 2,        ! Fuchs-Sutugin iodg uptake onto MADE-SORGAM + dust
 rn_upt_gamma                        = 0.012,    ! Noguchi et al. (1990) I2 on atmospheric aerosol
 rn_settle_opt                       = 0,
 rn_aer_ddep_opt                     = 1,
 rn_iodg_ddep_opt                    = 3,        ! Land vs two-film sea-water dry deposition
 rn_iodg_vd                          = 0.,
 rn_iodg_rc                          = 330.,
 rn_iodg_rc_sea                      = -1.,      ! < 0 uses dynamic Wanninkhof/Sander two-film sea uptake
 rn_iodg_sea_alpha                   = 5.,
 rn_iodg_dvj                         = 0.096,
 rn_wdep_opt                         = 1,        ! Stratiform + convective wet washout with re-evap
 rn_wdep_scale                       = 1.,
 rn_wdep_host_opt                    = 1,        ! Scavenge host MADE aerosol consistently with uptake
/
```

### Critical Grid & Namelist Safeguards
1. **Coastal Source Cell Lookup (`LANDMASK = 1`)**: Locate each NPP `(iso1_i, iso1_j)` / `(iso2_i, iso2_j)` on an interior `LANDMASK >= 0.5` cell (`require_land=True`) away from the lateral boundary sponge (`spec_bdy_width = 5`).
2. **Fortran Real Formatting**: Format namelist reals with an explicit decimal or exponent (`-1.`, `5.`, `0.`, `5e+14`, `4e+13`) so Fortran namelist readers never misparse tokens.
3. **`iofields` Case Sensitivity & Symlink Safety**:
   - WRF Registry exports radionuclide diagnostic arrays in uppercase in `wrfout_d01` (`RN_DDEP_IODG`, `RN_UPT_IODJ`, `RN_UPT_IODC`, `RN_WDLS_*`, `RN_WDCV_*`, `RN_LOSSJC`, `RN_KUPT`, `RN_DG*`), while tracer/chem states are lowercase (`iodg`, `iodaj`, `iodac`, `csaj`, `csac`, `isotope1`, `isotope2`). Post-processors should match variables case-insensitively.
   - Always resolve `${IOFIELDS_FILE}` cleanly to an absolute path (`Path.resolve()`) before symlinking into `${RUN_DIR}`.

---

## 4. Option 1A Zero-Duplicate Execution & Donor IC/BC Transfer

Instead of running duplicate CAMS downloads, `geogrid`, `metgrid`, `HERMESv3`, and `AirBlender` interpolation per NPP:

1. Run **Main WRF-Chem** Segment `k` first to produce `met_em.d01.*`, `wrfchemi_d01*`, `wrfinput_d01`, and CAMS-injected `wrfbdy_d01`.
2. In an isolated `${RN_WORK_DIR}/shared_staging_seg<k>` directory:
   - Execute `${WRF_RN_DIR}/main/real.exe` **once** against the main cycle's `met_em.d01.*`.
   - Copy all `116` CAMS host chemistry/aerosol species from Main WRF `wrfinput_d01` (`Seg 1`, checking donor `wrfinput_d01` `Times[0] == seg_start` independently from rolling donor `wrfbdy_d01`) and `wrfbdy_d01` (`copy_cams_chem_from_donor`), falling back to `AirBlender` (`run_wrf_icbc`) if donor timestamps differ (e.g., standalone backfill on a later day).
   - **Zero RN Background (`_zero_rn_fields`)**: Explicitly overwrite `iodg`, `iodaj`, `iodac`, `csaj`, `csac`, `isotope1`, `isotope2` (and `_BXS/BXE/BYS/BYE/BTXS/BTXE/BTYS/BTYE` boundary arrays) to `0.0` so `real.exe` default profiles (`~1e-22`) never contaminate `t = 0`.
   - Copy independent `wrfinput_d01`, `wrfbdy_d01`, `wrflowinp_d01`, and `wrffdda_d01` files to each NPP `${RUN_DIR}` and symlink `wrfchemi_d01*` from `${MAIN_WRF_WORK_DIR}/run`, creating **both** `:00:00` and `_00_00` aliases so `nocolons = .true.` + `io_style_emissions = 2` matches cleanly.
3. Execute `${WRF_RN_DIR}/main/wrf.exe` sequentially per plant under `${OPER_FORECAST_COMPUTE_LOCK}` (`mpirun` over physical P-cores with explicit `nproc_x`, `nproc_y`).
   > **CRITICAL TEST ISOLATION RULE:** Unit and dry-run pipeline tests MUST isolate `${WORK_DIR}`, `${OPER_FORECAST_COMPUTE_LOCK}`, and `${OPER_FORECAST_LOG_ROOT}` via temporary directories; otherwise end-of-cycle `wrfrst_d0*` cleanup can delete live `${RN_WORK_DIR}` restart checkpoints.
4. For standalone multi-segment backfill execution after Main WRF completes:
   ```bash
   python -m oper_forecast.cli run-radionuclide \
       --date "${CYCLE_DATE}" \
       --configs "${RN_BUSHEHR_YAML},${RN_BARAKAH_YAML}" \
       --main-config "${MAIN_WRF_YAML}" \
       --cluster "${CLUSTER_PROFILE}"
   ```

---

## 5. Derived Diagnostics & Portal Visualization (`Dusty Earth`)

1. **Derived 2D NetCDF + Stakeholder Screening (`radionuclide_postproc.py`)**:
   - Computes compressed `rn_derived_<plant>_<cycle>.nc` (`23` RN variables: `12` physical concentration/deposition/speciation fields `rn_i131_{sfc,col,dep,ddep,wdep,upt,gas_pct,coarse_pct}`, `rn_cs137_{sfc,col,dep,coarse_pct}`, plus `11` stakeholder & IAEA emergency screening diagnostics: static 2D `rn_{i131,cs137}_toa`, `rn_i131_duration`, `rn_breakeven_release`, and cumulative `rn_{i131,cs137}_tic`, `rn_dose_thyroid_child` [50 mSv limit], `rn_dose_effective_7d` [100 mSv limit], `rn_{i131,cs137}_leafy_oil7` [1000/200 Bq/kg on `near_land`], `rn_iaea_screening`, alongside `U10`, `V10`, `T2`). Supports `--source-term NUC=BQ` linear rescaling without rerunning WRF.
   - Writes `qatar_impact_<plant>_<cycle>.json`/`.csv`, `stakeholder_sites_<plant>_<cycle>.csv` (per-unit-release $\chi/Q$, $E/A$, $\text{dep}/A$ + doses across 8 Qatar receptors with `still_rising_at_end` flags), `stakeholder_summary_<plant>_<cycle>.txt`, and decayed domain activity closure ratio $(M_{\text{air}} + M_{\text{dep}}) / M_{\text{released,decayed}}$ (expected `~1.0` prior to domain outflow).
2. **Dusty Earth Export (`--rn-root`)**:
   - Pass `--rn-root "${RN_RUN_ROOT}"` to `dusty.cli` (via `deploy_to_portal.sh`).
   - Preserve air-quality defaults: keep `radionuclide` models sorted *after* standard air-quality domains so `wrf_d01` remains `default_model`, and exclude `radionuclide` from WebGL auto-zoom switching (`_evaluateAutoModel`).
   - **Static Summary & Data Integrity Guards**:
     - Static 2D cycle summaries (`rn_*_toa`, `rn_i131_duration`, `rn_breakeven_release`) export once to `static.bin` and link across all timesteps so isochrones appear at `T+00` beneath wind streamlines without frame duplication.
     - Do **not** `uint16`-quantize `log_scale` or `radionuclide` fields (`float32` only across multi-decade concentrations).
     - Probe `t > 0` in addition to `t = 0` during variable discovery so percentage speciation fields (all-`NaN` when total column activity is zero at `t = 0`) are exported cleanly.
