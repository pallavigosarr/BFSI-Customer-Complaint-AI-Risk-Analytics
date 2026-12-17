📐 Power BI DAX Measures Reference

All measures below are built on the bfsi_ai_classified_complaints table (2,000 records).

1. Core Volume & Risk KPIs

dax
Total Complaints = 
COUNTROWS('bfsi_ai_classified_complaints')

High Risk Escalations = 
CALCULATE(
    COUNTROWS('bfsi_ai_classified_complaints'),
    'bfsi_ai_classified_complaints'[ai_risk_level] = "High Escalation / Churn Risk"
)

Escalation Rate % = 
DIVIDE([High Risk Escalations], [Total Complaints], 0)

Immediate Escalation Cases = 
CALCULATE(
    COUNTROWS('bfsi_ai_classified_complaints'),
    'bfsi_ai_classified_complaints'[priority_action] = "Immediate Escalation"
)
Use code with caution.

2. Financial Exposure & Model Governance KPIs

dax
Portfolio Exposure at Risk = 
CALCULATE(
    SUM('bfsi_ai_classified_complaints'[account_balance_inr]),
    'bfsi_ai_classified_complaints'[ai_risk_level] = "High Escalation / Churn Risk"
)

Avg AI Confidence % = 
AVERAGE('bfsi_ai_classified_complaints'[ai_confidence_pct])
Use code with caution.

3. Dynamic Visual Conditional Formatting (RANKX)

dax
Category Risk Color = 
VAR CategoryRank = 
    RANKX(
        ALL('bfsi_ai_classified_complaints'[ai_issue_category]),
        [Portfolio Exposure at Risk],
        ,
        DESC,
        DENSE
    )
RETURN
IF(CategoryRank <= 2, "#DC2626", "#F59E0B")
Use code with caution.