# Space Weather & Satellite Solar Array Telemetry Analytics

Can we predict a satellite’s solar array power well enough to notice when a panel is degrading, and does space weather affect that power?

This project analyses 27 days of May 2024 data (including a geomagnetic storm, minimum SYM-H of −497 nT) from two solar panels and GOES / space weather measurements.

## Key findings

- **The orbit drives the power.** The orbit is 90 minutes long, split into about 45 minutes of sunlight and 45 minutes of eclipse.
- **A simple model is enough.** An 18-number phase lookup table performs as well as gradient boosting.
- **No practically meaningful space weather effect** was found in this dataset. All 27 storm / proton event vs quiet comparisons are equivalent to zero within ±1%, and no delayed relationship (0–48 h) survives correction.
- **Daily averages are useful for monitoring.** With artificially injected losses on the test period, a daily-mean alarm caught a 5% loss on 4 of 4 days and a 1% loss on 3 of 4.

> **Important:** the telemetry shows signs of being **simulated** (independent Gaussian-like noise and a perfectly periodic eclipse pattern). These results are not evidence that real solar arrays are immune to space weather.

## Results (final test: May 24–27)

| Model | RMSE, total power (W) | RMSE, sunlit power (W) |
|---|---|---|
| Orbit physics rule | 0.187 | 0.157 |
| Phase lookup table | 0.168 | 0.157 |
| Gradient boosting | 0.167 | 0.158 |
| LSTM | 0.169 | 0.157 |

Gradient boosting beats the physics rule on total power with statistical significance, but the difference (0.020 W) is below the practical margin of 0.044 W.

The high R² on total power (about 0.99) mostly reflects telling sunlight from eclipse. On sunlit power, R² is about zero.

## Pipeline

```mermaid
flowchart LR
    A[Telemetry, 1 min] --> C[1. Cleaning and features]
    B[Space weather, 5 min] --> C
    C --> D[2. Modeling and evaluation]
    D --> E[3. Statistics and bonus]
```

| Notebook | What it does |
|---|---|
| `1_Preprocessing.ipynb` | Data audit, sentinel and gap handling, 5-minute merge, 72 leakage-safe features, lagged cross-correlation, time-based splits |
| `2_Modeling_Evaluation_.ipynb` | Baselines, Ridge, gradient boosting, LSTM, condition-based evaluation, fault-detection test |
| `3_Statistics_Bonus.ipynb` | Diebold–Mariano and Wilcoxon tests, bootstrap confidence intervals, space weather analysis |

## Method highlights

- Time-ordered expanding-window validation: three validation folds, then a final test period.
- History and space weather features use only past values. Orbit features depend only on the clock.
- Only forward-fill is used for gaps, limited to 30 minutes.
- Sunlit power is evaluated separately so that eclipse timing does not hide the real error.

## Data (`data/`)

| File | Contents |
|---|---|
| `RAW_Satellite_Power_Panel1_Panel2_May2024.csv` | Raw 1-minute telemetry |
| `All_spaceweather_5M.xlsx` | Raw 5-minute space weather |
| `clean_merged_5min.csv` | Cleaned and merged dataset |
| `feature_table_5min.csv` | Model features and targets |
| `feature_dictionary.csv` | Feature list and groups |
| `splits.json` | Train and evaluation periods |
| `predictions_personB.csv`, `metrics_personB.csv` | Model predictions and metrics |
| `feature_selection_results.csv` | Feature set comparison |
| `lagged_crosscorr.csv` | Lagged correlations |
| `complexity_measurements.csv` | Runtime and memory measurements |

## How to run

```bash
git clone https://github.com/hanasalama/Space-Weather-DAA.git
cd Space-Weather-DAA
pip install pandas numpy matplotlib scikit-learn scipy openpyxl tensorflow jupyter
jupyter notebook
```

Run the notebooks in order: 1, 2, 3.

Before running notebook 1, change `DATA_DIR = "../data/"` to `DATA_DIR = "data/"`, because the notebooks are in the repository root.

## Limitations

- The data covers less than one month, and the final test is only 4 quiet days.
- Storms fall in a few separate episodes, so uncertainty may be understated.
- The LSTM result is the average of only two random seeds.
