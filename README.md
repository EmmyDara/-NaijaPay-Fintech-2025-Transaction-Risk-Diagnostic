# 💳 NaijaPay 2025 — Payment Performance, Operational Efficiency & Fraud Risk Analysis

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-green)
![PowerBI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow)
![DAX](https://img.shields.io/badge/DAX-Data%20Modeling-orange)

This is an end-to-end BI project covering **₦172.57M in successful and failed transaction volume** at NaijaPay, a Nigerian fintech. It sets out to answer one question:

> **Is an 86.38% success rate hiding a ₦40.75M operational leak, and where should management step in first? (₦25.09M excluding one unvalidated ₦15.66M POS decline)**

**Tools:** Python · Pandas · Matplotlib · Power Query · DAX · Power BI  
**Deliverable:** a 3-page executive dashboard and a diagnostic report

---

## 📌 Executive Summary

NaijaPay handled **4,950 transactions** in 2025. **4,276 succeeded (₦131.82M)**, which gives a **count-based success rate of 86.38%** (successful transactions divided by all 4,950 rows).

That headline looks healthy, but **₦40.75M in transaction value failed (514 transactions)**. One transaction stands out: a single ₦15.66M POS decline makes up 38% of all failed value. Without it, Mobile App (₦11.90M) and Web (₦6.08M) carry the most failed value by channel.

Two other things stand out. USSD is the slowest channel (mean 6,219ms), and the **62 confirmed fraud cases (₦5.60M)** share a clear pattern: they cluster around foreign IP addresses and new devices.

| Metric | 2025 Result |
|---|---|
| Total Processed Volume (All Statuses) | **₦178.53M** |
| Successful Transaction Volume | **₦131.82M** |
| Transaction Success Rate (Count) | **86.38%** (4,276 / 4,950) |
| Actual Fees Collected | ₦724.97K (0.55% of successful volume) |
| Failed Transaction Volume | **₦40.75M** |
| Failed Count | 514 |
| Reversed | 122 (₦5.18M) |
| Pending | 38 (₦0.78M) |
| Confirmed Fraud Cases | 62 (₦5.60M) |
| Individual share of segment-classified successful volume (₦129.01M) | 81.74% (₦105.45M); ≈80.0% of total successful volume |

> ₦2.81M of successful volume has no matched customer segment.

---

## 🛠️ Methodology & Data Governance

- **Data cleaning (Python/Pandas):** Exact duplicates were handled, and no duplicate IDs remain. According to the cleaning log, 50 duplicate transactions and 25 duplicate customers were removed.
- **Data modelling:** The Power BI model is a star schema (Transactions, Customers, Merchants, Response Codes) with DAX measures. While building it, I caught a sign error in the NRR DAX calculation, so NRR is excluded until it has been properly validated.
- **Fee reconciliation:** Logged fees did not fully match the theoretical tiered flat fees. The dashboard therefore reports the fees actually collected instead of reconstructing theoretical ones.
- **Data quality notes:**
  - The "P.O.S" channel label remains on 34 transactions, and "Unknown" on 100.
  - 190 transactions have no KYC tier: 50 have no customer ID, 25 have an ID that is not in the customers table, and 115 belong to customers with a blank tier.
  - 100 transactions have no matching merchant: 75 have a blank merchant ID and 25 have an ID that is not in the merchants table. Category views exclude them.
  - The 38 pending transactions are excluded from both success and failure counts.
  - 35 successful and 5 failed rows have no amount.
  - 15 "Failed" rows carry response code 0 and 20 have no code. These 35 rows are excluded from the responsible-party pie chart.
  - Among successful transactions, 10 have unparseable dates and 9 are dated outside 2025, so month-level totals add up to about ₦130.6M rather than ₦131.82M.

---

## 📸 Dashboard

> The dashboard charts include the ₦15.66M outlier (POS ₦18M, Health & Pharmacy ₦15.8M, Tier 3 average). See Finding 4.

**Page 1 — Executive Performance Overview**
![Page 1](page1.png)

**Page 2 — Operations & Failure Diagnostics**
![Page 2](page2.png)

**Page 3 — Risk Intelligence & Fraud Mitigation**
![Page 3](page3.png)

---

## 🔍 Key Findings (Observed → Root Cause → Action)

### 1. Responsibility for failures is shared between the Switch and customers
- **Observed:** Among the 479 of 514 failed rows with a mapped response code, failures are attributed by count to Customer (45.30%), Switch/Network (33.82%), Issuer Bank (14.61%), Merchant (3.97%) and Risk/Fraud (2.30%). The two most common failure reasons are Insufficient Funds (Code 51) and Limit Exceeded (Code 61).
- **Why:** The Switch/Network accounts for roughly a third of failures, which points to real infrastructure friction. Customer declines are also a large exposure: Codes 51 and 61 together come to ₦13.29M (₦2.87M for Code 51 and ₦10.41M for Code 61).
- **So what:** Improving the Switch alone will not fix the problem. The customer side needs pre-transaction balance checks and limit upgrades.

### 2. USSD is the latency bottleneck, and POS failed value is an outlier
- **Observed:** USSD is the slowest channel (mean 6,219ms, P95 31,455ms), while POS averages 2,146ms (P95 2,926ms). POS failed value comes almost entirely from one transaction, which makes up 87% of it. POS figures exclude 34 transactions labelled "P.O.S".
- **Why:** USSD has a genuine latency problem, with 77 transactions taking 12 seconds or more. These are slow transactions, not timeouts. USSD timeout declines (Code 68) number 23 (₦0.45M).
- **So what:** Latency engineering should focus on USSD.

### 3. Tier 1 limit friction is highly concentrated
- **Observed:** Tier 1 accounts for 44 of the 71 "Exceeds limit" (Code 61) failures, or 62% (₦6.24M of ₦10.41M). The Code 61 rate is 2.58% for Tier 1, 0.98% for Tier 2 and 0.50% for Tier 3. Tier 1 also has the highest overall failure rate (11.96%, against 9.95% for Tier 2 and 8.85% for Tier 3).
- **Average transaction value (all statuses):** Tier 1 ₦37.1K, Tier 2 ₦29.8K, Tier 3 ₦50.4K. Tier 3 is lifted by the single ₦15.66M outlier. Without it, Tier 3 falls to ₦30.8K and Tier 1 is the highest.
- **Note on the ₦50K limit:** 159 successful Tier 1 transactions exceed ₦50K, so a per-transaction cap is not visible in the data.
- **Why:** Customers reaching their limit thresholds account for a large share of Code 61 failures.
- **So what:** Because the limit declines are concentrated in Tier 1, a targeted upgrade flow is justified.

### 4. High volume does not mean high failure, and one transaction skews the picture
- **Observed:** Individual customers generate most of the successful volume. Health & Pharmacy looks like a major anomaly in failed value, but that comes entirely from one ₦15.66M transaction: TXN-2025-000268 (25 Jan 2025), at Carewell Clinic Kaduna (Health & Pharmacy), via POS, response code 5 "Do not honor", not flagged as fraud. It makes up 38% of the ₦40.75M failed volume. The next largest failed transaction is ₦1.25M, and the largest successful transaction is ₦6.86M.
- **Why:** Without this transaction, Health & Pharmacy failed value is about 10% of its successful value, compared with 19.0% for the platform (30.9% with the outlier included). The record needs to be validated against source data, since it may be a test or keying error.
- **So what:** Validate the transaction first, then set per-category SLAs.

**Impact on key metrics:**

| Metric | With it | Without it |
|---|---|---|
| Failed volume | ₦40.75M | ₦25.09M |
| POS failed value | ₦18.00M | ₦2.34M |
| Top failed-value channel | POS | Mobile App ₦11.90M, then Web ₦6.08M, USSD ₦3.06M |
| Top failed-value category | Health ₦15.84M | Travel ₦9.16M, then E-commerce ₦6.42M, Education ₦4.99M |
| Health failed value | ₦15.84M (17 txns) | ₦0.18M (16 txns) |
| Value-based responsible party | Issuer 43.8%, Customer 35.9% | Customer 58.3%, Switch 17.3%, Risk/Fraud 11.7%, Issuer 8.7% |

### 5. Fraud follows a combined device and IP pattern
- **Observed:** There are 62 confirmed fraud cases (₦5.60M). By channel, the confirmed-fraud rate is 2.99% for Web and 1.65% for Mobile, and 0% for POS, USSD and Agent Banking. The strongest signals are device and IP flags: Foreign IP (23.4% fraud rate against 0.46% for domestic IPs) and New Device (11.0% against 0.44% for existing devices). Transactions with both flags have a 41.8% fraud rate.
- **Why:** Fraud is concentrated in new devices and foreign IPs.
- **So what:** Apply step-up authentication specifically to `(Foreign IP AND New Device)` transactions.

---

## 🎯 Recommendations

| # | Priority | Action | Owner | Target KPI | Timeline |
|---|---|---|---|---|---|
| 1 | **P0** | Add step-up authentication for `(Foreign IP AND New Device)` transactions, and monitor false positives. | Risk + Product | Fraud volume: ₦5.60M → <₦3.92M; FP rate <2% | 6 wks |
| 2 | **P0** | Escalate USSD timeouts (P95 >30s) with telecom providers, and deploy a circuit-breaker retry. | Payments Ops + Eng | USSD timeout declines −20% | 6 wks |
| 3 | **P1** | Build a pre-transaction balance-check API with top issuers (addresses ₦2.87M of Code 51 exposure). | Product + Partnerships | Customer decline rate: −15% | 8 wks |
| 4 | **P1** | Validate TXN-2025-000268, and review how "Do not honor" is handled on high-value POS transactions. | Data + Payments Ops | Outlier confirmed or removed | 4 wks |
| 5 | **P2** | Add an in-app Tier 1 → Tier 2 upgrade prompt. Exposure: Tier 1 Code 61 failures, ₦6.24M. | Product + Compliance | Tier 1 Code 61 rate 2.58% → <1.5% (target assumption) | 10 wks |
| 6 | **P2** | Set per-category SLAs for the sectors with the most failed value (Travel ₦9.16M, E-commerce ₦6.42M, Education ₦4.99M). | Payments Ops | Category failure rate ≤ platform avg | 12 wks |

**30 / 60 / 90-Day Rollout**
- **Days 0–30:** Launch fraud step-up authentication (Foreign IP + New Device), escalate USSD latency with telecom providers, and validate TXN-2025-000268.
- **Days 31–60:** Ship USSD timeout retries, integrate the balance-check APIs (Code 51), and design the Tier 1 upgrade prompt.
- **Days 61–90:** Launch the Tier 1 upgrade prompt as an A/B test (Code 61), define category SLAs, and hold the first baseline-versus-actual impact review.

---

## 💰 Business Impact (Estimated)

| Lever | Exposure | Reduction (target assumption) | Value |
|---|---|---|---|
| Fraud step-up auth | ₦5.60M | 30% | ~₦1.68M loss avoided |
| USSD + POS retry / QoS | ₦3.06M USSD + ₦2.34M POS = ₦5.40M | 20% | ~₦1.08M |
| Balance-check (Code 51) | ₦2.87M | 15% | ~₦0.43M |
| Tier 1 upgrade (Code 61) | ₦6.24M | 15% | ~₦0.94M |
| **Total** | | | **~₦4.13M** |

*The reduction percentages are target assumptions, not figures derived from the data. Exposures may overlap (USSD and POS failures include Code 51 and 61 declines), so the total is an upper bound. Recovered volume also assumes that failed transactions would succeed on retry.*

**Fee uplift:** Recovered volume of ₦2.45M (1.08 + 0.43 + 0.94) at a 0.55% fee rate comes to about ₦13K. Fraud losses avoided do not generate fees.

**Why this matters beyond fees:** At typical fintech fee rates, the direct fee uplift from recovered volume is small. The stronger business case rests on **customer retention** (failed payments drive churn), **avoided fraud losses** and **lower support and retry costs**.

**Measurement plan:** The baseline is the Jan–Dec 2025 actuals, with a 90-day post-intervention window for each lever. Guardrail metrics are complaint rate, false-positive rate and KYC abandonment. Operations reviews results monthly and the executive team quarterly.

---
** Author **

**Alao Emmanuella** 
