# Methodology — UNICEF Australia Donation Likelihood Prediction

**Author:** Sushant

> Note: Source code is not included in this repository. This document describes the methodology used in the research project; see [Sushant_Research_Project.pdf](Sushant_Research_Project.pdf) for the full report.

## Data Processing

- Website session data covering 818,000+ sessions was prepared for modelling donation likelihood.
- Data cleaning and preparation were applied before analysis, including handling missing and inconsistent values and standardising session-level fields.

## Exploratory Data Analysis (EDA)

- Exploratory analysis examined session behaviour, engagement patterns, device and appeal characteristics, and their relationship with donation outcomes.
- EDA informed feature selection and identified donation page engagement as a key signal.

## Feature Engineering

- Session-level features were engineered from engagement and browsing behaviour to represent donation intent.
- Categorical and numeric variables were prepared for use across Logistic Regression, Random Forest, and XGBoost models.

## Leakage Removal

- Features that would not be available at prediction time, or that directly encode the donation outcome, were removed to prevent data leakage.
- This ensures performance estimates reflect realistic, out-of-sample prediction.

## Train / Validation / Test Split

- Data was divided into training, validation, and test sets.
- Model development and tuning used training and validation data, with final evaluation on held-out test data, supported by cross-validation.

## Class Imbalance

- Donation outcomes are imbalanced relative to non-donation sessions, so evaluation emphasised metrics suited to imbalance, including ROC-AUC and F1, rather than accuracy alone.

## Models and Tuning

- **Logistic Regression** — interpretable baseline model.
- **Random Forest** — ensemble model capturing non-linear relationships.
- **XGBoost** — gradient-boosted model; best performer with ROC-AUC 0.982 and F1 0.745.
- Hyperparameters were tuned and models compared using cross-validation.

## SHAP Interpretation

- SHAP (SHapley Additive exPlanations) was used to interpret feature contributions and identify the strongest donation drivers.
- Donation page engagement was the strongest predictor; desktop sessions and urgency appeals were associated with higher donation likelihood.

## Threshold Optimisation

- The classification threshold was optimised to balance precision and recall for identifying likely donors, rather than relying solely on a default 0.5 threshold.

## Limitations

- Predictions are based on observed website session behaviour and may not capture offline motivations or external factors.
- Findings are correlational and do not by themselves establish causation.
- Model performance may change as user behaviour, campaigns, and website design evolve, so periodic retraining and monitoring are required.

## Recommendations

- Prioritise donation page engagement in the user journey.
- Tailor experiences for desktop users and urgency appeals, which showed higher donation likelihood.
- Use predicted donation likelihood to target interventions, supporting an estimated annual revenue opportunity of approximately A$2.17 million.
- Validate interventions with controlled experiments before scaling.

## Tools

Python, scikit-learn, XGBoost, SHAP, EDA, feature engineering, and cross-validation.
