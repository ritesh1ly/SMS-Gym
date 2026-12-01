---
id: 1
type: spike
title: "The backend handles OIDC login and sessions as a WAR on Tomcat 11 behind Nginx"
parent: epic-engineering-foundation
covers: [R3]
after: []
refined: true
hitl: false
risk: medium
---

# The backend handles OIDC login and sessions as a WAR on Tomcat 11 behind Nginx

## Description

Can the backend (`core.war` on an external Tomcat 11) be its own BFF — OIDC login with Keycloak, a session in Valkey, CSRF, logout and a session endpoint for Nginx `auth_request` — on Spring Boot 4.2 / Spring Security 7.2, fast enough for every zone page request? ADR-021 removed the separate gateway: Nginx reverse-proxies the browser and the zones straight to the backend, and login and sessions live in the `identity-access` module (spike S-5 as rewritten by ADR-021). Story 5 (staff sign-in across two zones) waits on the answer. The answer goes in ADR-021 Notes.

## Approach

1. Check that Spring Security 7.2 OAuth2 login and Spring Session with Valkey are GA and supported on Boot 4.2, and note any known issue running as a WAR on an external Tomcat 11.
2. Build a throwaway backend sample packaged as a WAR: OAuth2 login with authorisation code + PKCE against a locally installed Keycloak 26.8, Spring Session in a locally installed Valkey 9, a `__Host-sid` cookie, a CSRF double-submit token, idle timeout, a sample `/api` endpoint, and the `/auth/session` endpoint that returns `204` with a signed `X-User-Context` (60 s, audience zones) or `401`. Every service is installed natively.
3. Deploy the WAR to the local Tomcat 11.0.27 (C:\Users\user\apache-tomcat-11.0.27) as its only application, with the virtual-thread executor, the default apps removed, and the AJP connector and shutdown port off (architecture §11.2, Tomcat standards).
4. Route through the local Nginx 1.30.5 (C:\Users\user\nginx-1.30.5): `/api` and `/auth` to the backend, and a test page path that Nginx checks with `auth_request` before passing it on with the returned `X-User-Context`. Nginx strips any incoming `X-User-Context`.
5. Run the cases that matter for story 5: login, session in Valkey, `auth_request` with and without a session, an `/api` call authenticated by the cookie, CSRF rejection and acceptance, refresh after access-token expiry, logout (RP-initiated and back-channel). Measure the `auth_request` round trip.
6. If a Boot 4.2 incompatibility appears, repeat steps 2–5 on Boot 4.1 (the fallback).
7. Record the result in ADR-021 Notes. The tech lead signs off.

Time box: 2 days (readiness §3, S-5).
Good enough: login, session, CSRF and logout work as a WAR on Tomcat 11 behind Nginx, and the `auth_request` round trip is under 20 ms at p95 — or the Boot 4.1 fallback is shown to work with the same cases.

## Acceptance Criteria

1. **The library lines are checked against Boot 4.2 / Security 7.2 and the Boot 4.1 fallback: OAuth2 login, Spring Session with Valkey, WAR deployment on Tomcat 11**
   Verify: a comparison (library, version, GA or not, supported Boot line, known issues) in ADR-021 Notes.
2. **The sample runs as a WAR on the local Tomcat 11.0.27 and shows OIDC login with PKCE, a session in Valkey, CSRF protection and logout against the local Keycloak 26.8**
   Verify: the sample runs from a link in ADR-021 Notes; the notes list each case from Approach step 5 as passed or failed.
3. **The sample runs on a hardened Tomcat: one application, virtual-thread executor, no manager, host-manager, examples, docs or ROOT apps, AJP and the shutdown port off**
   Verify: the Tomcat settings used are listed in ADR-021 Notes, so stories 3, 5 and 6 reuse them.
4. **The local Nginx 1.30.5 checks the session with `auth_request` and forwards only the backend's `X-User-Context`**
   Verify: ADR-021 Notes show a request with a session passing with the signed header, a request without one sent to `/auth/login`, an incoming `X-User-Context` being stripped, and the measured round trip (p95 under 20 ms).
5. **The answer is recorded with its consequences: Boot 4.2 confirmed, or the Boot 4.1 fallback and its support end (Jul 2027)**
   Verify: ADR-021 Notes; story 5 uses the versions named there.
6. **The tech lead has accepted the result**
   Verify: name and date in ADR-021 Notes.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R3
- architecture — docs/adr/ADR-021-backend-hosted-session-no-gateway.md, Decision 1–5 and Consequences (S-5)
- architecture — docs/adr/ADR-020-tomcat-nginx-vm-deployment.md, Decision 1, 3 and 10 (Tomcat, Nginx, native installs)
- architecture — docs/architecture.md, §7.1 (routing across zones), §11.1 (local environment), §11.2 (Tomcat and Nginx standards)
- architecture — docs/implementation-readiness.md, §3 (S-5 row), §5 (DEV-1)
- architecture — docs/research/technical-research.md, §1 and §1.2 (Boot 4.2 pins)
- architecture — docs/adr/ADR-015-valkey.md (session store)

## Notes

- Open question: where does the running sample live so story 5 can reuse it — a branch, or the start of the `identity-access` web-session layer?
- Open question: DEV-1 now reads "backend-hosted session instead of Auth.js" (ADR-021). Is the product owner's acknowledgement recorded before this result is accepted?
- Open question: does `/auth/session` sign `X-User-Context` on every `auth_request`, or reuse a signed context per session for its 60 s lifetime? The round-trip budget may decide this.
