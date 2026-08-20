# LendingClub Credit Risk Project Walkthrough

This walkthrough summarizes the end-to-end credit risk analytics project that was built and executed from the LendingClub Kaggle dataset.

## 1. Project Location

Main project folder:

```text
/Users/bharathreddy/Documents/New project/lendingclub-credit-risk
```

Core files:

- `credit_risk_analysis.ipynb` - executed notebook with all analysis sections
- `README.md` - GitHub-facing project overview
- `requirements.txt` - Python dependencies
- `powerbi/dashboard_build_spec.md` - Power BI build instructions
- `powerbi/lendingclub_risk_theme.json` - dark risk dashboard theme

Generated output folders:

- `sql_outputs/` - 12 analytical query outputs
- `visuals/` - chart PNGs from EDA and model evaluation
- `model/` - model metrics, feature importance, risk-tier calibration
- `powerbi_exports/` - 8 CSVs ready for Power BI

## 2. Data Ingestion and Profiling

The Kaggle LendingClub dataset was downloaded and the accepted-loan file was linked as:

```text
data/lending_club_loans.csv
```

The notebook loads the large CSV in `chunksize=50000`, keeps only the required lending columns, filters valid loan statuses, and creates the binary target:

- `1 = Defaulted`: Charged Off, Default, Late (31-120 days)
- `0 = Performing`: Fully Paid, Current

Final loans analyzed:

```text
2,245,134 loans
```

Overall default rate:

```text
12.92%
```

## 3. SQL Analytics Layer

The notebook includes a Snowflake-ready setup and 12 analytical SQL-style outputs. Since local Snowflake credentials were not configured, the notebook used the local pandas fallback to generate the same output CSVs.

Generated SQL outputs:

- `query_01_grade_default.csv`
- `query_02_interest_rate_band.csv`
- `query_03_income_tier.csv`
- `query_04_home_ownership.csv`
- `query_05_purpose_top10.csv`
- `query_06_grade_averages.csv`
- `query_07_emp_length.csv`
- `query_08_state_risk.csv`
- `query_09_verification_status.csv`
- `query_10_grade_fg_vs_a.csv`
- `query_11_fico_band.csv`
- `query_12_delinq_bucket.csv`

## 4. Default Risk by Grade

Default risk increases sharply from Grade A through Grade G.

![Default Rate by Grade](visuals/default_rate_by_grade.png)

Key result:

```text
Grade F/G default rate is 10.46x Grade A default rate.
```

## 5. Pricing and Borrower Segmentation

The project analyzes default risk across interest-rate bands, income tiers, loan purpose, and employment length.

![Default Rate by Interest Rate Band](visuals/default_rate_by_interest_rate_band.png)

![Default Rate by Income Tier](visuals/default_rate_by_income_tier.png)

![Default Rate by Purpose](visuals/default_rate_by_purpose.png)

![Default Rate by Employment Length](visuals/default_rate_by_employment_length.png)

## 6. Portfolio Distributions

The notebook compares loan amount, interest rate, and DTI distributions by default status.

![Loan Amount Distribution](visuals/loan_amount_distribution_by_default.png)

![Interest Rate Distribution](visuals/interest_rate_distribution_by_default.png)

![DTI Distribution](visuals/dti_distribution_by_default.png)

Borrower affordability is also visualized through annual income versus loan amount.

![Income vs Loan Amount](visuals/annual_income_vs_loan_amount_default_scatter.png)

## 7. Feature Analysis

The analysis includes correlation review, FICO distribution by grade, and average DTI by grade.

![Correlation Matrix](visuals/correlation_matrix_credit_features.png)

![FICO by Grade](visuals/fico_score_by_loan_grade_boxplot.png)

![Average DTI by Grade](visuals/average_dti_by_grade.png)

## 8. Logistic Regression Model

The model uses engineered credit-risk features, one-hot encoded categoricals, scaled numeric features, and `class_weight='balanced'`.

Model results:

| Metric | Value |
|---|---:|
| Accuracy | 0.659 |
| Precision | 0.222 |
| Recall | 0.655 |
| F1 | 0.332 |
| ROC-AUC | 0.717 |

![Confusion Matrix](visuals/confusion_matrix_logistic_regression.png)

![ROC Curve](visuals/roc_curve_logistic_regression.png)

![Precision Recall Curve](visuals/precision_recall_curve_logistic_regression.png)

## 9. Feature Importance

The notebook extracts logistic regression coefficients and ranks the top predictors by absolute coefficient.

![Top 20 Feature Importance](visuals/top20_feature_importance.png)

Feature importance was exported to:

```text
model/feature_importance.csv
powerbi_exports/feature_importance.csv
```

## 10. Risk Tier Calibration

Predicted default probabilities were binned into operational risk tiers.

| Risk Tier | Loan Count | Actual Default Rate | Avg Predicted Probability |
|---|---:|---:|---:|
| Low Risk | 32,936 | 2.02% | 15.98% |
| Medium Risk | 153,941 | 6.05% | 30.70% |
| High Risk | 173,853 | 13.34% | 49.67% |
| Very High Risk | 88,297 | 28.13% | 70.99% |

## 11. Power BI Export Layer

The following files were generated for Power BI:

- `grade_risk_summary.csv`
- `risk_tier_summary.csv`
- `state_risk.csv`
- `purpose_risk.csv`
- `model_metrics.csv`
- `feature_importance.csv`
- `income_tier_default.csv`
- `fico_band_analysis.csv`

The dashboard build spec defines a 3-page dashboard:

1. Portfolio Risk Overview
2. Borrower Risk Segmentation
3. Model Scorecard

## 12. Current Completion Status

Completed:

- Kaggle dataset downloaded
- Notebook executed end to end
- SQL outputs generated
- EDA visuals generated
- Logistic regression model trained and evaluated
- Model artifacts exported
- Power BI-ready CSVs exported
- Dashboard build spec and theme created

Not created:

- A `.pbix` Power BI Desktop file, because Power BI Desktop must be assembled separately from the exported CSVs.
