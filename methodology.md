# Methodology — UNICEF Australia Donation Likelihood Prediction

**Author:** Sushant

> Code is included in [Sushant_Research_Code.ipynb](Sushant_Research_Code.ipynb). See [Sushant_Research_Project.pdf](Sushant_Research_Project.pdf) for the full report.

## Data Processing

Website session data covering 818,000+ sessions was cleaned and prepared for modelling donation likelihood, including handling missing and inconsistent values.

## Exploratory Data Analysis (EDA)

EDA examined session behaviour, engagement, device and appeal characteristics, and their relationship with donation outcomes.

## Feature Engineering

Session-level features were engineered from engagement and browsing behaviour to represent donation intent.

## Leakage Removal

Features unavailable at prediction time or directly encoding the outcome were removed to prevent data leakage.

## Train / Validation / Test Split

Data was divided into training, validation, and test sets, supported by cross-validation; final evaluation used held-out test data.

## Class Imbalance

Evaluation emphasised ROC-AUC and F1 rather than accuracy alone for imbalanced donation outcomes.

## Models and Tuning

- Logistic Regression — interpretable baseline
- Random Forest — non-linear ensemble
- XGBoost — best performer, ROC-AUC 0.982, F1 0.745

Hyperparameters were tuned and models compared using cross-validation.

## SHAP Interpretation

SHAP identified donation page engagement as the strongest predictor; desktop and urgency appeals were associated with higher likelihood.

## Threshold Optimisation

The classification threshold was optimised to balance precision and recall.

## Limitations

Predictions reflect observed website behaviour, are correlational not causal, and may drift as behaviour and campaigns change.

## Recommendations

Prioritise donation page engagement, tailor desktop and urgency experiences, target interventions using predicted likelihood (~A$2.17m annual opportunity), and validate with controlled experiments.

## Tools

Python, pandas, NumPy, scikit-learn, XGBoost, SHAP, matplotlib, seaborn.
