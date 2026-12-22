# Financial Stress Prediction from Mobile Money Activity

An independent post-competition study of the Zindi AI4EAC Liquidity Stress Early Warning Challenge. The objective is to predict the probability that a customer experiences liquidity stress within 30 days using six months of mobile-money activity.

The retrospective study uses the publicly released first-place solution as a reference and explores validation, feature engineering, model comparison and probability calibration. The original source is credited below. The evaluation metric combines log loss and ROC-AUC, so the analysis considers both ranking and calibration.

[Main notebook](financial_stress_prediction_report.ipynb)

## Dataset

- 40,000 training observations and 30,000 test observations.
- Binary target with an approximately 15% positive rate.
- Six months of inflows, withdrawals, balances, payments and account engagement.

## Method

- Construct recent-versus-older behavioural features, cash-flow pressure indicators, balance drawdown measures and transformations of skewed monetary variables.
- Use five-fold stratified cross-validation and out-of-fold target encoding.
- Compare CatBoost, XGBoost, LightGBM, neural, ranking and stacking variants.
- Test monotonic rank-preserving calibration and compare local validation scores with the competition results.

## Findings

The final locally selected candidate achieved an out-of-fold ROC-AUC of 0.922525, improving on its reference predictions by 0.000093 across five folds. The improvement failed to transfer to the held-out competition data: the selected candidate scored below the earlier calibrated model. The analysis illustrates the uncertainty involved in choosing between highly correlated model predictions.

## Repository structure

```text
.
├── financial_stress_prediction_report.ipynb
├── results/
│   └── aggregate_metrics.csv
├── .gitignore
└── requirements.txt
```

This repository includes an executed analysis report and aggregate results. Re-running the complete workflow requires the original challenge and intermediate modelling files, which are excluded from this public repository.

## Limitations

- The original raw-data audit cannot be reproduced from the published files alone.
- The public leaderboard represents only a subset of the hidden test data.
- Small cross-validation gains may be sensitive to time or population shifts.

## Attribution

- [Zindi Liquidity Stress Early Warning Challenge](https://zindi.world/competitions/liquidity-stress-early-warning-challenge)
- [Public first-place reference solution](https://github.com/Mouhamadmm466/FinancialStress_Solution_Zindi)
