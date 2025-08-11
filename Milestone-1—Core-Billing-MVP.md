# Milestone 1 — Core Billing MVP

## 1) **Issue Title:** [M1] DB: catalog & billing tables
**Body (paste below):**
### Summary
Add minimal schema for catalog and billing.
### Tasks
- Create tables: products, prices, customers, subscriptions, invoices, invoice_items, payments, refunds, webhook_events, idempotency_keys.
- Add Flyway/Liquibase migration.
### Acceptance Criteria
- Migrations run locally and in CI without errors.
- Tables match names above.
### Dependencies
None
### Labels
backend, db, m1

## 2) **Issue Title:** [M1] JPA entities & repositories
**Body:**
### Summary
Map schema from [M1] DB to JPA entities and Spring Data repos.
### Tasks
- Create entities for all M1 tables.
- Add basic CRUD repos.
### Acceptance Criteria
- App compiles; simple save/find tests pass.
### Dependencies
[M1] DB: catalog & billing tables
### Labels
backend, m1

## 3) **Issue Title:** [M1] Define PaymentGateway port
**Body:**
### Summary
Interface + DTOs for charges, refunds, customers, payment methods, subscriptions.
### Tasks
- Define interface and request/response DTOs.
- Add fake in-memory impl for unit tests.
### Acceptance Criteria
- Interface is independent of any provider SDK.
### Dependencies
[M1] JPA entities & repositories
### Labels
backend, architecture, m1

## 4) **Issue Title:** [M1] Stripe adapter for PaymentGateway
**Body:**
### Summary
Implement PaymentGateway using Stripe Java SDK (card + ACH).
### Tasks
- Customer create/attach PM, one-time payment, subscription create.
- Map provider errors to domain exceptions.
### Acceptance Criteria
- Happy-path flows work in Stripe test mode.
### Dependencies
[M1] Define PaymentGateway port
### Labels
backend, integration, m1

## 5) **Issue Title:** [M1] App config: dev/prod profiles & secrets
**Body:**
### Summary
Add profiles and env var wiring.
### Tasks
- application-dev.yml / application-prod.yml.
- Read STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET from env; fail fast if missing.
### Acceptance Criteria
- App boots in dev with sample `.env`.
### Dependencies
None
### Labels
infra, security, m1

## 6) **Issue Title:** [M1] Checkout API: POST /api/checkout/session
**Body:**
### Summary
Create hosted checkout session; support idempotency.
### Tasks
- Endpoint accepts product/price and customerId.
- Returns URL from provider.
### Acceptance Criteria
- Returns 200 with URL; idempotency key is honored.
### Dependencies
[M1] Stripe adapter for PaymentGateway
### Labels
backend, api, m1

## 7) **Issue Title:** [M1] Customer Portal endpoint: GET /api/portal
**Body:**
### Summary
Return Stripe Customer Portal URL for current customer.
### Tasks
- Endpoint returns portal URL.
### Acceptance Criteria
- Opening URL shows subscriptions/payment methods in test mode.
### Dependencies
[M1] Stripe adapter for PaymentGateway
### Labels
backend, api, m1

## 8) **Issue Title:** [M1] Webhook endpoint w/ signature verify
**Body:**
### Summary
Process Stripe webhooks with signature verification and idempotency.
### Tasks
- POST /api/webhooks/stripe; verify signature.
- Persist raw payload to webhook_events; skip if already processed.
### Acceptance Criteria
- Test delivery works; duplicate events are ignored safely.
### Dependencies
[M1] Stripe adapter for PaymentGateway
### Labels
backend, security, integration, m1

## 9) **Issue Title:** [M1] Invoice sync from webhooks
**Body:**
### Summary
Mirror Stripe invoices into local invoices/invoice_items.
### Tasks
- On invoice.* events, upsert local invoice and items.
### Acceptance Criteria
- Totals match provider; invoice can be fetched locally.
### Dependencies
[M1] Webhook endpoint w/ signature verify
### Labels
backend, m1

## 10) **Issue Title:** [M1] Invoices API (read-only)
**Body:**
### Summary
Endpoints to list and fetch invoices.
### Tasks
- GET /api/invoices?customerId=...
- GET /api/invoices/{id}
### Acceptance Criteria
- Returns local invoices; includes provider PDF URL if present.
### Dependencies
[M1] Invoice sync from webhooks
### Labels
backend, api, m1

## 11) **Issue Title:** [M1] Email invoices (Postmark/SendGrid)
**Body:**
### Summary
Send finalized invoice emails.
### Tasks
- Choose provider; env-configure API key.
- Simple HTML template with invoice link.
### Acceptance Criteria
- Email sends in dev/test; failures are logged.
### Dependencies
[M1] Invoices API (read-only)
### Labels
backend, integration, m1

## 12) **Issue Title:** [M1] Minimal React billing UI
**Body:**
### Summary
Pricing page, checkout redirect, invoices list, subscription status.
### Tasks
- Buttons call checkout/portal endpoints.
- Invoices table calls invoices API.
### Acceptance Criteria
- Happy-path demo works end-to-end in dev.
### Dependencies
[M1] Checkout API, [M1] Customer Portal endpoint, [M1] Invoices API
### Labels
frontend, m1

## 13) **Issue Title:** [M1] Refunds API
**Body:**
### Summary
Issue refunds via provider.
### Tasks
- POST /api/refunds {paymentId, amount}
- Persist refund record.
### Acceptance Criteria
- Refund appears in provider dashboard and local DB.
### Dependencies
[M1] Stripe adapter for PaymentGateway
### Labels
backend, api, m1

## 14) **Issue Title:** [M1] Dunning skeleton (scheduler)
**Body:**
### Summary
Scheduled job that finds open/overdue invoices and logs actions.
### Tasks
- Add scheduled task (cron); feature flag to enable.
### Acceptance Criteria
- Job runs; logs candidate invoices (no emails yet).
### Dependencies
[M1] Invoice sync from webhooks
### Labels
backend, scheduling, m1

## 15) **Issue Title:** [M1] Security basics
**Body:**
### Summary
Minimize PCI scope and add basic protection.
### Tasks
- No PAN storage; PII minimization (token/brand/last4).
- Rate limit public endpoints and webhooks.
### Acceptance Criteria
- Config present; burst requests get 429.
### Dependencies
[M1] Checkout API, [M1] Webhook endpoint
### Labels
security, m1

## 16) **Issue Title:** [M1] Observability for billing
**Body:**
### Summary
Add structured logs and Micrometer counters.
### Tasks
- Counters: payments_created, payments_failed, webhooks_processed.
### Acceptance Criteria
- Metrics visible on /actuator or Prometheus scrape.
### Dependencies
None
### Labels
infra, observability, m1

## 17) **Issue Title:** [M1] E2E tests (Stripe test mode)
**Body:**
### Summary
End-to-end tests for checkout, subscription, and webhook processing.
### Tasks
- Use Stripe CLI to send test webhooks locally/CI.
- Assert DB records created.
### Acceptance Criteria
- Tests pass in CI.
### Dependencies
[M1] Checkout API, [M1] Webhook endpoint, [M1] Invoice sync
### Labels
testing, ci, m1
