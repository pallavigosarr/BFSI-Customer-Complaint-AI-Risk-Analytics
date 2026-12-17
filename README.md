🏦 BFSI Customer Complaint & Risk Escalation AI Analytics

📌 Business Problem

Retail banks, credit card issuers, and financial KPOs receive thousands of unstructured customer support queries and complaints daily—ranging from card declines, stuck ATM cards, and pending transfers to unauthorized charges and account closure threats. Manual ticket triage creates two major operational risks:
1. Delayed Fraud & Churn Intervention: High-net-worth customers threatening account closure or reporting stolen cards sit in the same first-in-first-out queue as routine FAQ inquiries.
2. Volume Bias Over Value Bias: Operations teams often prioritize by ticket count rather than Portfolio Exposure at Risk (₹).

🎯 Project Objective

Build an end-to-end AI-Assisted NLP & Business Intelligence Pipeline on 2,000 real retail banking customer queries (mteb/banking77 dataset, records CFPB-100000 to CFPB-101999) to:
1. Automatically classify raw customer narratives into 5 operational banking categories using batch GPU Zero-Shot inference.
2. Score escalation and churn urgency alongside model confidence metrics (ai_confidence_pct).
3. Combine AI risk classifications with customer portfolio tiers (Wealth / Platinum, Gold, Mass Affluent, Standard) and account balances (₹5,000 – ₹2,50,000) to quantify Portfolio Exposure at Risk and flag Immediate Escalation accounts in Power BI.

🛠️ Tech Stack & Pipeline Architecture

• Data Source: Hugging Face mteb/banking77 retail banking dataset (2,000 sampled customer queries) + simulated portfolio exposure modeling (Pandas, NumPy).
• AI / NLP Engine: MoritzLaurer/DeBERTa-v3-base-mnli-fever-anli via Hugging Face transformers (batch_size=32 on Google Colab T4 GPU).
• Data Hygiene: Regex line-break normalization ([\r\n]+) prior to CSV export to ensure strict 1:1 row integrity during Power Query ingestion.
• Business Intelligence: Microsoft Power BI Desktop (DAX Measures, RANKX Dynamic Conditional Formatting, Built-in Key Influencers AI Visual).
text
Hugging Face (banking77) ➡️ Python Batch Zero-Shot NLP ➡️ Exposure Triage Rules ➡️ Clean CSV (2,000 rows) ➡️ Power BI Risk Dashboard
Use code with caution.

🔍 Key Data Interpretations & Analytical Findings

An audit of the 2,000 AI-classified retail banking records reveals four critical patterns:
1. Account Access & Payment Friction Dominates Ticket Volume (~55%+ of Queries):
	• The largest operational bottleneck is Account Access & Customer Support Failure, driven by recurring failures in card activation, declined card payments, pending top-ups/transfers, ATM cash dispensing errors, and lost/stolen phone or card freezes (e.g., CFPB-100015, CFPB-100109, CFPB-101242).
	• Notably, model confidence is highest (80%–99%) on explicit operational failures such as failed transfers, missing cheque/cash deposits, and app top-up errors (CFPB-100049, CFPB-100109, CFPB-101551).
2. High-Confidence Fraud & Card-Theft Signals Require Zero-Latency Routing:
	• Queries involving stolen cards, cloned cards, and unrecognized withdrawals (e.g., CFPB-100040, CFPB-100164, CFPB-100186, CFPB-101073) consistently score 85%–95%+ AI confidence under Unauthorized Transaction & Fraud Dispute.
3. Exposure-Weighted Triage Separates Urgent Wealth/Gold Churn from Routine FAQs:
	• Combining ai_risk_level = "High Escalation / Churn Risk" with account_balance_inr >= 75,000 isolates high-value Immediate Escalation cases—such as Wealth/Platinum and Gold customers explicitly demanding immediate account termination (CFPB-100347, CFPB-100430, CFPB-101541) or reporting stolen cards (CFPB-101073).
4. Zero-Shot Semantic Drift on Ambiguous / FX Queries (Human-in-the-Loop Opportunity):
	• Because mteb/banking77 comes from a digital multi-currency retail banking domain, general inquiries about foreign currency exchange rates, disposable virtual cards, and KYC identity verification frequently map with lower confidence (22%–35%) into Loan Servicing, EMI & Foreclosure Delay or Billing, Late Fee & Interest Overcharge (e.g., CFPB-100001, CFPB-100008, CFPB-100110).
	• Takeaway: Tracking ai_confidence_pct directly in the dataset allows analysts to separate high-certainty operational tickets (>= 60%) from low-confidence edge cases (< 35%) that require label refinement or human review.

💡 Strategic Recommendations for Banking Operations

Based on the dashboard findings, leadership should implement three concrete actions:
1. Deploy Confidence-Threshold Routing (>= 70% Auto-Action vs. < 40% Human Triage):
	• Automatically route high-confidence Unauthorized Transaction & Fraud Dispute and lost/stolen card tickets directly to the 24/7 Fraud & Card-Freeze Desk, bypassing standard tier-1 chat queues.
	• Route tickets with ai_confidence_pct < 40% to a human review queue or expand the Zero-Shot label taxonomy to include dedicated FX & International Transfers and KYC & Card Issuance categories.
2. Launch Proactive "Pending Transfer & Top-Up" In-App Status Alerts:
	• A substantial share of Account Access & Customer Support Failure volume comes from anxious customers asking why a transfer, cheque deposit, or ATM withdrawal is still "pending." Adding real-time progress trackers in the mobile app will deflect repetitive support tickets and reduce escalation rates.
3. Institute SLA Priority Callbacks for Immediate Escalation Accounts (Balance >= ₹75,000):
	• Equip the Retention & Relationship Management team with the Power BI Action Queue Table filtered to priority_action = "Immediate Escalation" so Wealth/Platinum and Gold customers experiencing service friction receive proactive outreach within 2 hours.

📊 Power BI Dashboard Preview

(Replace the image path below with your actual screenshot uploaded to the images/ folder)

Key Dashboard Components

• Executive KPI Cards: Total Complaints (2,000), High-Risk Escalations, Escalation Rate %, Portfolio Exposure at Risk (₹), Immediate Escalation Cases, and Average AI Confidence %.
• Dynamic Risk Bar Chart: Ranks operational issue categories by Portfolio Exposure at Risk, using a RANKX DAX measure to automatically highlight the top 2 risk drivers in Red (#DC2626) and remaining categories in Amber (#F59E0B).
• Key Influencers AI Visual: Identifies which issue categories and customer segments statistically increase the likelihood of High Escalation / Churn Risk.
• Prioritized Action Queue Table: Displays individual complaint_id, customer_tier, account_balance_inr, priority_action, and clean_text for immediate operational follow-up.

🚀 How to Reproduce This Project

1. Open bfsi_nlp_risk_classification.ipynb in Google Colab with T4 GPU enabled.
2. Run all cells to load mteb/banking77, execute batch Zero-Shot classification, strip newline characters, and export bfsi_ai_classified_complaints.csv.
3. Open BFSI_AI_Risk_Dashboard.pbix in Power BI Desktop and click Refresh to load the dataset and DAX visuals.

👤 Author

Pallavi Gosar
Finance Post Graduate | Data Analyst (SQL • Power BI • Advanced Excel • Python • AI-Assisted Analytics)
🔗 [https://www.linkedin.com/in/pallavi-gosarr-10559322/](https://www.linkedin.com/in/pallavi-gosarr-10559322/)| 💻 [GitHub Portfolio](https://github.com/pallavigosarr)
