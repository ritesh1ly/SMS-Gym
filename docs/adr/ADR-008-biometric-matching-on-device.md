# ADR-008: Biometric matching on-device; no templates in the cloud

| Item | Detail |
|---|---|
| Status | Proposed |
| Date | 30 Nov 2026 |
| Deciders | Architect (draft) · to be confirmed by tech lead and product owner |
| Trace | BRD 5.3 #17–18, 5.4 recommendation; NFR-022; GAP-30; research §2 |

## Context
The BRD recommends certified terminals that match on-device (fast, offline, vendor liveness). Templates are vendor-proprietary and must never be exportable. DPDP makes biometric data a high-risk asset.

## Decision
- Matching (1:N) and liveness run **on the terminal**.
- Templates are captured at an enrolment terminal and distributed **device-to-device through the edge gateway** (encrypted in transit, held only transiently in edge memory/encrypted storage). They are **not stored in the cloud database**; the cloud holds only `template_ref` metadata (member, brand, devices holding it, status).
- De-duplication (1:N) at enrolment uses the vendor engine on the enrolment terminal / edge for that brand.
- Deletion requests are distributed to every device, with acknowledgements tracked.

## Alternatives considered
- **Central server matching:** brand-neutral and enables cross-brand use, but needs a certified matcher, has higher latency (BRD allows < 2 s), weakens offline operation, and concentrates a large biometric store (breach impact).

## Consequences
- A tenant that changes brand must re-enrol members (communicated in onboarding).
- Template distribution scope follows the plan's allowed locations (FR-207).
- Member-app face check-in (Phase 2) needs a separate ADR.
