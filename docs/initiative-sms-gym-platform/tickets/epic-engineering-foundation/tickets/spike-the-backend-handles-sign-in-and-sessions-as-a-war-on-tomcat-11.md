---
id: 1
type: spike
title: "The backend handles sign-in and sessions as a WAR on Tomcat 11 behind Nginx"
parent: epic-engineering-foundation
covers: [R3]
after: []
refined: true
hitl: false
risk: medium
---

# The backend handles sign-in and sessions as a WAR on Tomcat 11 behind Nginx

## Description

Can the backend (`core.war` on an external Tomcat 11) own staff sign-in and sessions on Spring Boot 4.2 / Spring Security 7.2, fast enough for every zone page request? For now there is no separate identity provider and no shared cache (ADR-023). The `identity-access` module signs a staff user in with a username and a password hashed in PostgreSQL, keeps the session in PostgreSQL with Spring Session JDBC, issues CSRF tokens, logs out, and answers Nginx `auth_request` on `/auth/session`. Nginx serves plain HTTP on 127.0.0.1 only and proxies straight to the backend (ADR-021). Story 5 (staff sign-in across two zones) waits on the answer. The answer goes in ADR-023 Notes (S-5).

## Approach

1. Check that Spring Security 7.2 form sign-in with an Argon2id password hash and Spring Session JDBC are GA and supported on Boot 4.2, and note any known issue running as a WAR on an external Tomcat 11.
2. Build a throwaway backend sample packaged as a WAR, using the local PostgreSQL 18 as the only supporting service:
   - staff sign-in with username and password behind one replaceable sign-in interface, so an identity provider can be plugged in later (ADR-023);
   - passwords stored only as Argon2id hashes, a password policy, and lockout after repeated failures, with the failure count kept in PostgreSQL;
   - a session in PostgreSQL with a cookie that is HttpOnly and SameSite=Lax, with no Secure flag;
   - a CSRF double-submit token, an idle timeout, a sample `/api` endpoint, and the `/auth/session` endpoint that returns `204` with a signed `X-User-Context` (60 s, audience zones) or `401`.
3. Deploy the WAR to the local Tomcat 11.0.27 (C:\Users\user\apache-tomcat-11.0.27) as its only application, with the virtual-thread executor, the default apps removed, and the AJP connector and shutdown port off (architecture §11.2, Tomcat standards).
4. Route through the local Nginx 1.30.5 (C:\Users\user\nginx-1.30.5) on plain HTTP, listening on 127.0.0.1 only: `/api` and `/auth` to the backend, and a test page path that Nginx checks with `auth_request` before passing it on with the returned `X-User-Context`. Nginx strips any incoming `X-User-Context`.
5. Run the cases that matter for story 5:
   - sign-in with a right and a wrong password, and lockout after repeated failures;
   - session stored in PostgreSQL, and still valid after a Tomcat restart;
   - `auth_request` with and without a session;
   - an `/api` call authenticated by the cookie;
   - CSRF rejection and acceptance;
   - idle timeout and logout;
   - no plain-text password in the database, the logs or any response;
   - a connection to Nginx from another address than 127.0.0.1 refused.
   Measure the `auth_request` round trip.
6. If a Boot 4.2 incompatibility appears, repeat steps 2–5 on Boot 4.1 (the fallback).
7. Record the result in ADR-023 Notes. The tech lead signs off.

Time box: 2 days (readiness §3, S-5).
Good enough: sign-in, lockout, session, CSRF and logout work as a WAR on Tomcat 11 behind Nginx, the session survives a Tomcat restart, and the `auth_request` round trip is under 20 ms at p95 — or the Boot 4.1 fallback is shown to work with the same cases.

## Acceptance Criteria

1. **The library lines are checked against Boot 4.2 / Security 7.2 and the Boot 4.1 fallback: form sign-in, Argon2id password hashing, Spring Session JDBC, WAR deployment on Tomcat 11**
   Verify: a comparison (library, version, GA or not, supported Boot line, known issues) in ADR-023 Notes.
2. **The sample runs as a WAR on the local Tomcat 11.0.27 and shows sign-in, lockout, a session in PostgreSQL, CSRF protection, idle timeout and logout, with only PostgreSQL 18 as a supporting service**
   Verify: the sample runs from a link in ADR-023 Notes; the notes list each case from Approach step 5 as passed or failed.
3. **Passwords are never stored or written in plain text**
   Verify: ADR-023 Notes show the stored password column holding only Argon2id hashes, and a search of the backend, Tomcat and Nginx logs and of the responses for the test passwords finding nothing.
4. **The session lives in PostgreSQL and survives a Tomcat restart**
   Verify: ADR-023 Notes show a signed-in session row in PostgreSQL, a Tomcat restart, and the same cookie still passing `auth_request` afterwards.
5. **The sample runs on a hardened Tomcat: one application, virtual-thread executor, no manager, host-manager, examples, docs or ROOT apps, AJP and the shutdown port off**
   Verify: the Tomcat settings used are listed in ADR-023 Notes, so stories 3, 5 and 6 reuse them.
6. **The local Nginx 1.30.5 listens on 127.0.0.1 only, checks the session with `auth_request` and forwards only the backend's `X-User-Context`**
   Verify: ADR-023 Notes show a connection from another address refused, a request with a session passing with the signed header, a request without one sent to `/auth/login`, an incoming `X-User-Context` being stripped, and the measured round trip (p95 under 20 ms).
7. **The answer is recorded with its consequences: Boot 4.2 confirmed, or the Boot 4.1 fallback and its support end (Jul 2027)**
   Verify: ADR-023 Notes; story 5 uses the versions named there.
8. **The tech lead has accepted the result**
   Verify: name and date in ADR-023 Notes.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R3
- architecture — docs/adr/ADR-023-no-keycloak-no-tls-for-now.md, Decision 1–3 and Consequences
- architecture — docs/adr/ADR-021-backend-hosted-session-no-gateway.md, Decision 1 and Consequences (no gateway, `auth_request`, `X-User-Context`)
- architecture — docs/adr/ADR-022-local-pc-deployment-for-now.md, Decision (local Tomcat and Nginx)
- architecture — docs/architecture.md, §7.1 (routing across zones), §11.1 (local environment), §11.2 (Tomcat and Nginx standards)
- architecture — docs/implementation-readiness.md, §3 (S-5 row)
- architecture — docs/research/technical-research.md, §1 and §1.2 (Boot 4.2 pins)

## Notes

- Open question: where does the running sample live so story 5 can reuse it — a branch, or the start of the `identity-access` web-session layer?
- Open question: does `/auth/session` sign `X-User-Context` on every `auth_request`, or reuse a signed context per session for its 60 s lifetime? The round-trip budget may decide this.
- Open question: the sources set no lockout threshold, lock duration or password policy for staff passwords (PRD §6.2 covers OTP only). The spike uses placeholder values; identity story 2.2 settles them.
- Open question: with the session in PostgreSQL, a session lookup on every `auth_request` hits the database. Does the p95 budget still hold, or does the backend need a short in-process cache?
