# Forecasting National Weekly Influenza-Like Illness Activity (CDC ILINet)

NUTDTS 816 group project, Group A — Chioma Agu (252325002) and Alpha G. Gray (252325003).

## Problem

Can national weekly influenza-like illness (ILI) activity be forecast 1–8 weeks ahead well enough to give the Director of CDC's Influenza and Respiratory Viruses Division (IRVD) a useful, transparent benchmark outlook, and which model family should be trusted?

The target is `% WEIGHTED ILI` from CDC ILINet: the percentage of outpatient visits associated with influenza-like illness. It is **not** confirmed influenza, hospitalisations or deaths.

Two model families are compared fairly, against a seasonal-naive benchmark, on 26 rolling origins (four flu seasons) at horizons 1–8 weeks:

| Family | Model |
|---|---|
| Classical | Fourier regression (3 annual harmonics) with ARIMA(1,0,1) errors |
| Later-course | LightGBM, direct multi-horizon quantile regression (median + 10th/90th percentiles) |
| Benchmark | Seasonal naive (value 52 weeks earlier) |

Metrics by horizon: MASE, MAE, RMSE, and empirical coverage of the nominal 80 % prediction intervals. The notebook also gives a paired bootstrap comparison, error analysis by epidemic phase, an eight-week forecast and a monitoring back-test.

**Headline results** (details in the report): Fourier + ARIMA has the lowest average MASE (0.62 vs 0.70 for LightGBM and 1.03 for seasonal naive) and its intervals cover 85 % of outcomes; the difference from LightGBM is not statistically clear; both models under-forecast sharp surges.

## Data provenance

* Source: CDC FluView Interactive, national-level ILINet, weekly (https://gis.cdc.gov/grasp/fluview/fluportaldashboard.html).
* File: `data/CDC_ILINet_National_2010_2026_clean.csv` — 839 weekly rows, 2010-W40 to 2026-W43, 15 columns (only `REGION TYPE`, `YEAR`, `WEEK` and `% WEIGHTED ILI` are used; `AGE 25-64` is empty).
* SHA-256: `ac141fcd0defefbd4dadfc762e3d4e9e19d8afe6e2c7f02a4ad896de9e51f29a` (also in `data/SHA256SUM.txt`). The notebook checks it and warns if a different export is used.
* Download date: the file was exported from CDC on 5 November 2026.
* If you refresh the file, re-run the whole notebook; results will change.

## How to run

**Google Colab (recommended, about 2 minutes on a fresh runtime):**

1. Open the notebook in Colab: https://colab.research.google.com/github/alphagbessaygray-max/NUTDTS816-GroupA-CDC-ILINet-Forecasting/blob/main/CDC_ILINet_Forecasting.ipynb
2. Choose *Runtime → Run all*.

The notebook finds the data in `data/`, otherwise downloads it from this repository (`GITHUB_RAW_URL` in section 2 already points here), otherwise asks you to upload the CSV.

Repository: https://github.com/alphagbessaygray-max/NUTDTS816-GroupA-CDC-ILINet-Forecasting

**Locally:**

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute CDC_ILINet_Forecasting.ipynb --output CDC_ILINet_Forecasting.ipynb
```

Tables and figures are written to `outputs/tables/` and `outputs/figures/`; every number and figure in the report comes from these files.

## Repository contents

| Path | Contents |
|---|---|
| `CDC_ILINet_Forecasting.ipynb` | Full analysis with saved outputs |
| `data/` | CDC ILINet national CSV and checksum |
| `outputs/figures/`, `outputs/tables/` | Figures and tables produced by the notebook |
| `report/Group_A_CDC_ILINet_Report.pdf` | Final report |
| `requirements.txt` | Pinned package versions (tested on Python 3.13) |
| `LICENSE` | MIT licence for the code (data are CDC public data) |

## Reproducibility notes

* Pinned versions: `lightgbm==4.7.0` and `statsmodels==0.15.0` are installed by the notebook's first cell; full tested versions are in `requirements.txt`. Colab's own NumPy/pandas are left in place.
* Fixed seed (42); LightGBM runs with `n_jobs=1` so results are deterministic.
* The notebook contains a leakage test (forecasts at an origin do not change if later observations are altered) and a PASS/CHECK table of integrity checks.
* Forecasts are model estimates, not observed CDC values or clinical predictions. The data end at 2026-W43; refresh before use.

## Contribution and AI-use statements

Both statements are in Appendices A and B of the report (`report/Group_A_CDC_ILINet_Report.pdf`).

## Licence

Code: MIT (see `LICENSE`). Data: CDC FluView ILINet export; cite CDC FluView as the source.
