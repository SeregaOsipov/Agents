# Global Scientific Python & Modeling Rules

## 1. Scientific Rationale & Physical Context in Code Comments (Mandatory)
Whenever writing or modifying Python code involving atmospheric/oceanic physics, chemistry, satellite operators, or data assimilation:
- **Explain the physical WHY, not just syntax**: Every non-trivial numerical approximation, boundary condition, or choice of data source MUST include concise inline comments and docstrings explaining the physical/mathematical justification so the reasoning stays self-contained for future paper revisions and audits.
- **Explicitly document vertical/horizontal grid & boundary decisions**: Whenever code alters layer thicknesses (`dP`, `dz`), reconstructs half-levels (`p_top`, `PSFC`, `HYBRID_OPT`), applies stratospheric/top closures (e.g., filling `[p_sat_top, p_top]` with satellite a-priori `x_a` to nullify unmodeled `A_l * (x_mod - x_a)`), or holds PBL values across terrain mismatches (`P_sfc^{sat} > P_sfc^{mod}`), document what invariant is conserved (dry mass, total `dP`, kernel identity).
- **Intensive vs. Extensive variables & Units**: Explicitly state physical units (`Pa`, `mol m-2`, `mol m-3`, `ppmv`, `kg kg-1`) and distinguish intensive ratios/concentrations from extensive layer masses (never linearly interpolate extensive layer masses like `air_mass_dry` across grids).
- **Equations & Primary References**: Cite governing PUM/ATBD sections/equations or physical standards (e.g., CIPM-2007 dry-air molar mass `28.96546e-3 kg mol-1`) and justify recommended CLI/API defaults vs. sensitivity options directly in code comments and `argparse` `help` strings.

## 2. Scientific Python Environment & Paths
- Never use system Python (`/usr/bin/python3`) or `pip --user`. Use the dedicated Conda/Mamba environment (`py312` under `${HOME}/apps/miniforge3/envs/py312`, activated via `gogomamba && mamba activate py312`), preferring `mamba` over `pip`.
- Parameterize machine paths via environment variables or repository YAML configs rather than hardcoding personal paths inside shared library code.
- Consult the `python-modeling` skill for detailed workflows (`xarray`, `xoak`, `airblender`, figure standards).
