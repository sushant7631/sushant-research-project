# UNICEF Australia Donation Likelihood Prediction

![Python](https://img.shields.io/badge/Python-3.x-blue) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-orange) ![XGBoost](https://img.shields.io/badge/XGBoost-ROC--AUC%200.982-green) ![SHAP](https://img.shields.io/badge/SHAP-Explainability-purple) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**Author:** Sushant

Predictive machine learning on **818,000+ website sessions** to identify donation drivers for UNICEF Australia. Code is included in this repository.

## Contents

- [Summary](#summary)
- [Results](#results)
- [Key Findings](#key-findings)
- [Tools and Methods](#tools-and-methods)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [License](#license)

## Summary

This project models donation likelihood from website session behaviour to support data-informed fundraising decisions, including which engagement signals matter most and where intervention may have the greatest value.

## Results

| Model | ROC-AUC | F1 |
| --- | ---: | ---: |
| Logistic Regression | — | — |
| Random Forest | — | — |
| **XGBoost (best)** | **0.982** | **0.745** |

## Key Findings

- Donation page engagement is the strongest predictor of donation likelihood.
- Desktop sessions and urgency appeals show higher donation likelihood.
- Estimated annual revenue opportunity: approximately **A$2.17 million**.

## Tools and Methods

- Python, pandas, NumPy, scikit-learn, XGBoost, SHAP, matplotlib, seaborn
- Exploratory data analysis (EDA), feature engineering, leakage removal
- Train / validation / test split, cross-validation, class-imbalance handling
- Model tuning and threshold optimisation

See [methodology.md](methodology.md) and [project_summary.md](project_summary.md) for details.

## Repository Structure

```text
sushant-research-project/
├── README.md
├── Sushant_Research_Project.pdf
├── Sushant_Research_Code.ipynb
├── methodology.md
├── project_summary.md
├── requirements.txt
├── CONTRIBUTING.md
├── LICENSE
└── .gitignore
```

## Getting Started

1. Install dependencies: `pip install -r requirements.txt`
2. Open `Sushant_Research_Code.ipynb` in Jupyter and run the cells in order.
3. Read the full report: [Sushant_Research_Project.pdf](Sushant_Research_Project.pdf)

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE).
