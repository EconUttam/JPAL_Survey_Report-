# Employer Perceptions, Statistical Discrimination & Maternity Leave Frictions in Indian SMEs

**Empirical Econometric & Machine Learning Analysis | J-PAL South Asia HR Survey ($N = 290$ Consented Firms)**

## Overview
This repository investigates a central puzzle in Indian entry-level labor markets ($< \text{₹}6\text{ LPA}$): although HR managers frequently rate female workers as highly productive and less prone to quitting, small and medium enterprises (SMEs) still exhibit gender wage discounting, male-skewed CV selection, and hiring hesitancy following the **Maternity Benefit (Amendment) Act, 2017** (26 weeks paid maternity leave).

Using cross-sectional survey data across NCR manufacturing, logistics, FMCG, and IT/consulting firms ($N = 290$), this project combines **classical econometric inference** with a **leak-free supervised machine learning pipeline** and **SHAP explainability**.

---

## Key Findings

### 1. Mandated Benefit Cost-Shifting (Multiple OLS & Diagnostics)
* **Specification:** Regresses the monthly maternity wage discount ($\text{Wage\_Penalty} = \text{Offer without Year-1 Leave} - \text{Offer with Year-1 Leave}$) on a `Labour_Heavy` sector indicator, explicit replacement recruitment/training costs (`Replacement_Cost_K`), and `Log_Firm_Size` using **White's HC3 heteroskedasticity-robust standard errors**.
* **Result:** Operating in a labour-heavy sector imposes an additional **₹2,486.93/month** wage discount ($z = 17.96$, $p < 0.0001$, $R^2 = 0.457$), raising mean monthly discounting from **₹1,370/mo** in IT & Consulting to **₹3,870/mo** in Labour-Heavy sectors. Direct administrative replacement fees ($\beta = 9.20$, $p = 0.1646$) and log firm size ($\beta = -213.42$, $p = 0.2475$) are statistically insignificant.
* **Diagnostics:** Breusch–Pagan ($p = 0.0049$, confirming heteroskedasticity and motivating HC3), Ramsey RESET ($p = 0.5963$, no functional form misspecification), and all $\text{VIF} < 1.10$ (`Labour_Heavy`: 1.04, `Replacement_Cost_K`: 1.01, `Log_Firm_Size`: 1.04).

### 2. Stated Beliefs vs. Revealed Hiring Preferences (Logistic Regression)
* **Specification:** Binary Logistic Regression predicting whether an HR respondent ranked a male candidate #1 in a blind four-CV ranking experiment (`CV_IRR`), controlling for `Labour_Heavy`, `Female_Share`, and HR's stated relative profitability rating (`S2_2_Profitability_Scale_0M_10F`, $0$–$10$ scale).
* **Result:** Stated beliefs about relative gender profitability have **no statistically significant effect** on CV selection ($\beta = -0.025$, $\text{Odds Ratio} = 0.976$, $p = 0.8131$). In contrast, operating in a labour-heavy sector multiplies the odds of ranking a male candidate first by **8.59x** ($\beta = 2.151$, $p = 0.0036$; **87.1%** vs. **61.4%** in IT & Consulting), pointing to structural leave-coverage frictions and statistical discrimination.

### 3. Predicting Post-2017 Hiring Hesitancy (ML Pipeline & SHAP)
* **Pipeline:** 70/30 stratified train-test split with a leak-free `scikit-learn` `ColumnTransformer` `Pipeline` (median imputation, Z-score scaling, and one-hot encoding fit strictly on training data) evaluated across **5-fold stratified cross-validation**.
* **Benchmarking Results:**
  | Model | 5-Fold CV AUC | Test ROC-AUC | Test Gini | Test Brier Score |
  | :--- | :---: | :---: | :---: | :---: |
  | **Logistic Regression (L2)** | 0.608 | 0.600 | 0.200 | **0.227** |
  | **Random Forest** | **0.632** | **0.611** | **0.221** | 0.229 |
  | **Gradient Boosting** | 0.609 | 0.577 | 0.154 | 0.275 |
* **Model Risk & SHAP Explainability:** On a modest tabular sample ($N = 290$), simpler L2 Logistic Regression and shallow Random Forest achieve stronger out-of-sample discrimination and lower Brier calibration error than Gradient Boosting, which begins to overfit small training folds. Global SHAP values highlight **existing female workforce share**, **total firm employees**, **estimated monthly maternity leave cost**, **HR experience**, and **leave coverage strategy** (`Redistribute Work` vs. `Temporary Replacement`) as primary drivers of hiring hesitancy.

---

## Repository Structure
```text
JPAL_Survey_Report/
├── README.md
├── requirements.txt
├── data/
│   └── hr_survey_data.xlsx
├── notebooks/
│   └── hr_survey_econometrics_ml.ipynb
└── reports/
    ├── HR_Survey_Econometric_ML_Report.docx
    └── JPAL_Survey_Project_Summary.pdf
