# Case Study #3: Fintech Subscription Churn & Cross-Border Payment Failure Audit

**Author:** Kuntheaduongchet Kea  
**Focus Areas:** Payment Operations Analytics, Customer Churn Diagnostics, Relational SQL & BI Reporting  
**Tools Used:** SQLite (`INNER JOIN`, `GROUP BY`, `COUNT DISTINCT`), Microsoft Excel (2D Cross-Tab Pivot Tables)  

---

## 1. Executive Summary
An operational audit of subscription billing logs and user account records revealed a critical revenue leak: **over half of total billed volume (`$245.00` out of `$486.00`, or `50.4%`) was lost to failed payment transactions**, exceeding collected revenue (`$241.00`).

Cross-referencing transaction logs against user metadata pinpointed two root causes:
1. **100% Geographic & Tier Concentration:** All 5 failed transactions occurred exclusively on high-value **`$49.00` Pro Tier** accounts in the **United Kingdom (`$147.00` lost)** and **Singapore (`$98.00` lost)**, while the US and Germany experienced zero payment failures.
2. **High Involuntary Churn (`75%`):** Out of 4 churned users across the platform, **3 churned directly following failed payment attempts**—indicating that paying customers are being lost to preventable international card-processing friction rather than product dissatisfaction.

---

## 2. Database Architecture & SQL Audit Methodology

To diagnose revenue leakage across normalized relational tables, user profile records (`users`) were joined with billing event logs (`transactions`) via `user_id` inside **SQLite**.

### Query 1: Revenue Collected vs. Lost to Failed Payments
```sql
SELECT 
    t.tx_status,
    COUNT(t.tx_id) AS total_transactions,
    SUM(t.amount_usd) AS total_amount_usd
FROM users u
JOIN transactions t ON u.user_id = t.user_id
GROUP BY t.tx_status;
```
* **Finding:** While `7` transactions succeeded (`$241.00`), `5` failed transactions accounted for `$245.00` in uncollected revenue due to higher average ticket sizes (`$49.00` Pro plans).

### Query 2: Geographic & Subscription Tier Failure Breakdown
```sql
SELECT 
    u.country,
    u.plan_tier,
    COUNT(t.tx_id) AS failed_attempts,
    SUM(t.amount_usd) AS lost_revenue_usd
FROM users u
JOIN transactions t ON u.user_id = t.user_id
WHERE t.tx_status = 'Failed'
GROUP BY u.country, u.plan_tier
ORDER BY lost_revenue_usd DESC;
```
* **Finding:** Payment failures are isolated entirely to international Pro-tier subscribers in the **UK** (`3` failed attempts, `$147.00` lost) and **Singapore** (`2` failed attempts, `$98.00` lost).

### Query 3: Involuntary Churn Attribution (`COUNT DISTINCT`)
```sql
SELECT 
    u.account_status,
    COUNT(DISTINCT u.user_id) AS affected_users,
    COUNT(t.tx_id) AS total_failed_tx
FROM users u
JOIN transactions t ON u.user_id = t.user_id
WHERE t.tx_status = 'Failed'
GROUP BY u.account_status;
```
* **Finding:** Using `COUNT(DISTINCT u.user_id)` prevented double-counting repeat failures (such as User `102`, who failed twice), confirming that **3 unique churned accounts** were triggered by payment failures.

---

## 3. Executive Revenue Matrix (Excel Pivot Table)

Exporting the joined SQL dataset into Microsoft Excel produced a 2-dimensional country-by-status revenue breakdown:

| Country | Failed Revenue (`USD`) | Collected Revenue (`USD`) | Total Billed Volume (`USD`) | Failure Rate (% of Volume) |
| :--- | :--- | :--- | :--- | :--- |
| **UK** | **$147.00** | $49.00 | $196.00 | **75.0%** |
| **SG** | **$98.00** | $15.00 | $113.00 | **86.7%** |
| **US** | $0.00 | $128.00 | $128.00 | **0.0%** |
| **DE** | $0.00 | $49.00 | $49.00 | **0.0%** |
| **Grand Total** | **$245.00** | **$241.00** | **$486.00** | **50.4%** |

---

## 4. Operational Recommendations for Leadership
1. **Audit UK & Singapore Payment Gateways:** Partner with payment engineering to inspect decline codes on `$49.00` cross-border charges in the UK and SG (e.g., 3D Secure authentication timeouts, currency conversion blocks, or local bank fraud flags) and enable local acquiring routes.
2. **Deploy Automated Smart Retries:** Implement automated dunning sequences that retry failed Pro-tier cards at optimal intervals (24 hours, 72 hours, and 7 days post-failure) alongside automated in-app and email payment-update prompts.
3. **Introduce a 7-Day Billing Grace Period:** Prevent immediate status transitions from `'Active'` to `'Churned'` upon a single card decline, protecting up to **`$245.00` per billing cycle** in recoverable recurring revenue.
