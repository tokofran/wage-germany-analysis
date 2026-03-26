# Wage Determinants & Gender Pay Gap in the German Labor Market
### An Integrated Econometric and Machine Learning Analysis

**Author:** Frank Leonel Toko — M.Sc. Statistics | Data Scientist  
**Tools:** R · fixest · oaxaca · ranger · xgboost · R Markdown  
**Date:** March 2026

---

## What this project is about

Why do men earn more than women in Germany — and how much of that gap is actually
explainable? This project tackles that question by combining two methodological
worlds that rarely meet in a single analysis: **structural labor econometrics**
and **ensemble machine learning**.

Using a simulated dataset of 35,000 workers calibrated to match key features of
the German labor market — dual vocational training (*Ausbildung*), works councils
(*Betriebsräte*), collective bargaining (*Tarifverträge*), and East-West regional
disparities — the analysis moves from theory to policy implications across four
methodological layers.

---

## Key Findings

### 💶 Returns to Human Capital
- Each additional year of education raises wages by **~4.2%**
- Tenure with the current employer adds **~1% per year**, reflecting firm-specific
  capital accumulation
- Germany's dual vocational system (*Ausbildung*) generates a **+5.1% wage premium**
  beyond general years of schooling

### 🏛️ German Institutional Effects
| Institution | Wage Premium |
|---|---|
| Works councils (*Betriebsräte*) | +5.5% |
| Collective bargaining (*Tarifverträge*) | +3.5% |
| East Germany (vs. South-West) | −14.2% |

### ⚖️ Gender Wage Gap — Oaxaca-Blinder Decomposition
The raw gender wage gap is **~8% in log points**.

```
Total gap:     0.077 log points  (100%)
├── Explained:   0.021            (27.3%)  ← sector sorting, occupation, experience
└── Unexplained: 0.053            (69.4%)  ← potential discrimination + unobservables
```

> **69% of the gap cannot be explained by observable worker characteristics.**
> The largest explained drivers are sectoral segregation (women concentrated
> in healthcare and services) and occupational underrepresentation in managerial roles.

### 🤖 ML vs. Econometrics — Prediction Performance
| Model | Test R² | Test RMSE | Overfitting Gap |
|---|---|---|---|
| OLS | 0.246 | 0.309 | ~0.00 |
| XGBoost | 0.237 | 0.311 | 0.075 |
| Random Forest | 0.214 | 0.316 | 0.383 |

OLS is competitive out-of-sample. Ensemble methods better capture nonlinearities
in-sample but overfit more. **Top predictors by Random Forest importance:**
tenure (15.5%) > experience (11.2%) > education (7.6%) > occupation > sector.

---

## Methodology Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     ANALYTICAL PIPELINE                      │
├──────────────┬──────────────┬───────────────┬───────────────┤
│  Chapter 2   │  Chapter 4   │   Chapter 5   │   Chapter 6   │
│  Theory &    │  Mincer      │  Oaxaca-      │  Random       │
│  Literature  │  Equations   │  Blinder      │  Forest &     │
│              │  (3 specs)   │  Decomp.      │  XGBoost      │
└──────────────┴──────────────┴───────────────┴───────────────┘
       ↓               ↓              ↓               ↓
  Human capital   Causal coeff.  Explained vs.   Prediction +
  theory (Becker, estimates +    unexplained     feature
  Mincer 1974)    diagnostics    gap partition   importance
```

**Econometric specs estimated:**
1. Baseline Mincer (education + experience)
2. Extended model + German institutional variables
3. Full specification + sector, region, occupation, demographics
4. Gender-specific regressions (input to decomposition)

---

## Repository Structure

```
wage-germany-analysis/
│
├── README.md
│
├── report/
│   ├── Wage_Analysis_Germany_Complete.Rmd   ← fully reproducible source
│   └── Wage_Analysis_Germany_Complete.pdf   ← rendered output
│
└── references.bib                           ← all citations
```

---

## How to Reproduce

```r
# 1. Clone the repo
# 2. Install required packages
install.packages(c("tidyverse", "fixest", "oaxaca", "ranger",
                   "xgboost", "knitr", "kableExtra", "broom",
                   "gridExtra", "scales", "reshape2", "bookdown"))

# 3. Render the report
rmarkdown::render("report/Wage_Analysis_Germany_Complete.Rmd")
```

> `set.seed(42)` is used throughout — results are fully reproducible.

---

## Limitations & Next Steps

- **Simulated data**: Parameters are calibrated to empirical regularities, but
  results require validation on real administrative data. Natural candidates:
  [SOEP](https://www.diw.de/soep) (German Socio-Economic Panel) or
  [BASiD](https://fdz.iab.de) (IAB linked employer-employee data).
- **Cross-sectional**: No individual fixed effects — panel methods would better
  control for unobserved heterogeneity.
- **ML interpretability**: Impurity-based importance is biased toward continuous
  features. A future version will incorporate SHAP values.
- **Quantile decomposition**: The gap likely varies across the wage distribution
  (glass ceiling vs. sticky floor effects) — not yet explored.

---

## References

| Key | Citation |
|---|---|
| Becker (1964) | *Human Capital*, University of Chicago Press |
| Mincer (1974) | *Schooling, Experience, and Earnings*, Columbia UP |
| Oaxaca (1973) | Male-Female Wage Differentials, *Int. Economic Review* |
| Blinder (1973) | Wage Discrimination, *Journal of Human Resources* |
| Neumark (1988) | Employers' Discriminatory Behavior, *Journal of Human Resources* |
| Freeman & Lazear (1995) | An Economic Analysis of Works Councils, U. Chicago Press |
| Breiman (2001) | Random Forests, *Machine Learning* |
| Chen & Guestrin (2016) | XGBoost, *KDD Proceedings* |
| Wright & Ziegler (2017) | ranger package, *Journal of Statistical Software* |

---

## About

This project is part of a series of applied econometrics and data science analyses
published on GitHub. If you are interested in labor economics, causal inference,
or the intersection of ML and econometrics, feel free to connect on
[LinkedIn](https://www.linkedin.com/in/your-profile).

---
*Data is simulated for demonstration purposes. Methodology follows rigorous
academic standards applicable to real-world labor market research.*
