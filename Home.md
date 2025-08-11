# Billing & Payments Add-On (Spring Boot Mini-CRM)

## Goal
Add realistic billing & payments so the mini-CRM demos like a fintech-ready app:
- Products, prices, checkout, invoices, subscriptions
- Webhooks, refunds, dunning, taxes (extensible)
- Minimal PCI scope via hosted checkout/portal

## Modules
- **Catalog**: Products, Prices (one-time & recurring), Plans, Coupons
- **Checkout & Payments**: Hosted checkout, saved payment methods, idempotency
- **Invoices**: Draft/finalized/sent/paid/void; PDF link; email delivery
- **Subscriptions**: Create/cancel/pause/resume; proration; trials
- **Usage (optional)**: Usage records → nightly rating → invoice items
- **Tax**: US/EU VAT/GST via provider; inclusive/exclusive support
- **Refunds & Disputes**: Partial/full refunds; dispute tracking
- **Accounting Sync (optional)**: Push to QuickBooks/Xero
- **Analytics (optional)**: MRR/ARR, churn, invoice aging
- **Compliance**: Webhook signature verify, PII minimization, audit log

## Providers (adapters)
- **Primary**: Stripe (Payments, Billing, Tax, Customer Portal)
- **Alternatives**: Braintree/PayPal, Adyen, GoCardless/Dwolla (ACH), Avalara/TaxJar (tax), QuickBooks/Xero (accounting)

## Architecture (ports & adapters)
- Ports: `PaymentGateway`, `TaxService`, `AccountingSync`, `FraudService`
- Services: `CheckoutService`, `BillingService`, `WebhookHandlerService`, `DunningService`, `UsageRatingService`
- Infra: Spring Data JPA, Flyway/Liquibase, Spring Scheduler/Quartz, Resilience4j

## API (initial)
- `POST /api/checkout/session` → hosted checkout URL
- `GET  /api/portal` → customer portal URL
- `GET  /api/invoices?customerId=...`
- `GET  /api/invoices/{id}`
- `POST /api/refunds` { paymentId, amount }
- `POST /api/subscriptions` (create)
- `POST /api/subscriptions/{id}/{cancel|pause|resume}`
- `POST /api/usage` (optional; record usage)
- `POST /api/webhooks/stripe` (verify signature, idempotent)

## Minimal schema (tables)
`products`, `prices`, `customers`,  
`subscriptions`, `invoices`, `invoice_items`,  
`payments`, `refunds`, `disputes` (optional),  
`usage_records` (optional),  
`webhook_events`, `idempotency_keys`.

## Config & secrets
- `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`
- Optional: `STRIPE_TAX_ENABLED=true`
- Profiles: `application-dev.yml` and `application-prod.yml`
- Fail fast if missing

## Webhooks (handle & persist)
- `invoice.*`, `payment_intent.*`, `customer.subscription.*`, `charge.dispute.*`
- Store raw payload + event id; verify signatures; process asynchronously

## Security/Compliance
- Hosted checkout/portal only (no card data stored)
- PII minimization (token + brand + last4)
- Rate limiting on public endpoints & webhooks
- Structured audit trail (who/what/when)

## Local dev tips
- Stripe test mode + Stripe CLI for webhook forwarding
- Use idempotency keys on POST endpoints
- Seed demo products/prices via `demo` profile

## Demo flow
1) Create product/price → 2) Start checkout → 3) Pay with Stripe test card  
4) Webhook finalizes invoice → 5) Email invoice link → 6) Manage sub via portal
