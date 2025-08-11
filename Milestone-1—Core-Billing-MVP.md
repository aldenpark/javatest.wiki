# Core Billing MVP

## 1) **Issue Title:** Billing foundation (catalog, billing models, data layer)
**Body (paste below):**
### Summary
Introduce product/catalog and billing data layer to support checkout, invoices, and subscriptions.
### Tasks
- Add/adjust schema and migrations as needed for products, prices, customers, subscriptions, invoices, invoice_items, payments, refunds, webhook_events, idempotency_keys.
- Create JPA entities and Spring Data repositories.
- Smoke tests for basic CRUD.
### Acceptance Criteria
- App boots and can persist/read the above entities.

## 2) **Issue Title:** PaymentGateway port
**Body:**
### Summary
Define provider-agnostic billing interface.
### Tasks
- Interface + DTOs for customers, payment methods, one-time payments, refunds, subscriptions.
- In-memory fake implementation for unit tests.
### Acceptance Criteria
- Compiles; tests pass without any provider SDK.

## 3) **Issue Title:** Stripe adapter
**Body:**
### Summary
Implement PaymentGateway using Stripe Java SDK.
### Tasks
- Customer create/attach payment method; one-time payment; subscription create.
- Error mapping to domain exceptions.
### Acceptance Criteria
- Happy-path flows succeed in Stripe test mode.

## 4) **Issue Title:** App config profiles & secrets
**Body:**
### Summary
Separate dev/prod configs and secret wiring.
### Tasks
- `application-dev.yml`, `application-prod.yml`.
- Read env vars for Stripe secret and webhook secret; fail fast if missing.
### Acceptance Criteria
- Dev runs with sample `.env` values.

## 5) **Issue Title:** Checkout API
**Body:**
### Summary
Create hosted checkout sessions with idempotency.
### Tasks
- `POST /api/checkout/session` accepts product/price and customerId.
- Returns redirect URL.
- Respect `Idempotency-Key` header.
### Acceptance Criteria
- Returns 200 with URL; repeated POST returns same result.

## 6) **Issue Title:** Customer portal endpoint
**Body:**
### Summary
Expose Stripe Customer Portal URL for current customer.
### Tasks
- `GET /api/portal` returns URL.
### Acceptance Criteria
- Portal opens and shows subs/payment methods in test mode.

## 7) **Issue Title:** Webhook endpoint with signature verification
**Body:**
### Summary
Process Stripe webhooks safely.
### Tasks
- `POST /api/webhooks/stripe` verifies signature.
- Persist raw payload + event id; ignore duplicates.
- Async handler for event processing.
### Acceptance Criteria
- Stripe CLI deliveries succeed; duplicates are no-ops.

## 8) **Issue Title:** Invoice sync
**Body:**
### Summary
Mirror provider invoices into local model.
### Tasks
- On `invoice.*` events, upsert invoices and invoice_items; store PDF URL if provided.
### Acceptance Criteria
- Local totals match provider data.

## 9) **Issue Title:** Invoices API (read-only)
**Body:**
### Summary
List and fetch invoices for UI and email flows.
### Tasks
- `GET /api/invoices?customerId=...`
- `GET /api/invoices/{id}`
### Acceptance Criteria
- Returns local invoices with PDF URL when available.

## 10) **Issue Title:** Email invoices
**Body:**
### Summary
Send finalized invoice emails via Postmark or SendGrid.
### Tasks
- Configure provider with env var.
- Simple HTML template linking to invoice/portal.
### Acceptance Criteria
- Test email sends; failure path logged.

## 11) **Issue Title:** Minimal billing UI
**Body:**
### Summary
Add pricing, checkout redirect, invoices list, subscription status.
### Tasks
- Buttons call checkout/portal endpoints.
- Invoices table consumes Invoices API.
### Acceptance Criteria
- End-to-end demo works locally.

## 12) **Issue Title:** Refunds API
**Body:**
### Summary
Create refunds through provider and persist locally.
### Tasks
- `POST /api/refunds` {paymentId, amount}
- Record refund entity.
### Acceptance Criteria
- Refund visible in provider dashboard and local DB.

## 13) **Issue Title:** Dunning skeleton
**Body:**
### Summary
Scheduled job that finds open/overdue invoices and logs actions (no emails yet).
### Tasks
- Add scheduled task with feature flag.
### Acceptance Criteria
- Job runs and logs candidate invoices.

## 14) **Issue Title:** Security basics
**Body:**
### Summary
Minimize PCI scope and protect public endpoints.
### Tasks
- Hosted checkout/portal only; store token/brand/last4 only.
- Rate limit public APIs and webhooks; add Retry-After.
### Acceptance Criteria
- No raw card/ACH data stored; bursts receive 429.

## 15) **Issue Title:** Observability for billing
**Body:**
### Summary
Structured logs and Micrometer counters.
### Tasks
- Counters for payments created/failed, webhooks processed, invoice syncs.
### Acceptance Criteria
- Metrics exposed via actuator/Prometheus.

## 16) **Issue Title:** End-to-end tests (Stripe test mode)
**Body:**
### Summary
Automate checkout, subscription, and webhook processing tests.
### Tasks
- Use Stripe CLI locally/CI to deliver events.
- Assert DB state and idempotency behavior.
### Acceptance Criteria
- CI job passes with green e2e run.
