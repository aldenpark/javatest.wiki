# Cross-Cutting — Utilities & Docs

## 1) **Issue Title:** [X] Idempotency middleware for POSTs
**Body:**
### Summary
Aspect/filter to honor Idempotency-Key and replay stored responses.
### Tasks
- Apply to checkout, subscription create, refunds.
### Acceptance Criteria
- Duplicate POST returns same response without side effects.
### Dependencies
None
### Labels
backend, reliability, x

## 2) **Issue Title:** [X] Rate limiting for public APIs & webhooks
**Body:**
### Summary
Protect public endpoints and webhook endpoint with 429 on bursts.
### Tasks
- Configure rate limits; add Retry-After.
### Acceptance Criteria
- Limits enforceable in dev; logged.
### Dependencies
None
### Labels
security, x

## 3) **Issue Title:** [X] OpenAPI/Swagger for billing endpoints
**Body:**
### Summary
Generate docs for new REST endpoints.
### Tasks
- Add springdoc-openapi; expose /swagger in dev.
### Acceptance Criteria
- Endpoints visible with request/response models.
### Dependencies
After M1 endpoints exist
### Labels
docs, backend, x

## 4) **Issue Title:** [X] Secrets & ops docs
**Body:**
### Summary
Document env vars and rotation steps.
### Tasks
- README section; add .env.example (no secrets).
### Acceptance Criteria
- New dev can boot app with sample env.
### Dependencies
None
### Labels
docs, security, x

## 5) **Issue Title:** [X] Demo data seeder
**Body:**
### Summary
Seed products, prices, and a sample customer under `demo` profile.
### Tasks
- Idempotent seeder runs on startup for demo profile.
### Acceptance Criteria
- Demo flow works immediately after boot.
### Dependencies
[M1] JPA entities & repositories
### Labels
tooling, x
