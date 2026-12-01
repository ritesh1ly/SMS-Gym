# ADR-012: REST /api/v1, OpenAPI 3.1 contract-first, RFC 9457 errors

| Item | Detail |
|---|---|
| Status | Proposed |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | Build prompt Part A/H; NFR-073 |

## Context
11 front-end zones, a PWA, the edge gateway and (Phase 1.5) an open API all consume the backend. Contracts must be explicit and generated, not hand-written.

## Decision
- OpenAPI 3.1 YAML per module in `backend/libs/contracts` is the **source of truth**. Server interfaces are generated (openapi-generator, Spring, interface-only); the TypeScript client is generated (openapi-typescript + openapi-fetch). springdoc runs only in a CI test that diffs the runtime spec against the contract.
- URI versioning `/api/v1/...`; additive changes within v1; breaking changes → `/api/v2` for the affected resources, with v1 kept ≥ 6 months for external API clients.
- Errors: RFC 9457 `application/problem+json` with a stable `type` URI, `title`, `status`, `detail`, `instance`, `code`, `errors[]` (field, code, message key for i18n).
- Conventions: cursor pagination (`?cursor=&limit=`), ETag + `If-Match` for updates (optimistic locking via `version`), `Idempotency-Key` on creating POSTs, ISO-8601 dates, money as `{amountPaise, currency}`.
- Edge-sync API is a separate contract (`/edge/v1`) with N-1 compatibility.

## Consequences
- Contract changes are reviewed in PRs like code; consumer contract tests (Pact or Spring Cloud Contract) run in CI.
