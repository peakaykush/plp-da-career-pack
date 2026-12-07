# Data Analytics Interview Preparation

**Candidate:** Peter Kuria  
**Target Roles:** Junior Data Analyst | Product / Growth Analyst | Healthcare & Biomedical Data Analyst  

---

## Part 1: Five Core Technical Questions

### 1. Explain a `LEFT JOIN` (and how it differs from an `INNER JOIN`)
A `LEFT JOIN` returns **all rows from the left table** along with matching rows from the right table. Where no match exists in the right table, SQL fills the right-table columns with `NULL`. By contrast, an `INNER JOIN` drops unmatched rows from either side.

**When I use it in practice:** In my **PesaPap Growth Analytics** project (`plp-da-a7-pesapap-growth-analytics`), computing **user activation rate by acquisition channel** requires a `LEFT JOIN` from `users` onto `transactions` (`ON u.user_id = t.user_id AND t.txn_date >= u.signup_date`). An `INNER JOIN` would silently drop unactivated signups (`284` dormant users) and falsely inflate activation to 100%, whereas a `LEFT JOIN` preserves the full denominator (`3,000` users) to measure the true `90.53%` activation rate:

```sql
SELECT
    u.acquisition_channel,
    COUNT(DISTINCT u.user_id) AS registered_users,
    COUNT(DISTINCT CASE WHEN t.txn_id IS NOT NULL THEN u.user_id END) AS activated_users
FROM users u
LEFT JOIN transactions t
    ON u.user_id = t.user_id AND t.txn_date >= u.signup_date
GROUP BY u.acquisition_channel;
```

---

### 2. How do you handle missing data?
Missing data is never handled with a single blind rule; I first diagnose **why** values are missing across the six data-quality dimensions and choose between **domain-informed imputation**, **flagging**, or **documented removal**:
1. **Impute when missingness has a clear business meaning:** In my Track A retail capstone (`plp-capstone-a-peter-kuria`), `240` null `discount_pct` values reflected no promotion applied, so `src/cleaning.py` imputed them as `0.00`; `366` missing `payment_method` entries were labeled `'Unknown'` so total revenue sums stayed intact while keeping payment-share audits honest.
2. **Preserve missingness or drop only when integrity fails:** In the same pipeline, `71` orphan `customer_id` references (`CUST-9999`) and `85` pre-signup order timestamps could not be safely guessed without fabricating customer RFM tenure, so they were dropped and logged (`318` validity rows removed out of `16,220`), retaining `96.3%` clean records.
3. **Always log & quantify:** Every imputation or removal step is returned in an auditable `cleaning_log` DataFrame rather than hidden inside manual spreadsheet edits.

---

### 3. When do you report the Mean vs. the Median?
* **Mean** is the arithmetic average ($\frac{\sum x_i}{n}$). It is optimal for symmetric distributions without extreme outliers and is directly additive (e.g., $\text{Mean AOV} \times \text{Order Count} = \text{Total Revenue}$).
* **Median** is the 50th percentile middle value. It is robust against heavy right-skew or outliers and better represents the "typical" observation.

**Real Example from my Capstone:** Across `15,625` clean orders at Duka Electronics, order net revenue is strongly right-skewed (`min KES 1,760` to `max KES 562,400`):
* **Mean Order Value (AOV):** `KES 50,031.95`
* **Median Order Value:** `KES 32,550.00`
For financial forecasting (`Revenue = AOV × Orders`), the **Mean** is mathematically required; however, when designing an everyday consumer loyalty threshold or pricing tier, the **Median** prevents high-ticket MacBook/TV corporate purchases from distorting what a typical shopper spends.

---

### 4. What does a $p$-value mean (and what does it NOT mean)?
A **$p$-value** is the probability of observing a test statistic at least as extreme as the one measured in our sample, **assuming the null hypothesis ($H_0$) is true**.

* **What it does NOT mean:** It is *not* the probability that $H_0$ is true, nor does a small $p$-value alone prove practical business importance (statistical significance $\ne$ commercial magnitude).
* **Applied Example:** In my **PesaPap onboarding A/B test** ($N=3,000$), Variant B achieved a `13.81%` conversion rate vs. `10.46%` for Control A (`+31.96%` relative lift). A Chi-Square test yielded $\chi^2 = 7.8197, p = 0.00517$. Because $p = 0.00517 < \alpha = 0.05$, we reject $H_0$: if there were truly no difference between screens, we would expect a gap this large less than $0.52\%$ of the time purely by random sampling noise. I always pair the $p$-value with a **95% Confidence Interval** (`[+1.01%, +5.67%]`) to size the real business impact before recommending rollout.

---

### 5. How would you investigate a sudden drop in sales?
I follow a structured, top-down diagnostic tree to isolate **technical artifacts vs. real business drivers** before jumping to conclusions:
1. **Data Pipeline & Completeness Check (First 15 mins):** Verify there isn't an ETL failure, partial reporting month (e.g., in PesaPap, June logs ended on June 13th, making a 13-day month look like a drop), duplicate filtering bug, or currency/timestamp formatting change.
2. **Volume vs. Price Decomposition:** Split $\text{Revenue} = \text{Active Buyers} \times \text{Orders per Buyer} \times \text{AOV}$ to determine whether traffic dropped, conversion fell, or basket sizes shrank.
3. **Slice by Segment (Channel, Region, Category):** Run SQL `GROUP BY` / `LAG()` comparisons across branches, channels (`Online` vs `In-store`), and categories to check if the drop is localized (e.g., an M-Pesa gateway outage online or stockout on top-selling laptops) or enterprise-wide.
4. **Calendar & Promotional Confounders:** Compare Year-over-Year (YoY) and Month-over-Month (MoM) to distinguish post-promo/post-festive dips (e.g., post-December normalization) from structural churn.
5. **External & Operational Context:** Check competitor pricing, supplier delays, or payment downtime before presenting a root-cause brief and remediation plan to leadership.

---

## Part 2: Behavioural Questions (STAR Method)

### Story 1: Leading Under Operational Pressure & Root-Cause Troubleshooting
*Target Competencies: Ownership, Cross-Functional Communication, Analytical Problem Solving*

* **Situation:** As **Team Leader – Maintenance at Reliance Hospital** (beginning March 2026), I oversee equipment reliability across critical hospital departments including ICU, operating theatres, renal, and diagnostic units where unscheduled downtime directly affects patient care. Early in my tenure, recurring equipment fault alerts across high-utilization clinical departments risked reactive repairs delaying procedures.
* **Task:** Establish proactive visibility into fault patterns, coordinate maintenance technicians effectively, and shorten turnaround times for critical medical equipment servicing.
* **Action:** I structured preventive maintenance schedules by clinical criticality, paired systematic root-cause fault diagnosis with standardized repair and calibration documentation, and instituted regular fault follow-ups across technicians and clinical department heads so recurring equipment issues were escalated and resolved early.
* **Result:** Improved coordination and timely fault resolution across ICU, theatre, and renal services, strengthened compliance with electrical safety and operational reliability documentation, and built the operational discipline I now bring directly to data quality auditing and SLA-driven analytics.

---

### Story 2: Catching Silent Data Corruption Before Presenting Executive KPIs
*Target Competencies: Attention to Detail, Data Integrity, Stakeholder Communication*

* **Situation:** While preparing an executive KPI scorecard and cohort retention analysis for **PesaPap** (`12,000` mobile-money transactions across `3,000` users), initial aggregate transaction volume looked healthy, yet preliminary cohort tables produced impossible early-month spikes.
* **Task:** Audit the relational pipeline end-to-end before submitting KPIs or A/B recommendations to the Head of Growth.
* **Action:** I wrote a dedicated SQL validation query joining `transactions` and `users` on `user_id` to test chronological integrity (`txn_date < signup_date`). The audit uncovered **3,737 raw transactions (31.14% of all records, totaling KES 4.96M across 1,749 users)** dated strictly before the customer's registered signup date. Instead of silently deleting them or reporting inflated historical GMV, I applied a documented validity filter (`txn_date >= signup_date`), built explicit incomplete-window flags (`*`) for the partial June cutoff, and documented both the root cause and schema-constraint fix in the executive memo.
* **Result:** Preserved **8,263 verified transactions (`KES 11.05M` GMV)** for accurate KPI reporting, prevented distorted Month-0 retention conclusions, and delivered an honest, audit-ready analysis with concrete engineering guardrails for production logging.
