# Energy-intensive-adaptation
# Additional materials

This repository contains additional materials for the paper "Energy-intensive adaptation offsets climate-driven productivity losses under sustained growth, while residual damages remain regressive".
The paper projects to 2100 the labour productivity losses caused by climate change and how far energy-intensive adaptation can offset them.
Panel regressions on ILO, ERA5 and IEA data estimate how heat and cold affect value added per worker in indoor and outdoor sectors and how the energy used for cooling and heating dampens the effect.
The WITCH integrated assessment model implements these estimates with endogenous warming, energy supply, emissions and investment in air-conditioning (AC) equipment, under three adaptation levels (LOW, MED, HIGH).

The WITCH model is open source and can be downloaded from [github.com/witch-team/witchmodel](https://github.com/witch-team/witchmodel).

## Content of the repository

The released repository ADDITIONAL_MATERIALS contains three folders.

### results

| File | Content |
|---|---|
| `RESULTS_COMPARISON.gdx` | WITCH output of the eight runs of the study, merged in one GDX file with the key variables of the paper |
| `RESULTS_COMPARISON.gsp` | GAMS Studio project that opens the GDX file |

| Run | Scenario |
|---|---|
| `results_ssp2_curpol` | Reference run, SSP2 under current policies, without climate impacts on labour and without adaptation |
| `results_enada_labour_curpol_low`, `_med`, `_high` | Impact and adaptation runs under current policies, with the LOW, MED and HIGH adaptation levels |
| `results_ssp2_bau` | Reference run, SSP2 without climate policies (roll-back sensitivity) |
| `results_enada_labour_BAU_low`, `_med`, `_high` | Impact and adaptation runs without climate policies, with the LOW, MED and HIGH adaptation levels |
