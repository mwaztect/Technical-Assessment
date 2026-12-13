# US Treasury 10-year yield tracking

MAS Data Scientist technical assessment — monthly DGS10 modeling using the supplied FRED workbook.

## Executive summary

- Monthly average yields, January 2000–December 2022. January 2023 is incomplete and excluded.
- Development sample: April 2000–September 2022; holdout: October–December 2022.
- Five expanding-window validation folds, with 24-month validation windows. All feature selection, imputation and scaling are fitted inside each fold.
- AR Ridge wins validation (17.86 bp RMSE), narrowly ahead of persistence (17.90 bp). AR + macro Ridge: 19.40 bp; macro-only Ridge: 99.53 bp.
- Selected model holdout RMSE: 30.9 bp, versus 31.6 bp for persistence. Three observations are insufficient to establish superiority.
- Most macro series end in mid-2022; assumed release lags and revised-vintage data mean this is a pseudo-real-time exercise rather than a verified real-time backtest.

## Repository layout

```
ust_yield_analysis.ipynb   # executed notebook, charts, tables and explanations
requirements.txt         # pinned dependencies
README.md                # this guide
.gitignore               # local environment and confidential workbook exclusions
data/                    # supplied Excel workbook (local only)
```

## Reproduce locally

Use Python 3.11 or 3.12. From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace ust_yield_analysis.ipynb --ExecutePreprocessor.timeout=300
jupyter notebook ust_yield_analysis.ipynb
```

Place `DS1-assessment-UST-Yield-Data.xlsx` in `data/`, or set `UST_DATA_PATH` to its absolute path. The original Google Colab Drive path is also supported after mounting Drive. No web downloads or API keys are needed. The notebook contains saved outputs for review directly on GitHub.

## Data governance

The supplied assessment workbook is included in the private delivery archive for local reproducibility. It is excluded from Git by default. Confirm permission before publishing the workbook or assessment materials; use a private repository or provide the evaluator the workbook through an approved channel. No license is asserted for the supplied data.

## Methodology and limitations

Monthly-average yield, one-step-ahead forecasts, lagged macro variables, YoY transformations, correlation and discretized chi-square screening, standardized Ridge regression, chronological validation and persistence benchmark. The holdout uses newly observed previous-month yields, not a fixed-origin three-month forecast. Chi-square is heuristic because of serial dependence. See the notebook for release-lag assumptions, stale-data handling, coefficient interpretation and deployment recommendations.
