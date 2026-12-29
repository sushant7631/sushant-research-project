# Project Summary — UNICEF Australia Donation Likelihood Prediction

**Author:** Sushant

> Code is included in [Sushant_Research_Code.ipynb](Sushant_Research_Code.ipynb). See [Sushant_Research_Project.pdf](Sushant_Research_Project.pdf) for the full report and [methodology.md](methodology.md) for methodology.

## Overview

Predictive machine learning on 818,000+ UNICEF Australia website sessions to identify donation drivers and support data-informed fundraising.

## Approach

Data processing, EDA, feature engineering, leakage removal, train/validation/test split with cross-validation, class-imbalance handling, Logistic Regression / Random Forest / XGBoost tuning, SHAP interpretation, and threshold optimisation.

## Results

| Model | ROC-AUC | F1 |
| --- | ---: | ---: |
| XGBoost (best) | 0.982 | 0.745 |

## Key Findings

- Donation page engagement is the strongest predictor.
- Desktop sessions and urgency appeals show higher likelihood.
- Estimated annual revenue opportunity: approximately A$2.17 million.

## Limitations

Predictions reflect observed website behaviour, are correlational not causal, and may drift over time.

## Recommendations

Prioritise donation page engagement, tailor desktop/urgency experiences, target interventions by predicted likelihood, and validate with controlled experiments.

## Tools

Python, pandas, NumPy, scikit-learn, XGBoost, SHAP, matplotlib, seaborn.
