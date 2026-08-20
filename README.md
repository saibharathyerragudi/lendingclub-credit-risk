# LendingClub Credit Risk & Loan Default Prediction

An end-to-end credit risk analytics project using LendingClub accepted-loan data to profile borrower risk, identify default patterns, train an interpretable logistic regression model, and export Power BI-ready risk monitoring tables.

The project is built around a practical lending question: **which borrower and loan characteristics signal elevated default risk, and how can those signals be turned into a reviewable risk-tier framework for business users?**

## Project Snapshot

| Area | Details |
|---|---|
| Domain | Consumer lending, credit risk, borrower segmentation |
| Source | LendingClub accepted-loans dataset |
| Records processed | 2,245,134 loans after status filtering |
| Overall default rate | 12.92% |
| Modeling approach | Class-weighted logistic regression |
| Model AUC | 0.717 on the executed holdout test |
| Highest risk tier | 28.13% default rate |
| Main outputs | SQL summaries, model metrics, feature coefficients, Power BI export tables |

## Resume Alignment

This repository supports the core project story used on my resume:

- Investigated 2M+ LendingClub loan records with Python, SQL-style analytics, and Snowflake-ready loading logic to identify borrower risk patterns across grades, interest rates, income tiers, FICO bands, purpose, employment length, and geography.
- Built an interpretable logistic regression credit-risk workflow that scores loans into operational risk tiers; the highest-risk tier showed a 28.13% default rate versus a 12.92% portfolio default rate in the executed project outputs.

Note: the current checked-in model output shows **0.717 ROC-AUC**. I keep the repository tied to verified artifacts rather than overstating a metric that is not present in the generated outputs.

## Business Questions

- How does default risk change across loan grade, interest-rate band, income tier, home ownership, state, purpose, FICO band, and prior delinquencies?
- Which variables are most useful for explaining borrower default risk?
- Can a transparent model rank loans into useful review tiers?
- What tables should be exported for an executive Power BI dashboard?

## Workflow

1. **Ingest and profile:** Load the LendingClub accepted-loans file in chunks, keep the core lending fields, profile nulls, and validate the filtered population.
2. **Define target:** Convert loan status into `is_default`, with defaulted loans mapped from charged-off/default/late statuses and performing loans mapped from fully paid/current statuses.
3. **SQL analytics layer:** Generate 12 warehouse-style risk summaries covering grade, interest rate, income, ownership, purpose, FICO, delinquencies, employment length, verification status, and state risk.
4. **Feature engineering:** Create credit-risk features such as cleaned interest rate, average FICO, credit history age, loan-to-income, encoded grade/subgrade, term flag, employment length, and top-purpose grouping.
5. **Modeling:** Train a class-weighted logistic regression model with numeric scaling, categorical one-hot encoding, imputation, ROC-AUC, precision, recall, F1, confusion matrix, ROC curve, and precision-recall curve.
6. **Risk tiering:** Convert predicted default probabilities into Low, Medium, High, and Very High risk tiers.
7. **Power BI exports:** Save curated CSV outputs for dashboard pages focused on portfolio risk, borrower segmentation, and model scorecard review.

## Key Outputs

| Folder | Purpose |
|---|---|
| `sql_outputs/` | SQL-style credit risk summaries generated from the LendingClub loan population |
| `visuals/` | EDA and model evaluation charts |
| `model/` | Logistic regression metrics, coefficient ranking, and risk-tier calibration |
| `powerbi_exports/` | Curated CSV tables for Power BI |
| `powerbi/` | Dashboard build spec and Power BI theme JSON |

## Verified Metrics

| Metric | Value |
|---|---:|
| Loans analyzed | 2,245,134 |
| Overall default rate | 12.92% |
| Accuracy | 0.659 |
| Precision | 0.222 |
| Recall | 0.655 |
| F1 | 0.332 |
| ROC-AUC | 0.717 |

Risk tier calibration:

| Risk Tier | Loans | Actual Default Rate | Avg Predicted Probability |
|---|---:|---:|---:|
| Low Risk | 32,936 | 2.02% | 15.98% |
| Medium Risk | 153,941 | 6.05% | 30.70% |
| High Risk | 173,853 | 13.34% | 49.67% |
| Very High Risk | 88,297 | 28.13% | 70.99% |

## Dashboard Design

The Power BI build spec in `powerbi/dashboard_build_spec.md` defines three pages:

1. **Portfolio Risk Overview:** total loans, default rate, average interest rate, default by grade, default by purpose, and state-level risk.
2. **Borrower Risk Segmentation:** income tiers, employment length, home ownership, verification status, FICO bands, and risk concentration.
3. **Model Scorecard:** ROC-AUC, precision, recall, F1, top model coefficients, risk-tier calibration, and score distribution.

## Repository Structure

```text
lendingclub-credit-risk/
├── credit_risk_analysis.ipynb
├── PROJECT_WALKTHROUGH.md
├── README.md
├── requirements.txt
├── model/
│   ├── feature_importance.csv
│   ├── logistic_regression_metrics.csv
│   └── risk_tier_calibration.csv
├── powerbi/
│   ├── dashboard_build_spec.md
│   └── lendingclub_risk_theme.json
├── powerbi_exports/
│   ├── feature_importance.csv
│   ├── fico_band_analysis.csv
│   ├── grade_risk_summary.csv
│   ├── income_tier_default.csv
│   ├── model_metrics.csv
│   ├── purpose_risk.csv
│   ├── risk_tier_summary.csv
│   └── state_risk.csv
├── sql_outputs/
│   └── query_*.csv
└── visuals/
    └── *.png
```

The raw LendingClub data is excluded from Git because of file size. To rerun the notebook, download the accepted-loans file from Kaggle and place it at:

```text
data/lending_club_loans.csv
```

## Run Locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook credit_risk_analysis.ipynb
```

Snowflake loading is optional. The notebook includes a local pandas fallback that generates the same `sql_outputs/` tables when warehouse credentials are not configured.

## Tech Stack

Python, Pandas, NumPy, scikit-learn, SQL, Snowflake connector, Matplotlib, Seaborn, Jupyter Notebook, Power BI.
