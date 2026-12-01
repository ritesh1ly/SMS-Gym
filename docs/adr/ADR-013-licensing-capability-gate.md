# ADR-013: Licensing and the three-gate capability check

| Item | Detail |
|---|---|
| Status | Accepted – product owner, 1 Dec 2026 ("I approve PRD v0.1, UX v0.1 and DEV-1 to DEV-3") |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | PO-DIR-01; FR-001–015; NFR-064; architecture §6.8 |

## Context
The product is sold per location by product line and add-on. A capability is available only when it is licensed, enabled and configured. Paid members and safety must never be blocked by licence state.

## Decision
- A `licensing` module owns the product catalogue (items → capabilities), contracts, per-location licences with state machine, enablement and usage metering.
- `CapabilityGate.check(tenant, location, capability)` is enforced:
  - in APIs, through `@RequiresCapability`, with an ArchUnit rule that every line controller method is annotated or explicitly exempt;
  - in scheduled jobs and event listeners, through the same API;
  - in the UI, through the navigation manifest (cosmetic);
  - at the edge, through zone capability flags in the snapshot.
- Configured-ness is answered by `ConfigurationProbe` implementations in the owning modules.
- Never-block exemptions (`@CapabilityExempt(SAFETY | PAID_ENTRY | PAYMENTS)`) are declared at endpoints and reviewed in code review.
- Caching: Caffeine 60 s + Valkey 5 min, evicted by events (≤ 5 min freshness).

## Alternatives considered
- **Feature flags only (Unleash):** flags are for rollout, not commercial entitlements with audit, tiers and states.
- **Gateway-only enforcement:** misses jobs, events and edge decisions.

## Consequences
- Every story's Definition of Done includes a capability test (licensed / not licensed / not configured).
- Licence invoicing remains external in MVP (LQ-7); the module exports usage.
