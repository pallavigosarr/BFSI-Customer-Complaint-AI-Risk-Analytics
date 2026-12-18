# 🏦 BFSI Customer Complaint & Risk Escalation AI Analytics

## 📌 Business Problem
Retail banks, credit card issuers, and financial KPOs receive thousands of unstructured customer support queries and complaints daily—ranging from card declines, stuck ATM cards, and pending transfers to unauthorized charges and account closure threats. Manual first-in-first-out (FIFO) ticket triage creates two major operational risks:
1. **Delayed Fraud & Churn Intervention:** High-net-worth customers threatening account closure or reporting stolen cards wait in the same queue as routine FAQ inquiries.
2. **Volume Bias Over Value Bias:** Operations teams often prioritize by ticket count rather than **Portfolio Exposure at Risk (₹)**.

---

## 🎯 Project Objective
Build an end-to-end AI-Assisted NLP & Business Intelligence pipeline on **2,000 real retail banking customer queries** (`mteb/banking77` dataset, records `CFPB-100000` to `CFPB-101999`) to:
1. Classify raw customer narratives into **5 operational banking categories** using batch GPU Zero-Shot inference.
2. Score escalation and churn urgency alongside model confidence metrics (`ai_confidence_pct`).
3. Combine AI risk classifications with customer portfolio tiers (**Wealth / Platinum**, **Gold**, **Mass Affluent**, **Standard**) and account balances (**₹5,000 – ₹2,50,000**) to quantify **Portfolio Exposure at Risk** and flag **Immediate Escalation** accounts in Power BI.

---

## 🛠️ Tech Stack & Pipeline Architecture
* **Data Source:** Hugging Face `mteb/banking77` retail banking dataset (2,000 sampled queries) + simulated portfolio exposure modeling (`Pandas`, `NumPy`).
* **AI / NLP Engine:** `MoritzLaurer/DeBERTa-v3-base-mnli-fever-anli` via Hugging Face `transformers` (`batch_size=32` on Google Colab T4 GPU).
* **Data Hygiene:** 350-character text truncation cap, newline normalization, and null/short-string filtering prior to inference and CSV export for clean Power BI schema ingestion.
* **Business Intelligence:** Microsoft Power BI Desktop (DAX Measures, `RANKX` Dynamic Conditional Formatting, Built-in Key Influencers AI Visual).

---

## 🔍 Key Data Interpretations & Analytical Findings
An audit of the 2,000 AI-classified retail banking records and Power BI KPIs reveals five critical insights:

1. **Concentrated Financial Exposure (4.8% of Tickets = ₹7.29M at Risk):**
   * Out of **2,000 total complaints**, only **96 cases (4.8% escalation rate)** are flagged as `High Escalation / Churn Risk`, yet they represent **₹72,89,000 (~₹7.29M)** in Portfolio Exposure at Risk.
   * Just **34 Immediate Escalation cases** (high-risk Gold and Wealth/Platinum clients with balances `>= ₹75,000`) account for **₹49,55,260 (~₹4.96M)**—**68% of total portfolio exposure**.

2. **Volume Leader vs. Value-at-Risk Leader:**
   * **Highest Ticket Volume:** `Account Access & Customer Support Failure` drives the majority of everyday operational volume (~55%+ of queries), spanning card activations, declined payments, pending top-ups/transfers, and ATM errors (`CFPB-100015`, `CFPB-100109`, `CFPB-101242`).
   * **Highest Financial Exposure:** `Loan Servicing, EMI & Foreclosure Delay` leads all categories with **₹2,666K (₹26.66 Lakh)** at risk, followed closely by `Account Access & Customer Support Failure` at **₹2,240K (₹22.40 Lakh)**, `Billing, Late Fee & Interest Overcharge` (**₹1,305K**), `Unauthorized Transaction & Fraud Dispute` (**₹988K**), and `Credit Report & Score Error` (**₹90K**).
   * **Top Churn Driver:** Power BI's Key Influencers AI visual confirms that complaints categorized under `Loan Servicing, EMI & Foreclosure Delay` are **1.93x more likely** to trigger `High Escalation / Churn Risk`.

3. **Top-Tier Clients Hold ~75% of Risk Exposure:**
   * **Wealth / Platinum** accounts represent **49.1% (₹3,580K)** of total portfolio exposure at risk, while **Gold** accounts contribute **25.56% (₹1,863K)** and **Mass Affluent** accounts add **22.14% (₹1,614K)**.
   * Combining `ai_risk_level = "High Escalation / Churn Risk"` with `account_balance_inr >= 75,000` cleanly isolates urgent VIP retention cases—such as Wealth/Platinum clients demanding immediate card delivery, PIN resets, or account closure (`CFPB-100148`, `CFPB-100974`, `CFPB-101247`, `CFPB-100347`).

4. **High-Confidence Fraud & Emergency Signals Require Zero-Latency Routing:**
   * Queries involving stolen/cloned cards, unrecognized withdrawals, and urgent failed transfers (`CFPB-100040`, `CFPB-100164`, `CFPB-100186`, `CFPB-101073`) consistently score **85%–99% AI confidence**, enabling automated zero-latency routing.

5. **Zero-Shot Semantic Drift on General FX & FAQ Queries (43.06% Overall Avg Confidence):**
   * While explicit operational failures achieve **80%–99% confidence**, general inquiries on foreign exchange rates, virtual cards, and KYC identity checks (`CFPB-100001`, `CFPB-100008`, `CFPB-100110`) score **22%–35% confidence** and frequently drift into `Loan Servicing` or `Billing`.
   * **Takeaway:** Tracking `ai_confidence_pct` separates high-certainty tickets (`>= 70%`) for automation from low-confidence edge cases (`< 40%`) for human triage or taxonomy expansion.

---

## 💡 Strategic Recommendations for Banking Operations
1. **Deploy Confidence-Threshold Routing (`>= 70%` Auto-Action vs. `< 40%` Human Triage):**
   * Automatically route high-confidence `Unauthorized Transaction & Fraud Dispute` and lost/stolen card tickets directly to the 24/7 Fraud & Card-Freeze Desk, bypassing standard tier-1 chat queues.
   * Route tickets with `ai_confidence_pct < 40%` to human review or expand the Zero-Shot label taxonomy to include dedicated *FX & International Transfers* and *KYC & Card Issuance* categories.
2. **Launch Proactive "Pending Transfer & Top-Up" In-App Status Alerts:**
   * A large share of `Account Access & Customer Support Failure` volume stems from customers checking on "pending" transfers, cheque deposits, or ATM withdrawals. Real-time in-app progress trackers will deflect repetitive tickets and lower escalation rates.
3. **Institute a 2-Hour SLA Callback for `Immediate Escalation` Accounts (`Balance >= ₹75,000`):**
   * Equip Relationship Managers with the Power BI Action Queue Table filtered to `priority_action = "Immediate Escalation"` to proactively retain the **34 high-value accounts** holding **₹4.96M** in at-risk balances.

---

## 📊 Power BI Dashboard Preview
<img width="867" height="493" alt="bfsi_dashboard_preview" src="https://github.com/user-attachments/assets/deecc26a-53a6-46e9-9fa8-c13f62c4af7f" />



### Key Dashboard Components
* **Executive KPI Cards:** Total Complaints (`2,000`), Escalation Rate % (`4.8%` / `0.05`), Portfolio Exposure at Risk (`₹7.29M`), Immediate Escalation Cases (`34`), High-Risk Escalations (`96`), and Average AI Confidence % (`43.06%`).
* **Dynamic Risk Bar Chart:** Ranks operational issue categories by Portfolio Exposure at Risk using a `RANKX` DAX measure to highlight the top 2 risk drivers in Red and remaining categories in Blue.
* **Key Influencers AI Visual:** Identifies which issue categories and customer segments statistically increase the likelihood of `High Escalation / Churn Risk` (`1.93x` lift for Loan Servicing).
* **Portfolio Exposure Donut Chart:** Breaks down financial exposure at risk across customer tiers (`Wealth / Platinum` at `49.1%`, `Gold` at `25.56%`, `Mass Affluent` at `22.14%`).
* **Prioritized Action Queue Table:** Displays individual `complaint_id`, `customer_tier`, `ai_issue_category`, `account_balance_inr` (`₹4,955,260` total across the 34 immediate escalation cases), `priority_action`, and `clean_text`.

---

## 🚀 How to Reproduce This Project
1. Open `bfsi_nlp_risk_classification.ipynb` in Google Colab with **T4 GPU** enabled.
2. Run all cells to load `mteb/banking77`, execute batch Zero-Shot classification, normalize line breaks, and export `bfsi_ai_classified_complaints.csv`.
3. Open `BFSI_AI_Risk_Dashboard.pbix` in Power BI Desktop and click **Refresh** to load the dataset and DAX visuals.


👤 Author

Pallavi Gosar
Finance Post Graduate | Data Analyst (SQL • Power BI • Advanced Excel • Python • AI-Assisted Analytics)
🔗 www.linkedin.com/in/pallavi-gosarr-10559322 | 💻 [GitHub Portfoli](https://github.com/pallavigosarr)


👤 Author
Pallavi Gosar
