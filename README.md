# Ames Housing Price Prediction

> **Questions:**
> 1. What drives home sale prices in Ames, Iowa?
> 2. How accurately can they be predicted from property features?

Predicted Ames home sale prices with a leak-free Random Forest Regressor pipeline (**0.1426** 5-fold CV Log-RMSE, **0.8719** CV $R^2$, **0.146** Kaggle Public Score) and found that overall build quality (`OverallQual`), above-ground living area (`GrLivArea`), and construction year (`YearBuilt`) drive most of the variation.

---

## Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Tools](#tools)
- [Process](#process)
- [Results](#results)
- [Key Findings](#key-findings)
- [Limitations & Next Steps](#limitations--next-steps)
- [Repository Structure](#repository-structure)
- [How to Run](#how-to-run)

---

## Overview

Built an end-to-end machine learning pipeline in Python to predict residential sale prices for the Kaggle *House Prices: Advanced Regression Techniques* competition. After testing a LASSO regression baseline that overfit rare categories, I pivoted to a pure **Random Forest Regressor** inside a scikit-learn `make_pipeline`, evaluated with 5-fold cross-validation on log-transformed sale prices to match Kaggle's RMSLE metric.

## Dataset

- **Source:** [Kaggle: House Prices - Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)
- **Origin:** Residential home sales in Ames, Iowa, compiled by Dean De Cock
- **Size:** 1,460 training rows, 1,459 test rows, 79 explanatory features
- **Target:** `SalePrice` (modeled as `np.log1p(SalePrice)` and reversed with `np.expm1()` for submission)

## Tools

| Purpose | Tool |
|---|---|
| Cleaning, EDA & modeling | Python (pandas, NumPy, scikit-learn, Matplotlib) |
| Version control | Git / GitHub |

## Process

1. **Cleaning:** Filled 14 structural "missing means none" categorical columns (e.g., `PoolQC`, `Alley`, `BsmtQual`, `GarageType`) with `"None"` and 9 absent-feature numeric columns (e.g., `GarageArea`, `TotalBsmtSF`, `MasVnrArea`) with `0` to preserve all 1,460 training rows. Imputed remaining numeric gaps (e.g., `LotFrontage`) with the median and categorical gaps with the mode inside a leak-free `ColumnTransformer`.
2. **EDA:** Verified 0 duplicate rows, profiled 19 columns with missing values, and plotted the right-skewed `SalePrice` distribution ($34,900–$755,000; median $163,000).
3. **Target Transformation & Encoding:** Applied `np.log1p()` to `SalePrice` to align training with Kaggle's percentage-error RMSLE metric and one-hot encoded categorical variables with `OneHotEncoder(handle_unknown="ignore")`.
4. **Modeling:** Explored a LASSO baseline (`GridSearchCV`, $\alpha \approx 161.03$), diagnosed rare-category outlier overfitting (`RoofMatl_ClyTile`: $-\$237,908$), and switched to a pure **Random Forest Regressor** evaluated via 5-fold cross-validation.
5. **Kaggle Submission:** Generated 1,459 test predictions, reversed the log transform with `np.expm1()`, and submitted `submission.csv` for an official Public Score.

## Results

| Model | 5-Fold CV Metric | Notes |
|---|---|---|
| LASSO (baseline, raw $) | ~$30,063 RMSE | Overfit rare categories (`RoofMatl_ClyTile` = $-\$237,908$) |
| **Random Forest Regressor (final)** | **0.1426 Log-RMSE** | **0.8719 CV $R^2$**; leak-free `make_pipeline` |

- **Kaggle Public Score (RMSLE):** `0.146` (~14.6% average percentage error across 1,459 test homes)

## Key Findings

1. **Quality and size dominate pricing:** `OverallQual` (23.2%), `GrLivArea` (16.5%), and `YearBuilt` (8.3%) were the top three predictors of home sale price.
2. **Functional space beats rare add-ons:** Basement size (`TotalBsmtSF`, 4.4%), garage capacity/size (`GarageArea`, 4.2%; `GarageCars`, 4.1%), exterior quality (`ExterQual_TA`, 3.7%), and first-floor area (`1stFlrSF`, 3.7%) carried far more weight than rare amenities like pools or alleys.
3. **Tree ensembles beat linear models on sparse categories:** Isolating rare one-hot encoded categories into individual tree branches eliminated the extreme linear penalties seen in LASSO.

## Limitations & Next Steps

- **Single market & no extrapolation:** Data covers Ames, Iowa from one time period, and Random Forest averages training leaf values so it cannot predict outside the training price range ($34,900–$755,000).
- **Directionless importances:** Tree `feature_importances_` show *how much* a feature matters, not whether it increases or decreases price.
- **Next steps:** Test **XGBoost**, tune hyperparameters via `GridSearchCV` (`n_estimators`, `max_features`, `max_depth`), engineer composite features (total square footage, house age at sale), and add SHAP values for directional interpretability.

## Repository Structure

```text
House_Prices/
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── submission.csv
├── Final_Submission.ipynb
└── README.md
