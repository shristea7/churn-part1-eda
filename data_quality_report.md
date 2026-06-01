# Data Quality Report
**Capstone: D2C Customer Churn Intelligence**
**Snapshot Date:** 2025-09-30

---

## 1. Missing Values

| File | Column | Missing Count | Missing % | Impact |
|------|--------|--------------|-----------|--------|
| customers.csv | loyalty_tier | 1,386 | 57.8% | High — majority of customers not enrolled in loyalty program; treat nulls as "not enrolled" category, do not impute |
| customers.csv | skin_type | 401 | 16.7% | Medium — can impute with mode or encode as "Unknown" |
| orders.csv | rating | 80 | 0.8% | Low — exclude from average rating calculation; do not fill with global mean |

**Recommendation:** For loyalty_tier and skin_type, encode nulls as a separate category ("Not Enrolled", "Unknown") rather than imputing, since the absence itself is informative.

---

## 2. Duplicate / Duplicate-Like Records

| File | Issue | Count | Detail |
|------|-------|-------|--------|
| orders.csv | order_id ending in `_DUP` | 12 | Intentional duplicate simulation. These are real transactions with duplicate identifiers. Remove before computing per-customer metrics to avoid double counting. |

**Recommendation:** Filter out all rows where `order_id` contains `_DUP` before any aggregation.

---

## 3. Post-Snapshot Rows (Critical Leakage Risk)

| File | Column | Count | Detail |
|------|--------|-------|--------|
| orders.csv | order_date > 2025-09-30 | 1,872 | These rows exist only to construct the churn label. Using them as model features would be data leakage. |

**Recommendation:** Always filter orders to `order_date <= 2025-09-30` before feature engineering. This is a hard rule — not optional.

---

## 4. Outliers

| File | Column | Issue | Detail |
|------|--------|-------|--------|
| orders.csv | gross_amount | High outliers | Max value: ₹24,789. 99th percentile: ₹2,309. A small number of orders are 10x the typical order value. |

**Recommendation:** Cap gross_amount at the 99th percentile (₹2,309) when computing monetary features, or log-transform for modeling. Flag and investigate whether these are data entry errors or bulk orders.

---

## 5. Join / Key Coverage

| Join | Expected | Actual | Gap |
|------|----------|--------|-----|
| customers ↔ orders | 2,400 | ~2,390 | ~10 customers have no pre-snapshot orders |
| customers ↔ support_tickets | 2,400 | ~1,100 | ~1,300 customers have no tickets (expected — not every customer contacts support) |
| customers ↔ web_events | 2,400 | 2,400 | No gap |
| customers ↔ churn_labels | 2,400 | 2,400 | No gap |
| customers ↔ interventions | 2,400 | 2,400 | No gap |

**Recommendation:** Use left join from customers as the universe. Customers with no tickets should have ticket features set to 0, not NULL.

---

## 6. Date Consistency

- `signup_date` range: 2024-01-01 to 2025-09-15 — all before or on snapshot date. No issues.
- `ticket_date` range: 2024-01-13 to 2025-09-30 — all pre-snapshot. No issues.
- `order_date` contains post-snapshot dates (see Section 3 above).
- `web_events_snapshot.csv` and `churn_labels.csv` all carry `snapshot_date = 2025-09-30` consistently.

---

## 7. Columns That Risk Leakage If Used Incorrectly

| Column | File | Leakage Risk | Reason |
|--------|------|-------------|--------|
| order_date > 2025-09-30 rows | orders.csv | **Critical** | Post-snapshot purchases explain churn label — direct leakage |
| churn_next_60d | rfm_modeling_snapshot.csv | **Critical** | This is the target variable — must not be used as a feature |
| split | rfm_modeling_snapshot.csv | Medium | Must only be used to partition data, not as a feature |

---

## Summary

The dataset is well-structured with intentional quality issues embedded for audit practice. The two non-negotiable rules before any modeling are:

1. Remove post-snapshot orders from all feature computations.
2. Remove `_DUP` order records before aggregation.

Everything else (nulls, outliers) is manageable with standard preprocessing.
