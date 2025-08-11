# Milestone 3 — Accounting & Analytics

## 1) **Issue Title:** [M3] QuickBooks Online connector (one-way)
**Body:**
### Summary
Push customers, invoices, and payments to QBO.
### Tasks
- OAuth flow; push on change; retry on failure.
### Acceptance Criteria
- Records appear in QBO; basic error queue in app.
### Dependencies
[M1] Invoices API
### Labels
integration, backend, m3

## 2) **Issue Title:** [M3] Revenue analytics API
**Body:**
### Summary
Provide MRR/ARR, churn, and invoice aging series.
### Tasks
- Materialized views or cached queries; JSON endpoints.
### Acceptance Criteria
- Returns series suitable for charts.
### Dependencies
[M1] Invoice sync, [M2] Dunning v1
### Labels
backend, analytics, m3

## 3) **Issue Title:** [M3] React revenue dashboard
**Body:**
### Summary
Charts for MRR/ARR, churn, aging; CSV export.
### Tasks
- Build dashboard page; add export.
### Acceptance Criteria
- Renders datasets from analytics API.
### Dependencies
[M3] Revenue analytics API
### Labels
frontend, analytics, m3
