# House Price Prediction

Regression models predicting median house value from the Boston Housing dataset, comparing a simple linear baseline against Random Forest.

Note: this uses the classic Boston Housing dataset, which scikit-learn deprecated and removed from its built-in datasets in 2020 over an ethically questionable feature (a racial-composition proxy variable, `B`, included in the original data). Kept here for now since the model comparison is still valid, but flagging it — swapping to the California Housing dataset is the safer move for anything shown externally.

## What's here

- Exploratory analysis: distribution of prices, correlation of each feature against `MEDV`, scatter plots with trend lines for the three strongest predictors (`RM`, `LSTAT`, `PTRATIO`)
- Linear Regression baseline using `RM`, `LSTAT`, `PTRATIO` as inputs
- Random Forest Regression using all 13 features

## Results

| Model | Features | MSE | RMSE |
|---|---|---|---|
| Linear Regression | RM, LSTAT, PTRATIO | 27.11 | 5.21 |
| Random Forest (100 trees) | All 13 features | 7.90 | 2.81 |

Random Forest cuts RMSE by more than half over the linear baseline — expected, since it can capture non-linear relationships and interactions the linear model can't, and it's using the full feature set instead of three hand-picked columns.

## Dataset

506 houses, 13 features, target is `MEDV` (median home value in $1000s).

| Feature | Description |
|---|---|
| CRIM | Per-capita crime rate by town |
| ZN | Proportion of residential land zoned for large lots |
| INDUS | Proportion of non-retail business acres per town |
| CHAS | Charles River dummy (1 if tract bounds the river) |
| NOX | Nitric oxide concentration |
| RM | Average rooms per dwelling |
| AGE | Proportion of owner-occupied units built before 1940 |
| DIS | Weighted distance to employment centers |
| RAD | Accessibility index to radial highways |
| TAX | Property tax rate per $10,000 |
| PTRATIO | Pupil-teacher ratio by town |
| B | Proxy variable derived from Black population proportion — see note above |
| LSTAT | % lower-status population |
| MEDV | Median home value (target) |

## Known limitations

- Linear Regression only uses 3 manually picked features instead of a proper feature-selection pass, so the baseline is weaker than it needs to be.
- No cross-validation — a single 80/20 split with `random_state=42`, so the reported numbers are one sample, not a stable estimate.
- No hyperparameter tuning on the Random Forest (default 100 trees, no grid/random search).
- Dataset is small (506 rows) and dated; results won't generalize to a real housing market.

## Possible improvements

- Swap in California Housing dataset to drop the ethical baggage and get a larger, more realistic sample.
- Cross-validation instead of a single train/test split for a stable performance estimate.
- Hyperparameter search on Random Forest (`n_estimators`, `max_depth`, `min_samples_leaf`).
- Try Gradient Boosting or XGBoost as a stronger baseline than Random Forest.
- Feature importance analysis to explain which inputs actually drive the Random Forest's predictions.

## Running it

```bash
pip install pandas numpy matplotlib scikit-learn
jupyter notebook Project2/House_prices.ipynb
```
