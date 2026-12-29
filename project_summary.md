# Project Summary — UNICEF Australia Donation Likelihood Prediction

**Author:** Sushant

> Note: Source code is not included in this repository. See [Sushant_Research_Project.pdf](Sushant_Research_Project.pdf) for the full research report and [methodology.md](methodology.md) for methodology details.

## Overview

This project applies predictive machine learning to 818,000+ UNICEF Australia website sessions to identify the drivers of donation likelihood and support data-informed fundraising decisions.

## Approach

- **Data processing:** Session data was cleaned and prepared for modelling.
- **EDA:** Exploratory analysis examined engagement, device, and appeal patterns in relation to donation outcomes.
- **Feature engineering:** Session-level features representing donation intent were created from browsing and engagement behaviour.
- **Leakage removal:** Features unavailable at prediction time or directly encoding the outcome were removed.
- **Train / validation / test:** Models were developed and tuned on training and validation data, evaluated on held-out test data, and supported by cross-validation.
- **Imbalance:** Evaluation emphasised ROC-AUC and F1, which are more informative than accuracy for imbalanced donation outcomes.
- **Models and tuning:** Logistic Regression, Random Forest, and XGBoost were compared and tuned.
- **SHAP:** SHAP explanations identified the strongest donation drivers.
- **Threshold optimisation:** The classification threshold was optimised to balance precision and recall for identifying likely donors.

## Results

- **Best model:** XGBoost
- **ROC-AUC:** 0.982
- **F1:** 0.745

## Key Findings

- Donation page engagement is the strongest predictor of donation likelihood.
- Desktop sessions and urgency appeals show higher donation likelihood.
- Estimated annual revenue opportunity: approximately **A$2.17 million**.

## Limitations

- Predictions reflect observed website behaviour and may not capture offline motivations or external factors.
- Findings are correlational, not causal.
- Performance may drift as behaviour, campaigns, and website design change; ongoing monitoring and retraining are needed.

## Recommendations

- Prioritise and optimise donation page engagement.
- Tailor experiences for desktop users and urgency appeals.
- Use predicted donation likelihood to target interventions and pursue the estimated A$2.17 million annual revenue opportunity.
- Validate changes through controlled experiments before scaling.

## Tools

Python, scikit-learn, XGBoost, SHAP, EDA, feature engineering, and cross-validation.
