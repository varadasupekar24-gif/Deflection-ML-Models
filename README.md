# Deflection-ML-Models
Deflection prediction ML models
# Deflection Prediction – Machine Learning Models

## Overview
This repository contains trained machine learning models developed for predicting tyre deflection percentage using tyre design and specification data.

## Model Files

| File | Description |
|---|---|
| `best_catboost_model.cbm` | Tuned CatBoost regression model |
| `final_xgboost_pipeline.pkl` | Trained XGBoost pipeline with preprocessing |

## Final Ensemble Configuration

The final prediction uses a weighted ensemble of two models:

- **CatBoost weight:** 81%
- **XGBoost weight:** 19%

Ensemble prediction:

`Prediction = (0.81 × CatBoost Prediction) + (0.19 × XGBoost Prediction)`

## Experiment 7 – Performance

Evaluation was performed using a group-based train-test split to assess generalization to unseen tyre sizes.

| Metric | Result |
|---|---:|
| MAE | 1.4496 |
| RMSE | 2.1460 |
| R² | 0.9617 |
| MAPE | **6.2318%** |

### Dataset Split
- Training records: 8,367
- Testing records: 1,911
- Training tyre sizes: 149
- Testing tyre sizes: 38
- Overlapping tyre sizes: 0

## Notes
- Both model files are required for the weighted ensemble.
- The CatBoost model is the previously tuned model.
- The XGBoost pipeline includes its preprocessing steps.
- The reported performance corresponds to Experiment 7's held-out test set.

## Repository Contents
```text
Deflection-ML-Models/
├── best_catboost_model.cbm
├── final_xgboost_pipeline.pkl
└── README.md
```
