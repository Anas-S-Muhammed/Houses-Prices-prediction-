# House Price Prediction

An end-to-end **tabular regression notebook** that explores the classic Boston Housing dataset and compares an interpretable three-feature Linear Regression baseline with a 100-tree Random Forest. It demonstrates data inspection, visual analysis, model training, held-out evaluation, and prediction diagnostics.

> **Status:** Educational notebook/model comparison. No packaged training script, persisted model, service, deployment configuration, or requirements file is present.

## Overview

`Project2/House_prices.ipynb` loads the repository-local `Project2/boston.csv` and predicts `MEDV`, median home value in $1,000s, from 13 predictors. It uses an 80/20 `train_test_split` with `random_state=42`. The Linear Regression baseline uses manually selected `RM`, `LSTAT`, and `PTRATIO`; the Random Forest uses all 13 predictors.

## Features

- Descriptive inspection, target/feature histograms, correlations, and scatter plots with fitted trend lines.
- Linear Regression baseline on `RM`, `LSTAT`, and `PTRATIO`.
- Random Forest Regression with `n_estimators=100` and `random_state=42`.
- MSE/RMSE evaluation and predicted-versus-actual plots for both models.

## Workflow

```mermaid
flowchart LR
    A[Project2/boston.csv] --> B[Load and inspect with pandas]
    B --> C[Explore distributions and correlations]
    C --> D[80/20 split, random_state=42]
    D --> E[Linear Regression: 3 features]
    D --> F[Random Forest: 13 features, 100 trees]
    E --> G[Predictions, MSE/RMSE, diagnostic plots]
    F --> G
```

## Results

The notebook reports these metrics on its single held-out split:

| Model | Features | MSE | RMSE |
|---|---|---:|---:|
| Linear Regression | `RM`, `LSTAT`, `PTRATIO` | 27.11 | 5.21 |
| Random Forest (100 trees) | All 13 features | 7.90 | 2.81 |

The Random Forest reduces RMSE by more than half on this split. These are not cross-validated or production performance estimates.

## Dataset

`Project2/boston.csv` contains 506 data rows, 13 predictors, and the `MEDV` target. The schema is `CRIM`, `ZN`, `INDUS`, `CHAS`, `NOX`, `RM`, `AGE`, `DIS`, `RAD`, `TAX`, `PTRATIO`, `B`, `LSTAT`, and `MEDV`. The repository does not implement an external download step.

The classic Boston Housing dataset is dated and includes the ethically problematic `B` racial-composition proxy. It is retained because it is the data present in the repository, but should not be used for production or consequential housing decisions.

## Repository structure

```text
.
├── Project2/
│   ├── House_prices.ipynb   # EDA, modeling, evaluation, and plots
│   └── boston.csv            # Local data consumed by the notebook
├── Project1/                 # Empty directory
└── README.md
```

The repository also contains a separate `Project_11_Smart Traffic Analytics and Congestion Prediction Platform/` directory with unrelated artifacts; it is not used by this notebook.

## Tech stack

Python 3, Jupyter Notebook, pandas, NumPy, Matplotlib, and scikit-learn. No package manifest is present.

## Setup and usage

```bash
git clone https://github.com/Anas-S-Muhammed/Houses-Prices-prediction.git
cd Houses-Prices-prediction
python -m pip install pandas numpy matplotlib scikit-learn jupyter
cd Project2
jupyter notebook House_prices.ipynb
```

Run cells from top to bottom from `Project2/`; this working directory is required because the notebook reads `boston.csv` via a relative path. It prints example predictions and metrics and renders the analysis/diagnostic plots.

## Limitations and future improvements

The baseline uses three manually selected features, validation is a single split, and the Random Forest has no hyperparameter search. The data is small, dated, and ethically unsuitable for production use. Next steps would be a reviewed replacement dataset such as California Housing, a requirements file, robust data paths, cross-validation, model tuning, stronger baselines, and feature-importance/error analysis. None is implemented currently.

No license file is present, so no open-source license is explicitly granted.

## Author

[Anas-S-Muhammed](https://github.com/Anas-S-Muhammed)
