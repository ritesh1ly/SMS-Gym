---
id: 1
type: spike
title: "Keycloak Organizations hold 1,000 tenants and 100k users"
parent: epic-identity-rbac-audit
covers: [R6]
after: ['1.5', '1.6']
refined: true
hitl: false
risk: high
---

# Keycloak Organizations hold 1,000 tenants and 100k users

## Description

Question: can one Keycloak realm with one Organization per tenant hold 1,000 tenants and 100k users, keep staff login p95 under 1 s, and put the tenant id in every token as the organisation claim? ADR-007 depends on this and it is still unproven (spike S-2 part 1).

Who waits: stories 2.2 to 2.6 of this epic take the tenant from the token, and epic-members-consent builds the member mobile-OTP authenticator on the same realm. If the spike fails, they switch to the readiness §3 fallback.

## Approach

1. Use the dev environment from 1.6 and the gateway login from 1.5. Set up the realm layout from ADR-007: realm `platform` for vendor staff, realm `tenants` with one Organization per tenant.
2. Seed 1,000 Organizations and 100k users spread across them, including a few large tenants. Members log in with a stub OTP authenticator that always accepts a fixed code. The real OTP authenticator is not part of this spike.
3. Run a login load test through the gateway for staff (password + MFA) and members (stub OTP). Record login p95 and the error rate.
4. Decode tokens for users of several tenants. Confirm the organisation claim equals the tenant id, and that a user of one Organization never gets another tenant's id.
5. Record what you observe about realm start-up time and admin console response at this size. These are notes, not pass criteria.
6. Time box: 1 week (readiness §3). Good enough: the pass criteria below are met or clearly missed, with numbers.
7. Sign-off: the tech lead and the product owner, the deciders named in ADR-007.

## Acceptance Criteria

1. **The realm holds the target load** (R6)
   Verify: the load-test report shows 1,000 Organizations and 100k users seeded, and login p95 < 1 s for both staff and stub-OTP member logins. The report is linked from ADR-007 Notes.
2. **The token carries the tenant id** (R6)
   Verify: decoded sample tokens from at least three tenants show the organisation claim equal to each tenant id, with no other tenant's id present. Recorded in ADR-007 Notes.
3. **A miss triggers the fallback** (R6)
   Verify: if p95 ≥ 1 s or the claim is missing, ADR-007 Notes name the chosen fallback from readiness §3 (realm per tenant for large tenants only, or member OTP login handled by the gateway with token exchange) and the stories that must change.
4. **The answer is recorded where the waiting tickets find it** (R6)
   Verify: ADR-007 has a Notes section with the result, the date and the load-test numbers; the epic Notes link to it.
5. **The deciders accept it**
   Verify: the tech lead and the product owner are named with the date of acceptance in ADR-007 Notes.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-identity-rbac-audit/epic-identity-rbac-audit.md, Requirements R6
- architecture — docs/adr/ADR-007-keycloak.md, Decision and Consequences (SPIKE S-2)
- architecture — docs/implementation-readiness.md, §3 Technical spikes (S-2)
- architecture — docs/architecture.md, §7.2 BFF, session and auth across zones
- prd — docs/prd.md, §4.3 FR-040, FR-041, FR-050; §5.1 NFR-006; §5.3 NFR-024

## Notes

- Open question: the sources give no login load profile (logins per second, share of staff vs members). Agree one with the tech lead before the run.
- Assumption: login p95 is measured end to end through the gateway, not at Keycloak alone.
- Extra check: repeat the token-claim check after a Keycloak restart, to show the claim does not depend on warm caches.
