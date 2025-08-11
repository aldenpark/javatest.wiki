# Milestone 2 — Subscriptions, Tax, Usage, Dunning

## 1) **Issue Title:** [M2] Subscription management API
**Body:**
### Summary
Create/cancel/pause/resume subscriptions; support proration.
### Tasks
- POST /api/subscriptions (create)
- POST /api/subscriptions/{id}/{cancel|pause|resume}
### Acceptance Criteria
- Actions reflected both locally and at provider.
### Dependencies
[M1] Stripe adapter for PaymentGateway
### Labels
backend, api, m2

## 2) **Issue Title:** [M2] Coupons & trials
**Body:**
### Summary
Apply coupons and trials in checkout/subscription flows.
### Tasks
- Accept coupon/trial config; show on invoices.
### Acceptance Criteria
- Discounted totals match provider.
### Dependencies
[M2] Subscription management API, [M1] Checkout API
### Labels
backend, m2

## 3) **Issue Title:** [M2] Tax integration (Stripe Tax)
**Body:**
### Summary
Enable automatic tax calculation.
### Tasks
- Turn on Stripe Tax; persist tax amounts.
### Acceptance Criteria
- Tax lines appear on invoices; totals match provider.
### Dependencies
[M1] Checkout API, [M1] Invoice sync
### Labels
backend, integration, m2

## 4) **Issue Title:** [M2] Usage ingest API
**Body:**
### Summary
Record usage events for metered pricing.
### Tasks
- POST /api/usage {subscriptionId, metric, quantity, timestamp}
### Acceptance Criteria
- Valid records persisted to usage_records.
### Dependencies
[M1] DB: catalog & billing tables
### Labels
backend, api, m2

## 5) **Issue Title:** [M2] Nightly usage rating job
**Body:**
### Summary
Rate usage into invoice items based on active price.
### Tasks
- Scheduled job creates pending invoice items; idempotent.
### Acceptance Criteria
- Re-runs safely; produces expected totals.
### Dependencies
[M2] Usage ingest API
### Labels
backend, scheduling, m2

## 6) **Issue Title:** [M2] Dunning v1 (retries + emails)
**Body:**
### Summary
Implement retry schedule and email notifications with portal link.
### Tasks
- Store next-attempt timestamps; send emails via provider.
### Acceptance Criteria
- Retry timeline visible; emails sent in dev.
### Dependencies
[M1] Dunning skeleton, [M1] Email invoices
### Labels
backend, scheduling, m2

## 7) **Issue Title:** [M2] React polish: subs & invoices
**Body:**
### Summary
Manage plan, show tax totals, add invoice aging badges.
### Tasks
- UI for pause/cancel/resume; display tax and aging.
### Acceptance Criteria
- Matches API behavior; handles errors.
### Dependencies
[M2] Subscription management API, [M2] Tax integration
### Labels
frontend, m2
