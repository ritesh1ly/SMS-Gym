# Technical Research – Versions, Known Issues and Integration Facts

| Item | Detail |
|---|---|
| Document | Technical research (BMAD Phase 1 – Analysis) |
| Date | Verified against live sources on **30 Nov 2026** |
| Status | Draft – re-check every pin before Phase 4 starts (versions move monthly) |
| Scope | Facts only. Architecture choices belong to the Architect (Phase 3). "Pin recommendation" = input to ADRs, not a decision. |

**Evidence tags:** **(V)** verified at the vendor or regulator source · **(S)** secondary source (news, law firm, BSP blog) · **UNVERIFIED** – could not confirm; listed in §6.

---

## 0. Headline findings (read first)

| # | Finding | Why it matters | Action |
|---|---|---|---|
| H-1 | **Java4Shell (CVE-2026-114938)**: critical pre-auth RCE in the HotSpot Base64 intrinsic on x86-64 with AVX-512 VBMI. It affects JDK 17.0.6+, 21, 25 and 27. Fixed in Oracle **25.0.5.1** (17 Nov 2026) (S). The dev machine runs **25.0.4.1** – affected. | Every JVM service, including Keycloak | Upgrade the dev JDK now. Pin JDK ≥ 25.0.5.1 (or the vendor equivalent). Workaround: `-XX:+UnlockDiagnosticVMOptions -XX:-UseBASE64Intrinsics` |
| H-2 | **Spring Boot 4.0 OSS support ends 31 Dec 2026.** 4.2.0 GA is from 19 Nov 2026 (V). | Starting on 4.0 means an unsupported baseline next month | Start on **Boot 4.2.x** + Framework 7.1 + Modulith 2.2 |
| H-3 | **NextAuth/Auth.js v5 never reached GA.** Auth.js is now maintenance-only under Better Auth, which Vercel acquired in Jul 2026 (V). | The build prompt names "Auth.js / OIDC" for the BFF | Architect to decide in an ADR: Spring-side BFF (OAuth2 client, session cookie) vs Better Auth OIDC (spike). Do not build on next-auth v5 beta |
| H-4 | **Next.js Nov 2026 security release fixed cross-tenant `use cache` leaks** (High) (V). | We are multi-tenant | Pin Next ≥ 16.4.5; never use a root param alone as the tenant cache key; add a tenant-isolation test for cached data |
| H-5 | **GST for gyms/spas (SAC 999723) cut to 5% without ITC from 22 Sep 2025** (V). | BRD and pricing examples assume generic GST | Tax set up per SAC per tenant (see GAP-41) |
| H-6 | **Hikvision**: India STQC rules from 1 Apr 2026 reportedly block new sales of its CCTV (S); it is also on the FCC Covered List (V). | Build prompt lists a Hikvision adapter | Optional adapter only; not an MVP default |
| H-7 | **DPDP Rules 2025** notified 13 Nov 2025. Core duties (notice, security, breach, children, retention) start about **13 May 2027** (V/S). | Likely inside our first year of live operation | Build compliance in from MVP |
| H-8 | **Redis 8 is AGPL/RSAL/SSPL**; **Valkey 9.2** is the BSD fork (S). | Licence risk for a commercial SaaS | Prefer Valkey unless legal clears AGPL |

## 1. Platform and framework versions

| Component | Latest GA (30 Nov 2026) | Released | Support until | Pin recommendation | Key risk / gotcha |
|---|---|---|---|---|---|
| Java (JDK 25 LTS) | 25.0.5.1 (Oracle) | 17 Nov 2026 | Oracle Premier to Sep 2030 | Latest 25.0.x patch, ≥ 25.0.5.1 | Java4Shell (H-1); check the chosen vendor (Temurin/Corretto) has the fix |
| Spring Boot | **4.2.0** (also 4.1.3, 4.0.10) | 19 Nov 2026 | 4.2 OSS to 31 Dec 2027 | 4.2.x | Jackson 3, modular starters, removed deprecations, RestTemplate deprecated |
| Spring Framework | 7.1.0 | 19 Nov 2026 | 7.1 OSS to 31 Dec 2027 | 7.1.x (via Boot 4.2) | – |
| Spring Modulith | **2.2.0** | 19 Nov 2026 | Tracks Boot 4.2 | 2.2.x | New event registry schema and statuses; purge completed events |
| Hibernate ORM | 7.4.x (managed by Boot 4.2) | – | – | Boot-managed | Patch number to re-check (UNVERIFIED) |
| Next.js | **16.4.6** (16.5.0-rc.0 out) | 9 Nov 2026 | LTS window to Oct 2027 (endoflife.date) | 16.4.x ≥ 16.4.5 | Monthly security releases; cache isolation (H-4) |
| React | 19.3.1 | 14 Oct 2026 | – | As shipped with Next 16.4 | RSC CVE history (React2Shell) |
| Auth.js / next-auth | v4 4.24.15; v5 = 5.0.0-beta.32 | Jul 2026 | Security fixes only | Avoid for new work | H-3 |
| Better Auth | 1.7.29 | 28 Nov 2026 | Vercel-owned | Candidate (spike) | Keycloak OIDC fit UNVERIFIED |
| Keycloak | **26.8.2** | 5 Nov 2026 | Only latest minor supported; new minor ~quarterly | 26.8.x + quarterly upgrade plan | KC 27 removes Fine-Grained Admin Perms v1 and Token Exchange v1 – use v2 from day one |
| PostgreSQL | **18.7** (17.12) | 9 Nov 2026 | PG18 to Nov 2030 | 18 | Checksums on by default; managed PG18 in Indian regions UNVERIFIED |
| Flyway | 13.13.0 (Boot 4.2 manages 12.11.0) | 19 Nov 2026 | Rolling | Boot-managed 12.11.x | Community vs Redgate edition gating UNVERIFIED |
| Redis / Valkey | Redis 8.12.0 / Valkey 9.2.1 | Nov 2026 | Valkey 9.2 maint. to Nov 2029 | Valkey 9.x | H-8 |
| Turborepo | 2.11.13 | 18 Nov 2026 | Rolling | 2.11.x | 3.0 deprecations ahead |
| pnpm | 12.23.0 (11.29.0 also current) | 22 Nov 2026 | Rolling | Pin via `packageManager` | v11 config split; v12 lockfile churn |
| Tailwind CSS | 4.3.5 | 6 Nov 2026 | Rolling | 4.3.x | – |
| shadcn/ui CLI | 4.23.1 | 25 Nov 2026 | n/a (copied code) | Latest CLI | Base UI is now the default primitive (Radix optional) |

### 1.1 Java 25
- JEP 491 (from JDK 24) removed virtual-thread pinning on `synchronized`. Pinning remains for native frames (JNI/FFM) and rare class-init cases. Monitor with the JFR event `jdk.VirtualThreadPinned`; `jdk.tracePinnedThreads` is obsolete (V).
- Scoped Values are final (JEP 506). Structured Concurrency is still preview in 25 (5th preview), and its API changed again in JDK 27. **Do not use `StructuredTaskScope` in production code on 25** (V/S).
- Compact Object Headers (JEP 519) are a product feature; whether a flag is needed is UNVERIFIED.

### 1.2 Spring Boot 4.2 / Framework 7.1
- Requirements: Java 17–27, Jakarta EE 11, Tomcat 11 / Jetty 12.1, Gradle 8.14+ or 9 (V).
- Migration points that hit greenfield code too: **Jackson 3** (`tools.jackson` packages, `JsonMapper` beans); **modular starters** (e.g. `spring-boot-starter-flyway` needed); JSpecify null-safety; `@MockitoBean` replaces `@MockBean` (V).
- 4.2 specifics: RestTemplate/TestRestTemplate deprecated → use `RestClient`/`RestTestClient`. Forwarded-header properties moved to `server.request.header.forwarded.*`, and `X-Forwarded-Prefix` is ignored by default (matters behind an ingress) (V).
- Managed versions (4.2): Spring Data 2026.1, Spring Security 7.2, Kafka client 4.4, Lettuce 7.8, HikariCP 7.1, JUnit Jupiter 6.1 (V).

### 1.3 Spring Modulith 2.x
- 2.0: new event publication lifecycle (`PROCESSING`, `RESUBMITTED`, staleness monitor, `FailedEventPublications.resubmit()`), Jackson 3 serialisation, **module-specific Flyway migrations**, JSpecify (V).
- 2.1: externalisation through an outbox mode (Namastack / JobRunr). 2.2: `ABANDONED` status and `AbandonPolicy`; event completion runs in the listener's transaction; scheduling disabled in tests (V).
- Externalisation targets: Kafka, AMQP, JMS, Spring Messaging. Completion mode `UPDATE` (default) leaves rows that must be purged; `DELETE` / `ARCHIVE` are alternatives (V).
- Scenario API and `@ApplicationModuleTest` are still present; changes in 2.x UNVERIFIED.

### 1.4 Next.js 16 multi-zones
- Official multi-zones guide (updated 18 Nov 2026) (V):
  - Each zone sets its own `assetPrefix`, and routing goes through `rewrites` (preferred) or the proxy.
  - Navigation **between zones is a hard navigation**, so cross-zone links must use `<a>`, not `<Link>`.
  - Each path belongs to exactly one zone.
  - Server Actions need `experimental.serverActions.allowedOrigins`.
- The guide **says nothing about shared auth/cookies**. Same-origin host-only cookies should work, but that is UNVERIFIED and needs an architecture spike.
- Next 16 changes: Turbopack default; `middleware.ts` → **`proxy.ts`** (Node runtime); async-only `params`/`cookies()`/`headers()`; `next lint` removed; Cache Components to become the default in 17 (V).
- Security history to test against: CVE-2025-29927 (middleware auth bypass) and CVE-2025-55182/66478 "React2Shell" (RSC RCE), both fixed; Nov 2026 cross-tenant cache fixes (H-4) (V).
- **UX implication:** hard navigation between zones costs a full page load. Group high-frequency front-desk tasks (check-in, sale, leave) inside one zone.

### 1.5 Identity – Keycloak 26.8
- **Organizations** (multi-tenancy inside one realm) are GA in the 26 line (date per secondary sources). 26.7 added organisation admin roles, fine-grained admin permissions for organisations, and organisation groups in tokens. 26.8 lets one IdP link to many organisations, with domain-based routing (V).
- Passkeys (off by default), **DPoP**, FAPI 2.0 final profiles and RFC 8414 metadata are supported since 26.4. "OAuth 2.1" is not a named feature (UNVERIFIED). Use the 2.1 practices (PKCE, no implicit grant, refresh rotation) as configuration (V/S).
- 26.8 upgrade notes: login failures persisted to the DB by default; stricter token exchange; SCIM and client-secret rotation added (V).
- Only the latest minor is supported. **Budget a quarterly Keycloak upgrade** in the run plan.

### 1.6 Data stores
- PostgreSQL 18: async I/O, `uuidv7()`, OAuth auth, checksums on by default. Full-text/pg_trgm indexes may need a reindex after pg_upgrade (V).
- Managed PG18 and Valkey availability in Indian cloud regions (data residency) is **UNVERIFIED** – check before the infra ADR.

## 2. Biometric and access-control devices

| Vendor | Integration path | Offline | Cloud-friendly | Key risk | Recommendation |
|---|---|---|---|---|---|
| **ZKTeco / eSSL** (most common in Indian gyms) | **PUSH / ADMS** over HTTP: device calls `/iclock/cdata`, polls `/iclock/getrequest`, acks `/iclock/devicecmd` (S). BioTime 8.5 REST API (JWT/token) needs a customer-hosted server (S). Standalone SDK `zkemkeeper.dll` is Windows-only, port 4370 (S). | Terminal stores users, templates and logs; pushes the backlog on reconnect; relay/Wiegand to turnstile (V/S) | Yes – device dials out, no static IP | Plain HTTP common; TLS support per firmware UNVERIFIED; protocol not openly published (partner SDK); behaviour differs across firmware | **MVP adapter.** Put a TLS-terminating edge gateway in front; allow-list device serials; replay checks; store device time + server-receipt time |
| **Suprema** (BioStar 2 / BioStar X) | **G-SDK** (gRPC Device Gateway, port 4010, TLS) (V). New Local API (BioStar 2 ≥ 2.7.10) is free (V). Device SDK (C) still available. | On-device matching | Partly – needs an on-prem gateway/server; BioStar Air cloud only in US/UK/AU (V/S) | Higher hardware price; gateway licence terms to re-confirm | Phase 1.5 candidate (premium clubs, arenas) |
| **Hikvision** (MinMoe DS-K1T) | **ISAPI** `httpHosts` push (HTTP/HTTPS) or `alertStream` long-poll; ISUP 5.0 dial-out (V/S) | On-device | Yes via ISUP | India STQC restrictions (S); FCC Covered List; CVE-2021-36260 in CISA KEV for cameras (V) | Optional, on request only |
| **Matrix COSEC** (Indian brand, in BRD 5.4) | Not researched in this round | – | – | – | QUESTION: research if a pilot tenant uses it (Q9) |

**Typical terminal (eSSL/ZKTeco SpeedFace-V5L):** 5" screen, 2MP binocular camera, about 10,000 face templates, Wiegand/RS485 output, ADMS supported (V). **About 10k faces per device** limits the size of a branch whitelist – see GAP-29.

**Design-relevant facts (input to Architect):**
- **Push expiry to the device** as user validity periods or deletions. Do not rely on a cloud check at the moment of entry. This is how offline (BRD 5.3 #7) works on these devices (S).
- **Templates are vendor-specific.** No cross-brand portability, so a tenant that changes brand must re-enrol members (GAP-30).
- **Clock drift is common.** Sync time from the server and keep both device and server timestamps (BRD 5.3 #9).

## 3. Indian payments

| Topic | Fact | Source |
|---|---|---|
| UPI AutoPay / e-mandate limits | No additional factor of authentication (AFA) needed up to **₹15,000 per debit** for "other" MCCs (gyms). Higher limits apply only to mutual funds, insurance and credit-card bills. Mandate **registration always needs AFA** (UPI PIN). Razorpay "other" MCC max mandate ₹99,999. | (V) NPCI circular; Razorpay docs |
| Pre-debit notice | At least **24 h** before each debit | (V) |
| NPCI API rules from 1 Aug 2025 | AutoPay **executions only off-peak** (peak = 10:00–13:00, 17:00–21:30); 1 attempt + 3 retries; mandate creation anytime; balance-check and status-check limits | (S) |
| Mandate tenure | Razorpay default `expire_at` 10 years; NPCI absolute maximum UNVERIFIED | (V) |
| Split / marketplace | Razorpay **Route** (linked accounts, transfers, settlement hold) · Cashfree **Easy Split** (vendors, order-level split) · PayU **Split Settlements** (child merchants, `release_settlement`) | (V) |
| Webhooks | Razorpay: `X-Razorpay-Signature` = HMAC-SHA256 of the **raw body** with the webhook secret; dedupe on `x-razorpay-event-id`; at-least-once, **no ordering guarantee**, retried for 24 h | (V) |
| Settlement | Razorpay T+2 default (instant is a paid add-on); Cashfree T+1 (blog, S) | (V/S) |
| RBI Payment Aggregator Directions 2025 | PA-O / PA-P / PA-CB categories; a platform that collects and redistributes funds risks being a PA → use the gateway's split product or per-tenant merchant accounts (GAP-44) | (V/S) |
| Card storage | No merchant card storage (tokenisation since Oct 2022); keep last 4 + issuer only. Card e-mandates have the same ₹15k/AFA/24 h rules → affects "card on file" (GAP-40) | (V) |

**Recommended default for MVP (input to ADR):** Razorpay first (best docs, Route, UPI AutoPay, Subscriptions). Use a gateway adapter interface so PayU and Cashfree can follow. Idempotency: store gateway event IDs and order receipts under a unique constraint, in the same transaction as the state change, with forward-only state transitions.

## 4. GST and e-invoicing

| Topic | Fact | Source |
|---|---|---|
| Rate for gyms, fitness, spas, salons (SAC 999723) | **5%** (2.5% CGST + 2.5% SGST, or 5% IGST) **without ITC**, from **22 Sep 2025** (Notification 15/2025-CT(Rate)); was 18% | (V) |
| Arena / turf hire, sauna-only, retail, rentals | May use other SACs and rates (e.g. 999652 sports facility operation); gym equipment (goods) stays 18% | UNVERIFIED – tax advisor |
| E-invoicing (IRN) | Mandatory for **B2B** invoices when AATO > ₹5 crore (threshold not re-fetched → UNVERIFIED); B2C memberships generally excluded | (S) |
| 30-day IRP reporting limit | Taxpayers with AATO ≥ ₹10 crore must report e-invoices within 30 days (from 1 Apr 2025) | (V) |

**Implication:** the tax engine must be data-driven (rate, ITC flag and SAC per item type, per tenant, effective-dated). Do not hard-code 18% or 5%.

## 5. Messaging

### 5.1 WhatsApp Business Platform
- **On-Premises API is sunset** (final client expired 23 Oct 2025). Cloud API only, up to 1,000 msg/s (V).
- **Per-message pricing** since 1 Jul 2025, charged on delivery, by category (marketing / utility / authentication) and recipient market (V).
- **Utility messages inside the 24 h service window are billable again from 1 Oct 2026**; 1,000 free service replies per number per month (V).
- India is a separate INR market. **Indian businesses must migrate to INR billing by 31 Dec 2026**, or delivery stops from 1 Jan 2027 (V). Current INR rates UNVERIFIED (Jul 2025 BSP figures: about ₹0.86 marketing, ₹0.13 utility/auth).
- **Authentication templates:** fixed body "<code> is your verification code"; optional expiry footer (1–90 min); copy-code / one-tap / zero-tap buttons (V).
- BSPs (Gupshup, Interakt, WATI, MyOperator, Exotel) resell with a markup; direct Cloud API as a Tech Provider avoids lock-in.

### 5.2 TRAI DLT SMS
- Register entity (PE), 6-character **header**, consent templates and **content templates** with `{#var#}` variables (S).
- **URL / APK / OTT link whitelisting** mandatory since **1 Oct 2024**; non-whitelisted links are blocked (V).
- **PE → Telemarketer chain binding** required since **11 Dec 2024** (V).
- TCCCPR 2nd Amendment (Feb 2025): 140-series numbers for promotional calls, 1600-series for transactional/service calls, graded penalties (V/S). 3rd Amendment (Sep 2026): AI/ML spam detection, sender re-KYC (S).
- **Practical default:** OTP via **WhatsApp authentication template first, DLT SMS fallback** – the reverse of BRD 12.2 order; QUESTION for PM. No links in OTP SMS; keep few variables.

## 6. Unverified – re-check before pinning

1. Java4Shell fixed versions for non-Oracle JDKs (Temurin, Corretto, Zulu) – confirm with the chosen vendor.
2. Compact Object Headers flag in JDK 25; Hibernate 7.4 exact patch; Jackson 3 version in Boot 4.2.
3. Next.js 16 support phase (endoflife.date vs Vercel "Active LTS"); official cross-zone cookie/auth guidance.
4. Better Auth generic OIDC with Keycloak (refresh, RP-initiated / back-channel logout, organisation claims) – needs a spike.
5. Keycloak "OAuth 2.1" naming; Organizations limits vs realm-per-tenant at 1,000+ tenants.
6. Flyway Community vs Redgate gating for PostgreSQL 18.
7. Managed PostgreSQL 18 and Valkey in AWS Mumbai/Hyderabad, Azure Central India, GCP Mumbai/Delhi.
8. ZKTeco/eSSL HTTPS support for ADMS per firmware; PUSH SDK licence terms; BioTime 9 API.
9. Suprema gateway licence cost today; Hikvision ISUP SDK licensing; whether STQC restrictions cover face terminals.
10. DPDP Rules exact numbering and dates (12 vs 13 May 2027); breach timeline text.
11. NPCI max mandate tenure; current MCC list for ₹1 lakh limit; text of the NPCI 21 May 2025 circular.
12. GST e-invoice ₹5 crore threshold; SAC and rate for sauna, turf and arena hire.
13. Current WhatsApp INR rate card; DLT header suffix meanings; TRAI penalty amounts.
14. Matrix COSEC integration options (not researched).

## 7. Sources (accessed 30 Nov 2026)

**Platform:** endoflife.date (oracle-jdk, spring-boot, spring-framework, nextjs, keycloak, postgresql, redis, valkey) · github.com/spring-projects/spring-boot/wiki (4.0 Migration Guide, 4.2 Release Notes) · docs.spring.io/spring-boot/system-requirements.html · github.com/spring-projects/spring-modulith/releases · docs.spring.io/spring-modulith/reference/events.html · nextjs.org/blog/next-16, /next-16-4, /november-2026-security-release, /CVE-2025-66478, /cve-2025-29927 · nextjs.org/docs/app/guides/multi-zones · better-auth.com/blog/authjs-joins-better-auth · vercel.com/blog/vercel-acquires-better-auth · keycloak.org/docs/latest/release_notes · keycloak.org/2025/10/dpop-support-26-4 · keycloak.org/2025/09/passkeys-support-26-4 · postgresql.org/docs/release/18 · documentation.red-gate.com (Flyway release notes) · redis.io/blog/agplv3 · pnpm.io/blog/releases/11.0, /12.0 · ui.shadcn.com/docs/changelog · openjdk.org/jeps/491 · thehackernews.com (Java4Shell, Nov 2026) · infoq.com (Java 25; JEP 543)

**Devices:** github.com/xeechaun/ZKTecoPushSDK · zkteco.com SpeedFace-V5L · get.clockit.io/essl · supremainc.github.io/g-sdk · support.supremainc.com (New Local API) · supremainc.com (BioStar Air 2.10) · partner.hikvision.com/tpp/OpenCapabilities · cisa.gov (CVE-2021-36260) · 91mobiles.com (India STQC CCTV rules)

**Legal / payments / tax / messaging:** PIB DPDP Rules 2025 PDF · azbpartners.com DPDP update · uidai.gov.in Aadhaar Good Governance press release · npci.org.in RuPay AutoPay AFA circular · razorpay.com/docs/webhooks/validate-test · rbi.org.in PA Master Direction · Notification 15/2025-CT(Rate) · gstcouncil.gov.in GST 2.0 FAQ · GSTN advisory (30-day IRP limit) · developers.facebook.com (WhatsApp pricing, On-Prem sunset, auth templates) · trai.gov.in Direction 20-08-2024, PR 92/2024, TCCCPR Regulation 12-02-2025
