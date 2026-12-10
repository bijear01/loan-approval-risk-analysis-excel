# loan-approval-risk-analysis-excel
End-to-end exploratory analysis and interactive Excel dashboard evaluating credit risk, income tiers, and loan approval drivers across 30,000 applications

# Loan Application & Credit Risk Analysis Dashboard (Excel)

![Loan Application & Risk Analysis Dashboard](dashboard_preview.png)

## Project Overview
An end-to-end exploratory data analysis and interactive Excel Dashboard evaluating **30,000 retail loan applications**. The project investigates portfolio-wide approval drivers across income brackets, credit scores, default risk ratings, employment status, and repayment history-including a targeted deep dive  into why high-income applicants (`>£70k`) still face substantial rejection rates.

---

## Key Analytical Findings

### 1. Portfolio-Wide Trends (30,000 Applicants)
* **Overall Approval Rate:** **57.64%** (`17,291` approved vs `12,709` rejected).
* **Default Risk is the strongest Predictor:** Applicants rated **High Default Risk** face a **95.14** rejections rate, compared to just **3.67%** for **Low Defaukt Risk** applicants
* **Credit Score & Repayment History Matter Heavily:** Rejection rates climb sharply for **Very Poor (0-579)** credit  scores (**89.06** rejected), **Unemployed** applicants (**86.39% rejected), and applicants who **Defaulted** on a previous loan (**84.32%** rejected).
* **Loan Purpose Has Minimal Impact:** Approval rates remain relatively consistent (~55%-62%) across all loan purpose (Car, Home, Business, Education, Medical, Personal).

### 2. High-Income (`>£70k) Deep Dive
* **High Salary Does Not Guarantee Approval:** While`>£70k` earners achieve the highest approval rate (**62.91%**), more than a third (**37.09%**) are still denied.
* **Risk Rating Overrides Income and Credit Score:** Among `>£70` applicants flagged with **High Default Risk**, **94.76%** are rejected-includig **91.67%** of those  holding **Excellent (800+)** credit scores.
* **Debt Stacking & Loan Size:** Rejected high-income applicants carry **52% more active existing loans** on average (`1.60` vs `1.05`) and request **~£19.6K larger loans** (`£146.2k` vs. `£126.5k`) than approved peers.

---

## Business Recommendations
1. **Early Risk & Leverage Pre-Screening:** Flag applicants holding **2+ active loans** or **High Default Risk** indicators early in the underwriting funnel before full manual review.
2. **Tiered Loan Caps for Over-Leveraged High Earners:** Offer structured, smaller loan limits to `>£70k` applicants with multiple existing debts to reduce default exposure and improve conversion.

---

## Tools & Skills Demonstrated
* **Microsoft Excel:** Multi-dimensional Pivot Tables, calculated percentage-of-row breakdowns, `GETPIVOTDATA` / dynamic KPI cards, 100% Stacked Bar & Column PivotCharts, and cross-connected interactive Slicers.
* **Business Intelligence & Storytelling:** Translating raw transactional data into executive KPIs, visual hierarchy, and actionable credit-policy recommendations.

---

## How to Explore This Project
* **Quick View:** Open [`Loan_Application_Risk_Dashboard.pdf`](Loan_Application_Risk_Dashboard.pdf) directly in your browser for a 1-page executive snapshot.
* **Interactive Workbook:** Download [`Loan_Application_Risk_Dashboard.xlsx`](Loan_Application_Risk_Dashboard.xlsx) and use the **Income**, **Credit Score**, and **Default Risk** slicers on the `Dashboard` tab to filter all metrics dynamically.

