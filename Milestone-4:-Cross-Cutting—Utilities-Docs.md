# Cross-Cutting Utilities & Docs

## 1) **Issue Title:** Idempotency middleware
**Body:**
### Summary
Honor Idempotency-Key for POST endpoints and replay stored responses.
### Tasks
- Apply to checkout, subscription create, refunds.
### Acceptance Criteria
- Duplicate requests return the original response without side effects.

## 2) **Issue Title:** Rate limiting
**Body:**
### Summary
Protect public endpoints and webhook endpoint.
### Tasks
- Configure rate limits and Retry-After.
### Acceptance Criteria
- Limits enforced in dev; logged with correlation ids.

## 3) **Issue Title:** OpenAPI/Swagger docs
**Body:**
### Summary
Generate API docs for billing endpoints.
### Tasks
- Add springdoc-openapi; expose docs in dev.
### Acceptance Criteria
- All endpoints documented with request/response models.

## 4) **Issue Title:** Secrets & ops docs
**Body:**
### Summary
Document environment variables and rotation steps.
### Tasks
- Add README section and `.env.example` (no secrets).
### Acceptance Criteria
- New dev can boot the app following the doc.

## 5) **Issue Title:** Demo data seeder
**Body:**
### Summary
Seed products, prices, and a sample customer under a demo profile.
### Tasks
- Idempotent seeder runs on startup for `demo` profile.
### Acceptance Criteria
- Demo flow works immediately after boot.
