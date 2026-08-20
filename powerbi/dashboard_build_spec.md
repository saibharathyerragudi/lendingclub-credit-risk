# Power BI Dashboard Build Spec

Dashboard title: **LendingClub Credit Risk Intelligence Dashboard**

Subtitle: **Loan Default Prediction | Portfolio Risk | Borrower Segmentation**

Theme: import `powerbi/lendingclub_risk_theme.json`. Use dark navy backgrounds with green, amber, and red risk colors.

## Data Sources

Connect these CSV exports from `powerbi_exports/`:

- `grade_risk_summary.csv`
- `risk_tier_summary.csv`
- `state_risk.csv`
- `purpose_risk.csv`
- `model_metrics.csv`
- `feature_importance.csv`
- `income_tier_default.csv`
- `fico_band_analysis.csv`

## Recommended Measures

```DAX
Overall Default Rate = AVERAGE(grade_risk_summary[default_rate])
Total Loans Analyzed = SUM(grade_risk_summary[total_loans])
Average Interest Rate = AVERAGE(grade_risk_summary[avg_int_rate])
Average FICO Score = AVERAGE(grade_risk_summary[avg_fico])
Grade A Default Rate = CALCULATE(AVERAGE(grade_risk_summary[default_rate]), grade_risk_summary[grade] = "A")
Grade FG Default Rate = CALCULATE(AVERAGE(grade_risk_summary[default_rate]), grade_risk_summary[grade] IN {"F", "G"})
Rate Multiple = DIVIDE([Grade FG Default Rate], [Grade A Default Rate])
High Risk Loans % = DIVIDE(
    CALCULATE(SUM(risk_tier_summary[loan_count]), risk_tier_summary[risk_tier] IN {"High Risk", "Very High Risk"}),
    SUM(risk_tier_summary[loan_count])
)
```

## Page 1 - Portfolio Risk Overview

KPI cards: Total Loans Analyzed, Overall Default Rate, Avg Interest Rate, Avg FICO Score.

Visuals: default rate by grade, default rate by interest-rate band, default rate by purpose, state default risk top/bottom 15.

Slicers: Loan Grade, Loan Purpose, State.

## Page 2 - Borrower Risk Segmentation

KPI cards: Grade F/G Default Rate, Grade A Default Rate, Rate Multiple, High Risk Loans %.

Visuals: income tier by grade grouped bars, employment length default rate, home ownership default rate, grade summary table.

Slicers: Income Tier, Home Ownership, Verification Status.

## Page 3 - Model Scorecard

KPI cards: Model AUC, Accuracy, Precision, Recall.

Visuals: top 20 feature importance, actual default rate by predicted risk tier, model metrics table, risk tier distribution.

Slicer: Risk Tier.
