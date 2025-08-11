# Subscriptions, Tax, Usage, Dunning

## 1) **Issue Title:** Subscription management API
**Body:**
### Summary
Create, cancel, pause, and resume subscriptions; handle proration.
### Tasks
- `POST /api/subscriptions` (create)
- `POST /api/subscriptions/{id}/cancel`
- `POST /api/subscriptions/{id}/pause`
- `POST /api/subscriptions/{id}/resume`
### Acceptance Criteria
- Actions reflected locally and at provider.

## 2) **Issue Title:** Coupons and trials
**Body:**
### Summary
Apply coupons and trials in checkout and subscriptions.
### Tasks
- Accept coupon/trial inputs; reflect on invoices.
### Acceptance Criteria
- Discounted totals match provider.

## 3) **Issue Title:** Tax integration
**Body:**
### Summary
Enable automatic tax calculation and persistence.
### Tasks
- Enable provider tax; persist tax amounts and rates on invoices/items.
### Acceptance Criteria
- Tax lines appear and totals match provider.

## 4) **Issue Title:** Usage ingest API
**Body:**
### Summary
Record usage events for metered pricing.
### Tasks
- `POST /api/usage` {subscriptionId, metric, quantity, timestamp}
- Validate and persist records.
### Acceptance Criteria
- Valid records stored and queryable.

## 5) **Issue Title:** Nightly usage rating
**Body:**
### Summary
Convert usage into invoice items nightly.
### Tasks
- Scheduled job rates usage with current prices; idempotent.
### Acceptance Criteria
- Re-runs safely and produces expected totals.

## 6) **Issue Title:** Dunning v1 (retries + emails)
**Body:**
### Summary
Retry schedule and email notifications with portal link.
### Tasks
- Store next-attempt timestamps; send emails; show status in UI if available.
### Acceptance Criteria
- Retry timeline visible; emails deliver in dev.

## 7) **Issue Title:** UI polish for subscriptions & invoices
**Body:**
### Summary
Manage plan changes, display tax, and invoice aging badges.
### Tasks
- Controls for pause/cancel/resume; render tax totals and aging.
### Acceptance Criteria
- Matches API behavior and handles errors gracefully.
