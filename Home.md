javatest CRM Billing Stack

    Pricing catalog

    Products, prices (one-time + recurring), plans, coupons, proration rules, trials.

    Versioned price IDs and effective-date windows.

    Checkout & payments

    Card + ACH, Apple Pay/Google Pay, saved payment methods (vaulted tokens).

    Hosted checkout for PCI scope reduction (SAQ-A).

    Idempotency keys on all payment requests.

    Invoicing

    Draft → finalized → sent → paid/voided states; sequential invoice numbering; PDF generation; line items, taxes, discounts, credits.

    Email delivery + portal view.

    Subscriptions & dunning

    Create/cancel/pause/resume; proration; scheduled changes.

    Smart retry schedules; card updater support; dunning emails.

    Usage metering (optional but impressive)

    Event ingestion (“units”, “GB”, “requests”) → nightly rating → invoice items.

    Backfill and correction windows.

    Tax calculation

    US sales tax + EU/UK VAT + GST; inclusive/exclusive pricing; tax evidence capture.

    Accounting sync

    Push invoices, payments, customers to accounting; reconciliation status; error queue.

    Payouts & refunds

    Full/partial refunds; ACH returns; payout schedules/ledger entries.

    Disputes/chargebacks

    Webhook ingestion, case tracking, evidence upload checklist.

    Revenue analytics

    MRR/ARR, net/gross revenue, churn (logo & revenue), LTV, invoice aging, DSO.

    Dashboard with drill-downs.

    General ledger (lite)

    Double-entry ledger for money movement: cash, A/R, discounts, tax, refunds, fees, payouts.

    Journal entries per transaction for auditability.

    Compliance & audit

    Event log (who/what/when), data retention policies, PII minimization (store last4 + token), SCA/3DS flows, rate limits, alerting.

Third-party APIs to integrate (pick 1 set for MVP; keep others as adapters)

Payments / Billing (one-stop, fastest to demo):

    Stripe: Payments, Billing (subs & invoicing), Checkout, Customer Portal, Tax, Financial Connections (bank link/ACH), Radar (fraud), Terminal (in-person). Excellent Java SDK.

    Alternatives: Braintree (PayPal/Venmo + vault + subs), Adyen (global, enterprise, PSD2/SCA strong), Square (online + in-person), Paddle/Lemon Squeezy (SaaS + global tax handled for you).

Bank/ACH & treasury:

    Plaid (Auth, Identity, Balance) or Stripe Financial Connections for ACH.

    Dwolla or GoCardless for ACH debit at scale.

    Modern Treasury for payment ops + ledger if you want bank-rails orchestration.

Tax:

    Stripe Tax (fastest with Stripe stack), TaxJar, or Avalara (enterprise, edge cases).

Accounting:

    QuickBooks Online or Xero sync (customers, invoices, payments).

    NetSuite later if you want “enterprise demo.”

Fraud/KYC (optional but compelling):

    Stripe Radar, Sift, Signifyd (fraud).

    Persona, Trulioo, Stripe Identity (KYC/IDV) if you model marketplaces.

Docs & comms:

    Postmark/SendGrid (emailing invoices/dunning).

    Lob/USPS (snail-mail invoices, optional).

Spring Boot architecture sketch

    Domain entities: Customer, PaymentMethod, Product, Price, Plan, Subscription, UsageRecord, Invoice, InvoiceItem, CreditNote, Payment, Refund, Payout, Dispute, TaxRate, JournalEntry, LedgerAccount, WebhookEvent.

    Ports/Adapters: PaymentGateway (Stripe/Braintree impls), TaxService (Avalara/TaxJar/StripeTax), AccountingSync (QBO/Xero), FraudService.

    Services: BillingService (subs/invoices), CheckoutService, DunningService, UsageRatingService, LedgerService, WebhookHandlerService.

    Controllers: CheckoutController, BillingController, WebhookController (verify signatures), PortalController.

    Infra: Spring Events for domain events; Flyway/Liquibase for schema; Resilience4j for retries; Quartz/Spring Scheduling for retries & billing runs.

Data model (minimal but realistic)

    products(id, name, active)

    prices(id, product_id, type[one_time|recurring], billing_period, amount, currency, tax_behavior, effective_from, effective_to)

    customers(id, email, name, default_payment_method_token)

    subscriptions(id, customer_id, status, start, current_period_start, current_period_end, cancel_at, proration_behavior)

    usage_records(id, subscription_id, metric, quantity, recorded_at)

    invoices(id, customer_id, status[draft|open|paid|void], due_date, currency, subtotal, tax, total, pdf_url)

    invoice_items(id, invoice_id, price_id, description, quantity, unit_amount, tax_rate_id)

    payments(id, invoice_id, gateway, gateway_charge_id, amount, status, method, created_at)

    refunds(id, payment_id, amount, status)

    disputes(id, gateway_dispute_id, payment_id, reason, status)

    ledger_accounts(id, name, type) and journal_entries(id, account_id, debit, credit, ref_type, ref_id, occurred_at)

Endpoints to demo

    POST /api/catalog/products|prices (admin)

    POST /api/checkout/session → returns hosted checkout URL (Stripe Checkout)

    POST /api/subscriptions (create, with trial/proration options)

    GET /api/invoices?customerId=… + GET /api/invoices/{id}/pdf

    POST /api/webhooks/stripe (verify signature; upsert Payment/Invoice/Dispute; emit domain events)

    POST /api/usage (ingest usage for metered pricing)

    POST /api/refunds

    POST /api/accounting/sync (or scheduled)

MVP path (fastest to impressive)

Phase 1 (Weekend):

    Stripe Checkout + Billing + Tax; Customer Portal; Card + ACH via Financial Connections.

    Invoices + PDFs + email sending.

    Webhooks wired for invoice.*, payment_intent.*, customer.subscription.*, charge.dispute.*.

    Basic revenue dashboard (MRR, invoices aging).

Phase 2:

    Dunning (smart retries), coupons/trials, proration, card updater.

    Usage metering + rated invoice items.

    QuickBooks Online sync (customers, invoices, payments).

Phase 3:

    Lite double-entry ledger + payout modeling.

    Dispute evidence workflow; alerting (Slack/webhooks).

    Multi-currency & cross-border tax edge cases.

Phase 4 (optional showcase tracks):

    Marketplace split-payments: Stripe Connect/Adyen MarketPay with KYC.

    In-person: Stripe Terminal or Square for card-present demo.

    Enterprise: Adyen adapter + Avalara + NetSuite connector.

Implementation notes (practical)

    Use Stripe Java SDK first; wrap in PaymentGateway so you can swap providers.

    Keep PCI scope minimal: hosted checkout or hosted fields; never store raw PAN/ACH—only tokens/last4/brand.

    Webhooks: verify signatures, idempotent processing, persist raw payloads, enqueue for async handlers.

    Retries & dunning: store next-attempt timestamps; backoff schedule; notify via email.

    PDF invoices: OpenPDF/Flying-Saucer or render via HTML → PDF.

    Metrics: materialized views for MRR/ARR/churn; nightly job to snapshot cohorts.

    Testing: end-to-end flows in Stripe test mode; simulate disputes & ACH returns; use ngrok or Spring Cloud Gateway locally.