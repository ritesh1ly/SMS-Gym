---
id: 1
type: spike
title: "Spring Cloud Gateway works on Spring Boot 4.2"
parent: epic-engineering-foundation
covers: [R3]
after: []
refined: true
hitl: false
risk: medium
---

# Spring Cloud Gateway works on Spring Boot 4.2

## Description

Which Spring Cloud Gateway release supports Spring Boot 4.2 and Spring Security 7.2, and does it give a working OIDC login and token relay against Keycloak? ADR-006 chose a Spring Cloud Gateway BFF, but no compatible release was confirmed when the architecture was written (spike S-5). Story 5 (staff sign-in across two zones) and the acceptance of ADR-006 wait on the answer.

## Approach

1. List the Spring Cloud release trains and their supported Spring Boot and Spring Security lines. Note which one is GA for Boot 4.2 / Security 7.2.
2. Build a throwaway gateway sample on that release: OAuth2 client with authorisation code + PKCE against a local Keycloak 26.8, Spring Session in Valkey 9, and a `TokenRelay` route to a small resource server.
3. Run the cases that matter for story 5: login, `__Host-sid` session cookie, token relay to the resource server, refresh after access-token expiry, and logout.
4. If no GA release supports Boot 4.2, repeat steps 2–3 on Boot 4.1 as a separate deployable (the readiness §3 fallback).
5. Record the result in ADR-006 Notes. The tech lead signs off.

Time box: 2 days (readiness §3, S-5).
Good enough: the readiness pass criteria hold — a GA release, compatible with Boot 4.2 / Security 7.2 — or the Boot 4.1 fallback is shown to work with the same cases.

## Acceptance Criteria

1. **The candidate releases are compared against Boot 4.2 / Security 7.2 and the Boot 4.1 fallback**
   Verify: a comparison (release, GA or not, supported Boot and Security lines, support end date) in ADR-006 Notes.
2. **The sample shows OIDC login with PKCE and token relay to a resource server against a local Keycloak 26.8**
   Verify: the sample runs from a link in ADR-006 Notes; the notes list each case from Approach step 3 as passed or failed.
3. **The answer is recorded with its consequences: the pinned gateway version, or the Boot 4.1 fallback and its support end (Jul 2027)**
   Verify: ADR-006 Notes; story 5 uses the pin named there.
4. **The tech lead has accepted the result**
   Verify: name and date in ADR-006 Notes.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R3
- architecture — docs/adr/ADR-006-bff-auth.md, Decision and Consequences (S-5)
- architecture — docs/architecture.md, §4.1 (version baseline), §7.2 (BFF, session and auth)
- architecture — docs/implementation-readiness.md, §3 (S-5 row), §5 (DEV-1)
- architecture — docs/research/technical-research.md, §1 and §1.2 (Boot 4.2 / Security 7.2 pins)
- architecture — docs/adr/ADR-015-valkey.md (session store)

## Notes

- Open question: where does the running sample live so story 5 can reuse it — a branch, or a folder that story 5 replaces?
- Open question: ADR-006 is a build-prompt deviation (readiness §5, DEV-1). Is the product owner's acknowledgement recorded before this result is accepted?
