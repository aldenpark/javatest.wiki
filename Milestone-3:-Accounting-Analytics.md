# Accounting & Analytics

## 1) **Issue Title:** QuickBooks Online connector
**Body:**
### Summary
Push customers, invoices, and payments to QBO.
### Tasks
- OAuth; push on change; retry with error queue.
### Acceptance Criteria
- Records appear in QBO; failures retried or queued.

## 2) **Issue Title:** Revenue analytics API
**Body:**
### Summary
Expose MRR/ARR, churn, and invoice aging series.
### Tasks
- Materialized views or cached queries; JSON endpoints.
### Acceptance Criteria
- Returns series suitable for charts with basic tests.

## 3) **Issue Title:** Revenue dashboard UI
**Body:**
### Summary
Charts for MRR/ARR, churn, and aging with CSV export.
### Tasks
- Build dashboard; add export.
### Acceptance Criteria
- Renders datasets from analytics API; export works.
