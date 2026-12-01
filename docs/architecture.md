# Architecture – Gym, Spa, Sauna & Sports Arena Platform

| Item | Detail |
|---|---|
| Document | Solution architecture (BMAD Phase 3 – Solutioning) |
| Author | Winston (BMAD Architect agent) |
| Date | 30 Nov 2026 · Version 0.1 – Draft for review |
| Inputs | [prd.md](prd.md) v0.1 · [ux-spec.md](ux-spec.md) v0.1 · [design/DESIGN.md](design/DESIGN.md) · [product-packaging-and-licensing.md](product-packaging-and-licensing.md) · [research/technical-research.md](research/technical-research.md) · [requirements-gaps.md](requirements-gaps.md) |
| Decisions | [adr/](adr/) ADR-001 – ADR-018 |
| Readiness | [implementation-readiness.md](implementation-readiness.md) |

> **Status note.** The PRD and UX spec are v0.1 drafts with open decisions. The architecture designs every open business rule as **configuration** (NFR-072), so those decisions can change without changing this structure. Anything that depends on unverified technology is marked **SPIKE** and listed in the readiness check.

---

> **Current simplifications (ADR-023, PO-DIR-04, 1 Dec 2026) – refactor before any network or production use:** no Keycloak (the backend owns sign-in: staff passwords in PostgreSQL with Argon2id, member mobile OTP), no TLS (Nginx plain HTTP on 127.0.0.1 only), no Valkey (sessions in PostgreSQL via Spring Session JDBC, in-process caches and rate limits), MFA deferred. Where the text below mentions Keycloak, TLS, `__Host-` cookies or Valkey, read it as the target design for the end refactor.

## 1. Architectural drivers

| # | Driver | Source | Architectural response |
|---|---|---|---|
| AD-1 | Gate decision < 1 s, and gate works offline for 24 h | NFR-001, NFR-011 | Rules evaluated at the **branch edge gateway** against a local access snapshot; the cloud is not on the critical path (§6.1, ADR-009) |
| AD-2 | Zero double bookings under contention; atomic multi-resource locks | NFR-002, FR-306, FR-371 | PostgreSQL **exclusion constraints** on resource occupancy (ADR-014) |
| AD-3 | Zero cross-tenant leakage at 1,000+ tenants | NFR-023, NFR-006 | Shared schema-per-module + `tenant_id` + **PostgreSQL RLS** + API scoping + tenant-keyed caches (ADR-003, ADR-018) |
| AD-4 | Sold per location by product line (three-gate rule) | PO-DIR-01, FR-005 | `licensing` module + `CapabilityGate` enforced in API, UI manifest, jobs and edge sync (ADR-013) |
| AD-5 | Configuration-driven business rules | BRD 3, NFR-072 | Effective-dated configuration with a resolver; rules read parameters, never constants |
| AD-6 | Money, tax and dates exact | NFR-054, NFR-055 | `Money` in paise, data-driven tax engine, business-date service per location time zone (ADR-010) |
| AD-7 | Auditable, compliant (DPDP, GST, DLT) | NFR-030–041 | Hash-chained audit, consent ledger, pseudonymous IDs, India-only data stores (ADR-016) |
| AD-8 | Small team, fast delivery, strong boundaries | Brief, PRD §8.3 | **Modular monolith** (Spring Modulith), one deployable, verified boundaries (ADR-001/002) |
| AD-9 | Independent front-end delivery per area | Part A | Next.js **multi-zones** behind one gateway (ADR-005) |

## 2. Quality attribute scenarios (key)

| ID | Scenario | Response measure |
|---|---|---|
| QAS-1 | 08:00 rush: 25 scans/min at one location while the internet is down | Every scan decided at the edge in p95 < 300 ms after the device event; all events synced exactly once within 15 min of reconnect |
| QAS-2 | 500 users try to book Court 3 at 19:00 at the same instant | Exactly one hold succeeds; others get `409 slot-unavailable` + alternatives in p95 < 300 ms |
| QAS-3 | A Manager of tenant A crafts an API call with tenant B's member ID | 404 (not 403, to avoid enumeration); RLS returns zero rows even if the API check were missing; security test proves it |
| QAS-4 | Owner removes the Arena line at Thane | Within 5 min: arena nav hidden, arena APIs return `capability-not-available` for new bookings, existing bookings still check in |
| QAS-5 | Razorpay sends the same `payment.captured` webhook 3 times, out of order with `payment.failed` | One payment recorded, final state Captured, one invoice |
| QAS-6 | Region outage | Restore in DR region with RPO ≤ 1 h, RTO ≤ 4 h; edge gates keep working meanwhile |

---

## 3. C4 views

### 3.1 Level 1 – System context

```mermaid
flowchart TB
  subgraph People
    OWN[Owner / Manager / Accountant]
    STAFF[Receptionist · Trainer · Therapist · Coach ·<br/>Attendant · Lifeguard]
    MEM[Member · Guest · PAYG player]
    VEND[Platform Admin · Platform Sales]
  end
  SYS((Gym, Spa & Arena Platform<br/>multi-tenant SaaS))
  OWN --> SYS
  STAFF --> SYS
  MEM --> SYS
  VEND --> SYS
  SYS <--> DEV[Branch devices<br/>face/finger terminals, turnstiles]
  SYS --> PG[Payment gateways<br/>Razorpay · PayU · Cashfree]
  SYS --> WA[WhatsApp Cloud API / BSP]
  SYS --> SMS[DLT SMS aggregator]
  SYS --> MAIL[E-mail provider]
  SYS --> PUSH[Web push services]
  SYS --> BILL[External licence billing tool<br/>MVP – LQ-7]
  SYS -.Phase 2.-> EXT[Aggregators · Hotel PMS · IoT · Tally/Zoho]
```

### 3.2 Level 2 – Containers

```mermaid
flowchart LR
  subgraph Browser["Browsers / PWA / kiosks"]
    B1[Staff web apps]
    B2[Member PWA]
    B3[Kiosk displays]
  end
  subgraph Cloud["Indian provider data centre – Linux VMs (ADR-020)"]
    NGX[Nginx<br/>TLS · WAF · path routing · auth_request · static assets]
    subgraph Zones["Next.js 16 zones"]
      Z1[shell] --- Z2[front-desk] --- Z3[members-admin] --- Z4[billing]
      Z5[access-attendance] --- Z6[spa-sauna] --- Z7[arena] --- Z8[reports]
      Z9[settings-config] --- Z10[member-portal PWA]
    end
    PC[platform-console zone<br/>separate host]
    API[Core modulith core.war on Tomcat 11<br/>Spring Boot 4.2 · Java 25<br/>19 modules · OIDC login + session]
    WRK[Same WAR, worker profile<br/>scheduled jobs · exports]
    EDGEAPI[Edge sync API<br/>part of modulith · mTLS via Nginx]
    KC[Keycloak 26.8]
    PGDB[(PostgreSQL 18<br/>schema per module + RLS)]
    VK[(Valkey 9<br/>cache · rate limits · sessions)]
    OBJ[(Object storage<br/>exports · documents · audit anchors)]
    OBS[OTel Collector → Prometheus/Mimir · Loki · Tempo · Pyroscope → Grafana]
  end
  subgraph Branch["Each branch (location)"]
    EDGE[Edge gateway<br/>Java 25 · SQLite · rules engine]
    T1[Face/finger terminals<br/>ZKTeco/eSSL ADMS]
    TS[Turnstile / door relay]
    SIM[Device simulator<br/>test & demo]
  end
  B1 & B2 & B3 --> NGX
  NGX -->|pages + X-User-Context| Zones
  NGX -->|/api /auth /edge| API
  NGX -.auth_request.-> API
  PC --> API
  Zones -->|server-side calls via Nginx| NGX
  API --> PGDB
  API --> VK
  API --> OBJ
  WRK --> PGDB
  API --> KC
  EDGE <-->|mTLS via Nginx · outbound only| EDGEAPI
  EDGEAPI --- API
  T1 -->|ADMS push · LAN| EDGE
  EDGE --> TS
  SIM -.-> EDGE
  API --> EXTP[Payment · WhatsApp · SMS · e-mail providers]
  API & EDGE & NGX --> OBS
```

| Container | Technology | Responsibility | Scaling |
|---|---|---|---|
| Nginx (public edge) | Nginx 1.30.x, ModSecurity + OWASP CRS | TLS termination, WAF, rate limits, security headers, path routing to zones (UX §2.1), `/api`, `/auth` and `/edge` to the backend, `auth_request` session check for zone pages, static assets, mTLS for `edge.<domain>`, IP allow-list for `admin.<domain>` | 2 VMs, active/passive (VIP) |
| Next.js zones (10 + platform console) | Next.js 16.4 (`output: standalone`), React 19.3, TypeScript strict, Node 24 LTS under systemd | UI per area; server components call the API through the gateway with the session | 2 instances per zone on different VMs |
| Core modulith | `core.war` on Tomcat 11 (one app per Tomcat); Java 25, Spring Boot 4.2, Spring Modulith 2.2, Spring Security OAuth2 login + Spring Session (Valkey) | All business modules, REST API `/api/v1`, edge sync API, webhooks; **OIDC login, httpOnly session, CSRF and the `/auth/session` endpoint for Nginx `auth_request`** (ADR-021) | 3 VMs, profile `api`; capacity planned for peak + 50% |
| Worker | Same WAR, profile `worker`, own Tomcat VMs | Scheduled jobs (leave activation, expiry, voucher lapse, reminders, hold expiry, reconciliation), event publication retries, report exports | 2 replicas, ShedLock leader per job |
| Keycloak | Keycloak 26.8.x (Quarkus distribution – not a Tomcat app), own PostgreSQL database | Identity: staff, members, platform users; MFA, passkeys; organisations per tenant | 2 VMs |
| PostgreSQL | PostgreSQL 18, self-managed: Patroni + etcd, PgBouncer, pgBackRest PITR (**SPIKE S-4**; fallback 17) | System of record; schema per module; RLS | 3-node HA + reporting replica |
| Valkey | Valkey 9.x with Sentinel | Cache, rate limiting, OTP throttles, sessions, short-lived locks | Primary + replica + 3 sentinels |
| Vault | HashiCorp Vault (or OpenBao), transit engine | Secrets; envelope-encryption keys (replaces cloud KMS) | 3 nodes |
| Object storage | Provider S3-compatible storage with object lock, or a MinIO cluster | Exports, documents (encrypted), invoice PDFs, audit daily roots | Provider service or 4-node MinIO |
| Edge gateway | Java 25 Spring Boot (small), SQLite (encrypted volume), systemd service (Linux) or Windows service on a branch mini-PC – no Docker | Device protocol (ADMS server), local rules engine, access snapshot, event queue, relay actuation, sync | One per branch with devices |
| Device simulator | Java 25 CLI + REST control | Speaks ZKTeco PUSH, runs scripted scenarios | Dev, CI, demo |
| Observability | OpenTelemetry Collector, Prometheus, Loki, Tempo, Pyroscope, Grafana | Traces, metrics, logs, profiles, alerts | 2 VMs |

### 3.3 Level 3 – Module map of the core modulith

```mermaid
flowchart TB
  subgraph Platform
    LIC[licensing]
    IAM[identity-access]
    TC[tenant-config]
    AUD[audit]
    NOT[notification]
  end
  subgraph Customer
    MEM[member]
    CRM[crm-retention]
  end
  subgraph Commerce
    CAT[catalog]
    SUB[subscription]
    LEA[leave]
    BIL[billing-payments]
  end
  subgraph Access
    ACC[access-control]
    DEV[device-integration]
    STF[staff]
  end
  subgraph Lines
    THM[thermal]
    ARN[arena]
    ACD[academy-events]
    SPA[spa]
  end
  REP[reporting]
  LIC --> TC
  MEM --> TC
  CAT --> TC
  SUB --> CAT
  SUB --> MEM
  LEA --> SUB
  ACC --> DEV
  BIL --> MEM
  ARN --> CAT
  THM --> CAT
  SPA --> CAT
  ACD --> ARN
  CRM --> MEM
  REP -.events only.-> SUB & LEA & ACC & BIL & ARN & THM & SPA & MEM
  AUD -.events only.-> LIC & IAM & SUB & LEA & BIL & ACC
  NOT -.events only.-> MEM & SUB & LEA & BIL & ARN & THM
```

Solid arrows are allowed **synchronous calls to the target's public API** (query/command interfaces). Dotted arrows are **event subscriptions only**. Every module may call `licensing` (capability checks), `tenant-config` (configuration resolver) and `identity-access` (current principal), and may publish audit events. Those dependencies are omitted from the diagram for readability. Cycles are forbidden and verified (§4.3).

---

## 4. Backend design

### 4.1 Technology baseline (pins – re-verify at EPIC-00 start)

| Area | Choice | Version line |
|---|---|---|
| Language/runtime | Java 25 LTS (Temurin or Corretto; must include the Java4Shell fix) | ≥ 25.0.5.1 equivalent |
| Framework | Spring Boot 4.2, Spring Framework 7.1, Spring Security 7.2, Spring Data 2026.1 | 4.2.x |
| Modularity | Spring Modulith 2.2 (JDBC event publication registry, `ARCHIVE` completion mode) | 2.2.x |
| Build | Gradle 9 Kotlin DSL, version catalog `gradle/libs.versions.toml` | 9.x |
| Persistence | PostgreSQL 18, Flyway (Boot-managed 12.11.x), Spring Data JPA (Hibernate 7.4) for writes, **jOOQ** for reporting and complex reads | – |
| Mapping/DTO | Java records, MapStruct | – |
| Cache/limits | Valkey 9 via Lettuce 7.8; Caffeine L1 cache; Bucket4j for rate limits | – |
| API | OpenAPI 3.1 contract-first (openapi-generator `spring` interfaces), springdoc only for drift check, RFC 9457 `ProblemDetail` | – |
| Identity | Keycloak 26.8; Spring Security resource server (JWT) | – |
| Jobs | Spring scheduling + ShedLock (JDBC) | – |
| Testing | JUnit Jupiter 6, AssertJ, native test services (no Docker): embedded PostgreSQL 18 for module tests, and locally installed PostgreSQL, Valkey and Keycloak for integration and e2e tests; CI installs the same services natively on the runner (ADR-020; Testcontainers once Docker is allowed), Modulith `@ApplicationModuleTest` + Scenario API, ArchUnit, PIT, Spring Cloud Contract, jqwik (property-based), Gatling/k6 | – |
| Observability | Micrometer + OpenTelemetry (OTLP), JFR, Pyroscope agent | – |

### 4.2 Code layout and module anatomy

One Gradle application module `backend/app` holds all business modules as **top-level packages** (Spring Modulith's model). Shared pure-Java libraries are separate Gradle modules so the edge gateway can reuse them.

```text
backend/
  app/                                  # the modulith (single deployable)
    src/main/java/com/smsgym/
      Application.java
      shared/                           # shared kernel – Modulith "shared" module (OPEN)
        money/ Money.java, TaxBreakdown.java
        tenancy/ TenantId, LocationId, TenantContext, LocationScope
        time/ BusinessCalendar, BusinessDate, ClockProvider
        ids/ TypedId, UlidGenerator
        problem/ ProblemTypes
      licensing/
        package-info.java               # @ApplicationModule(displayName="Licensing")
        api/                            # PUBLIC: CapabilityGate, Capability, LicenceQuery, events/
        internal/                       # domain, application services, persistence, web
      subscription/
        api/  SubscriptionQuery, SubscriptionCommands, events/ (SubscriptionActivatedV1 …)
        internal/
          domain/        Subscription (aggregate), ExtensionLedger, HardCapPolicy, EndDateCalculator
          application/   SellSubscriptionHandler, ApplyExtensionHandler
          persistence/   JPA entities, repositories (schema "subscription")
          web/           controllers implementing generated OpenAPI interfaces
          jobs/          ExpiryJob
      … (one package per module, same shape)
    src/main/resources/db/migration/<module>/V<ts>__*.sql   # module-specific Flyway locations
  libs/
    access-rules/        # pure Java: gate decision engine (shared with edge) – no Spring
    device-protocol/     # ADMS/PUSH codec, adapter SPI – no Spring
    contracts/           # OpenAPI specs (*.yaml) + generated server interfaces
  edge-gateway/          # Spring Boot app, depends on libs/access-rules, libs/device-protocol
  device-simulator/      # depends on libs/device-protocol
```

**Module anatomy rules**
1. `<module>.api` is the only package other modules may use: query/command interfaces, DTO records, event records (`api.events`) and capability IDs.
2. `<module>.internal..` is private. The `domain` package has **no Spring or JPA imports**. Domain objects are mapped to JPA entities in `persistence`, so domain rules stay unit-testable and suitable for mutation testing.
3. Each module owns one PostgreSQL schema (same name as the module). No foreign keys, joins or views across schemas; references hold IDs only.
4. Cross-module side effects are events (`@ApplicationModuleListener`, async after commit, persisted in the event publication registry). Synchronous calls are queries, or commands where the caller needs the answer (e.g. `CapabilityGate.check`, `OtpVerifier.consume`).

### 4.3 Boundary verification

| Check | Tool | Rule |
|---|---|---|
| Module structure | `ApplicationModules.of(Application.class).verify()` in a unit test | No cycles; only `api` packages (named interfaces) are referenced |
| Domain purity | ArchUnit | `..internal.domain..` must not depend on `org.springframework..`, `jakarta.persistence..` |
| Persistence isolation | ArchUnit + SQL lint | Repositories of module X only in `X.internal.persistence`; Flyway scripts of module X only touch schema X (CI lint on migrations) |
| Controllers | ArchUnit | Controllers only call `application` services; never repositories |
| Capability guard | ArchUnit + test | Every `@RestController` method in a line module is annotated `@RequiresCapability` or `@CapabilityExempt(reason)` |
| Tenant scope | ArchUnit | Every JPA entity (except platform-level ones) extends `TenantScopedEntity` |
| Libraries | ArchUnit | `libs/access-rules` has zero framework dependencies |
| Documentation | Modulith `Documenter` | Generates module canvas + PlantUML/C4 diagrams in CI → `docs/generated/modules/` |

### 4.4 Module catalogue – component view

Each row is a module (bounded context). **Pub** = events published, **Sub** = events consumed. Event payload schemas are in §4.5.

| Module | Public API (main interfaces) | Pub | Sub | Owned tables (schema = module) | Key invariants |
|---|---|---|---|---|---|
| **licensing** (NEW) | `CapabilityGate.check(ctx, capability)`, `LicenceQuery`, `NavManifestQuery`, `UsageMeter` | LicenceChanged, CapabilityToggled, LicenceStateChanged, TierThresholdReached | FacilityConfigured/Removed, MemberActivated, UnitCreated (for metering), MessageSent | `product_item`, `capability_map`, `contract`, `licence`, `licence_event`, `capability_enablement`, `usage_daily` | Licence windows per (location, item) don't overlap; never-block rules (FR-008) are coded as exemptions in `CapabilityGate`, not in callers |
| **identity-access** | `CurrentPrincipal`, `PermissionChecker`, `ApprovalService`, `RoleQuery` | RoleChanged, ApprovalRequested, ApprovalDecided, StaffUserCreated | TenantCreated (seed roles) | `role`, `role_permission`, `user_assignment`, `approval_limit`, `approval_request` | Default-deny; SoD: requester ≠ approver; approval limit checked server-side |
| **tenant-config** | `ConfigResolver.get(key, ctx)`, `LocationQuery`, `FacilityQuery`, `BusinessCalendar` (per location tz, hours, holidays) | TenantCreated, LocationCreated, FacilityConfigured, FacilityStatusChanged, ConfigChanged | LicenceChanged (onboarding steps) | `tenant`, `location`, `facility`, `zone`, `config_value` (effective-dated), `holiday` | Config values validated against the catalogue schema; lower level only where allowed |
| **audit** | `AuditQuery` (read-only) | AuditChainBroken | `*Auditable` events from all modules | `audit_entry` (partitioned monthly), `audit_anchor` | Append-only (no UPDATE/DELETE grants); hash chain per tenant |
| **notification** | `OtpService.issue/verify → OtpProof`, `OtpVerifier.consume(proof, purpose, ref)`, `MessageSender` (internal only), `TemplateQuery` | OtpIssued, OtpLocked, MessageSent, MessageFailed | Domain events that trigger messages (SubscriptionActivated, LeaveScheduled, BookingConfirmed, …) | `otp_challenge`, `message_template`, `outbound_message`, `delivery_receipt`, `consent_snapshot` | OTP single-use, purpose-bound, hashed; marketing only with consent and age ≥ 18 |
| **member** | `CustomerQuery`, `MemberCommands`, `ConsentQuery`, `GuardianQuery` | CustomerRegistered, MemberActivated, ConsentChanged, BiometricConsentWithdrawn, CustomerErased, MemberStatusChanged, DuplicateSuspected | SubscriptionActivated/Expired (status), OtpVerified | `customer`, `customer_role`, `contact` (encrypted), `consent`, `health_declaration` (encrypted), `guardian_link`, `kyc`, `corporate_account` | One customer per mobile per tenant; minors need guardian consent; erasure anonymises PII and keeps the pseudonymous ID |
| **catalog** | `PlanQuery`, `PriceQuery`, `RateCardQuery`, `EntitlementQuery` | PlanPublished, PriceVersionCreated, RateCardPublished | ApprovalDecided (rate cards), LicenceChanged (validate sellability) | `plan`, `plan_price_version`, `entitlement_def`, `bundle_item`, `rate_card`, `rate_cell`, `time_band`, `season`, `coupon` | Price versions immutable once used; bundles only include licensed lines at sale locations |
| **subscription** | `SubscriptionQuery`, `SubscriptionCommands`, `EntitlementBalanceQuery`, `DayWalletQuery` | SubscriptionActivated, SubscriptionExpired, SubscriptionStatusChanged, ExtensionApplied, EndDateChanged, VoucherConsumed, VoucherLapsed, EntitlementUsed | PaymentCaptured, LeaveCompleted/CancelledByEntry, EntryAllowed (gym floor), CompensationRequested, ApprovalDecided | `subscription`, `subscription_member` (family), `extension_ledger`, `entitlement_balance`, `day_wallet_lot`, `voucher_consumption`, `visit_consumption` | End date = derived (base + ledger, capped); ledger append-only; `UNIQUE(subscription_id, business_date)` on voucher and visit consumption |
| **leave** | `LeaveQuery`, `LeaveCommands` (apply, confirmWithOtp, cancel, cancelByEntry) | LeaveScheduled, LeaveActivated, LeaveCompleted, LeaveCancelled (with type + daysAbsent) | SubscriptionStatusChanged, EntryDeniedOnLeave, FamilyEntryAllowed | `leave_request`, `leave_status_history` | No overlap per subscription (exclusion constraint on daterange); min days; future start; OTP proof consumed exactly once |
| **access-control** | `GateDecisionService` (cloud decisions for QR/server match), `AccessSnapshotQuery` (edge sync), `AttendanceQuery`, `OccupancyQuery` | EntryAllowed, EntryDenied (reason), EntryDeniedOnLeave, ManualCheckIn, CheckOut, OccupancyChanged | SubscriptionStatusChanged, EndDateChanged, LeaveScheduled/Activated/Cancelled, VoucherConsumed, DuesChanged, MemberStatusChanged, BookingConfirmed/Cancelled, ThermalSlotBooked, LifeguardRosterChanged, LicenceChanged | `access_snapshot` (per member per location – own read model), `entry_event` (partitioned), `zone_rule`, `occupancy` | Decision order (BRD 5.2) in `libs/access-rules`; debounce/anti-passback; snapshot rebuilt only from events |
| **device-integration** | `DeviceRegistry`, `EnrolmentService`, `EdgeSyncEndpoint` | DeviceOnline/Offline, BiometricEnrolled, TemplateDeleted, EdgeEventsReceived | BiometricConsentWithdrawn, CustomerErased, SubscriptionActivated (template distribution scope) | `edge_gateway`, `device`, `enrolment`, `template_ref` (no templates in cloud DB – see ADR-008), `distribution_task`, `sync_cursor` | Deletion propagated to all devices with acknowledgement; certificates per edge |
| **billing-payments** | `CheckoutService`, `InvoiceQuery`, `DuesQuery`, `RefundService`, `PaymentLinkService`, `TaxEngine` | PaymentCaptured, PaymentFailed, InvoiceIssued, CreditNoteIssued, RefundCompleted, DuesChanged, MandateStatusChanged | SubscriptionSold (order), BookingHeld/Confirmed, LeaveFeeCharged, NoShowFeeCharged | `order`, `order_line`, `payment_intent`, `payment`, `gateway_event_inbox`, `invoice`, `invoice_line`, `invoice_series`, `credit_note`, `dues_ledger`, `credit_wallet`, `mandate`, `cash_closing`, `expense`, `revenue_schedule`, `idempotency_key` | Invoice numbers gap-free per (GSTIN, FY); payment state machine forward-only; webhook event processed once |
| **thermal** | `ThermalBookingService`, `ThermalQuery` | ThermalSlotBooked/Cancelled, SessionStarted, SessionOvertime, LogMissed, ReadingOutOfRange, IncidentRaised, FacilityClosed | EntryAllowed (thermal zone), FacilityConfigured, LeaveActivated | `slot`, `slot_booking`, `session`, `checklist_log`, `incident`, `safety_declaration_ref` | booked + walk-in ≤ capacity ≤ Owner-confirmed safe capacity (CHECK + conditional update) |
| **arena** (incl. pool) | `AvailabilityQuery`, `BookingService` (hold, confirm, cancel, move), `VenueQuery`, `PoolSafetyQuery` | BookingHeld, BookingConfirmed, BookingCancelled, HoldExpired, NoShowRecorded, ClosureDeclared, PoolEntryPaused, WaterOutOfRange | PaymentCaptured/Failed, EntryAllowed (arena/pool zone), LifeguardCheckedIn | `sport`, `facility_unit`, `unit_leaf_map`, `layout`, `booking`, `booking_player`, `resource_occupancy`, `closure`, `pool_reading`, `lifeguard_band` | **Exclusion constraint** on `resource_occupancy(leaf_id, period)` for active rows; pool cannot open without bands and ranges |
| **academy-events** (1.5) | `BatchService`, `EventBookingService` | BatchCreated, StudentAttendanceMarked | BookingConfirmed (block) | `batch`, `enrolment`, `session_attendance`, `event_enquiry` | Block bookings through the arena API only |
| **spa** (1.5) | `SpaAvailabilityQuery`, `AppointmentService` | AppointmentBooked/Confirmed/Completed/NoShow, PackageSessionUsed | PaymentCaptured, IntakeSubmitted | `service`, `service_resource_req`, `therapist`, `room`, `equipment`, `appointment`, `appointment_resource`, `resource_occupancy`, `intake_form`, `treatment_note` (encrypted), `commission_rule` | Exclusion constraint on occupancy of therapist, room and equipment, including buffers |
| **crm-retention** (1.5) | `LeadService`, `RiskQuery` | LeadConverted, RiskTierChanged | EntryAllowed, PaymentFailed, SubscriptionExpired, MemberActivated | `lead`, `lead_task`, `trial_pass`, `risk_score`, `campaign` | Marketing only with consent, adults only |
| **staff** | `StaffQuery`, `RosterQuery` (lifeguards, attendants, therapists) | ShiftPublished, StaffAttendanceRecorded, LifeguardCheckedIn | EntryAllowed (staff) | `staff_profile`, `shift`, `roster_assignment`, `staff_attendance`, `staff_leave` | Manual attendance only by Manager with reason |
| **reporting** | `ReportQuery`, `DashboardQuery`, `ExportService` | ExportReady | **Most domain events** (read models) | `rm_*` read-model tables, materialised views, `export_job` | Never reads other schemas; rebuildable from archived events; reconciliation jobs |

### 4.5 Event catalogue and versioning

**Rules**
- Events are immutable Java records in `<module>.api.events`, named in the past tense with a version suffix (`LeaveCompletedV1`). The common envelope fields come from the `DomainEvent` interface: `eventId` (ULID), `tenantId`, `locationId` (nullable), `occurredAt` (UTC `Instant`), `businessDate` (where a day matters), `actor` (pseudonymous user ID + role), `correlationId`.
- **No PII in events.** Use customer IDs only. Consumers that need contact data query the member API at send time, so DPDP erasure works.
- **Compatibility:** only additive changes within a version. A breaking change introduces `…V2`, published alongside V1 until all consumers have moved; then V1 is removed after one release. Externalised events (Phase 2+) get JSON Schemas in `libs/contracts/events/`.
- Delivery: at-least-once (event publication registry), so **every listener is idempotent**, keyed by `eventId` (processed-events table per consuming module, or natural unique keys).

| Event | Publisher | Main consumers | Payload (besides envelope) |
|---|---|---|---|
| `LicenceChangedV1` | licensing | tenant-config, access-control, all line modules (cache evict), reporting | `locationId, item, tier, fromState, toState, effectiveFrom` |
| `CapabilityToggledV1` | licensing | same | `locationId, capability, enabled` |
| `CustomerRegisteredV1` | member | crm, reporting, notification | `customerId, roles[], channel, isMinor` |
| `ConsentChangedV1` | member | notification, device-integration | `customerId, purpose, granted, version` |
| `BiometricConsentWithdrawnV1` | member | device-integration | `customerId` |
| `CustomerErasedV1` | member | all modules holding customer refs | `customerId (pseudonymous)` |
| `SubscriptionActivatedV1` | subscription | access-control, notification, reporting, member, device-integration | `subscriptionId, customerIds[], planId, category, locations[], startDate, endDate, entitlements` |
| `SubscriptionStatusChangedV1` | subscription | access-control, leave, member, reporting | `subscriptionId, from, to, reason` |
| `EndDateChangedV1` | subscription | access-control, notification, reporting | `subscriptionId, oldEnd, newEnd, hardCap, cause` |
| `ExtensionAppliedV1` | subscription | notification, reporting, audit | `subscriptionId, type, days, sourceRef, approvedBy` |
| `VoucherConsumedV1` | subscription | access-control (balance), reporting, billing (revenue recognition) | `subscriptionId, businessDate, lotId, remaining, offline` |
| `LeaveScheduledV1` / `LeaveActivatedV1` | leave | access-control, notification, reporting, thermal/arena/spa (flag bookings) | `leaveId, subscriptionId, customerIds[], start, end` |
| `LeaveCompletedV1` / `LeaveCancelledV1` | leave | subscription (ledger), access-control, notification, reporting | `leaveId, subscriptionId, cancelType, daysAbsent, extensionDays` |
| `EntryAllowedV1` / `EntryDeniedV1` | access-control | subscription (vouchers/visits), thermal, arena, reporting, crm | `entryId, customerId, zone, method, decision, reasonCode, deviceId, deviceTime, serverTime, offline, businessDate` |
| `EntryDeniedOnLeaveV1` | access-control | leave, notification (desk), reporting | `entryId, customerId, leaveId` |
| `PaymentCapturedV1` / `PaymentFailedV1` | billing | subscription, arena, spa, notification, reporting | `orderId, paymentId, amount, mode, purposeRefs[]` |
| `InvoiceIssuedV1` / `CreditNoteIssuedV1` | billing | notification, reporting | `invoiceId, number, gstin, totals, lines summary` |
| `DuesChangedV1` | billing | access-control, notification, reporting | `customerId, balance, oldestDueDate` |
| `BookingHeldV1` / `BookingConfirmedV1` / `BookingCancelledV1` / `HoldExpiredV1` | arena | billing, access-control, notification, reporting | `bookingId, unitId, period, customerType, organiserId, players[], price, reason` |
| `ThermalSlotBookedV1` / `SessionOvertimeV1` / `LogMissedV1` | thermal | access-control, notification, reporting | `slotId/facilityId, customerId?, details` |
| `OtpIssuedV1` / `OtpLockedV1` | notification | audit, reporting | `purpose, subjectRef, channel` (no code) |
| `ApprovalRequestedV1` / `ApprovalDecidedV1` | identity-access | requesting module, notification, audit | `approvalId, kind, subjectRef, amount/days, decision` |
| `ConfigChangedV1` | tenant-config | all (cache evict), audit | `key, level, scopeRef, effectiveFrom` |
| `*AuditableV1` (marker interface) | all | audit | `action, entityType, entityId, before, after (redacted), reason` |

---

## 5. Data architecture

### 5.1 Conventions (every table)

| Concern | Rule |
|---|---|
| Keys | `id uuid` (UUIDv7 – time-ordered, generated in the app; `uuidv7()` in PG18 as fallback). Human references (member number, invoice number, booking ref) are separate columns with per-tenant uniqueness. |
| Tenancy | `tenant_id uuid not null` on every tenant-scoped table; `location_id` where the row belongs to a location. Composite indexes lead with `tenant_id`. |
| Audit columns | `created_at timestamptz`, `created_by uuid`, `updated_at`, `updated_by`, `version bigint` (optimistic locking → ETags). |
| Soft delete | **No generic soft delete.** Business lifecycles use explicit status columns (e.g. `status = ARCHIVED`). Ledgers (extension, voucher, dues, audit, payments) are **append-only**: corrections are compensating entries. Hard delete only for DPDP erasure and retention jobs, which anonymise in place where history must remain. |
| Time | `timestamptz` (UTC) for instants; `date` for business dates, always computed with the location's `ZoneId` (`BusinessCalendar`); periods as `tstzrange` / `daterange` with `[)` bounds. |
| Money | `bigint` amounts in **paise** (`amount_paise`) + `currency char(3)` (INR). Rates and percentages are `numeric(9,4)`. See ADR-010. |
| Encryption | PII and health columns (`mobile`, `email`, `id_last4`, health answers, treatment notes) are encrypted at application level (AES-256-GCM, keys from KMS via envelope encryption). Deterministic HMAC "blind index" columns support equality search (e.g. `mobile_bidx`). |
| Partitioning | High-volume tables partitioned monthly by time: `access.entry_event`, `audit.audit_entry`, `notification.outbound_message`, archived events. |

### 5.2 Multi-tenancy and row-level security (ADR-003)

```sql
-- applied by a Flyway callback to every tenant-scoped table
ALTER TABLE subscription.subscription ENABLE ROW LEVEL SECURITY;
ALTER TABLE subscription.subscription FORCE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON subscription.subscription
  USING (tenant_id = current_setting('app.tenant_id')::uuid)
  WITH CHECK (tenant_id = current_setting('app.tenant_id')::uuid);
```

- The application connects as role `app_rw` (no `BYPASSRLS`, not the table owner). Migrations run as `app_owner`. Platform-level jobs that must span tenants (licence metering, retention) use a separate role `app_platform` with explicit, audited policies, in the **worker** only.
- Every transaction starts with `SET LOCAL app.tenant_id = :tenant` (and `app.user_id`), set by a Hibernate/jOOQ connection interceptor from `TenantContext`. A **missing tenant context throws**, so it never defaults to "all".
- **Location scope** (ABAC: staff assigned to locations) is enforced in the application layer with `LocationScope` predicates added by the repository base class. It is not in RLS, which keeps policies simple and fast. QAS-3 tests cover both layers.
- **Caches** (Valkey and Caffeine) always key by `tenantId` (and `locationId` where relevant); a utility makes untenanted keys impossible. Next.js server caching of tenant data is forbidden (ADR-018).
- **Noisy neighbours / scale-out:** the design allows moving a very large tenant to a dedicated database cell later (routing by tenant in the datasource). This is not built in MVP.

### 5.3 ERDs – core modules

**licensing + tenant-config**

```mermaid
erDiagram
  TENANT ||--o{ LOCATION : has
  TENANT ||--|| CONTRACT : "signed under"
  LOCATION ||--o{ LICENCE : "licensed for"
  PRODUCT_ITEM ||--o{ LICENCE : "is"
  PRODUCT_ITEM ||--o{ CAPABILITY_MAP : unlocks
  LOCATION ||--o{ CAPABILITY_ENABLEMENT : "enables"
  LOCATION ||--o{ FACILITY : contains
  FACILITY ||--o{ ZONE_LINK : "in zone"
  LOCATION ||--o{ CONFIG_VALUE : overrides
  LICENCE { uuid id  uuid location_id  text item_code  text tier  date start_date  date end_date  text state  bigint price_paise }
  CAPABILITY_MAP { text item_code  text capability }
  CAPABILITY_ENABLEMENT { uuid location_id  text capability  bool enabled }
  CONFIG_VALUE { text key  text level  uuid scope_id  jsonb value  timestamptz effective_from }
  FACILITY { uuid id  text type  text zone  int capacity  int safe_capacity_confirmed  text status }
```

**subscription + leave**

```mermaid
erDiagram
  SUBSCRIPTION ||--o{ SUBSCRIPTION_MEMBER : "covers (family)"
  SUBSCRIPTION ||--o{ EXTENSION_LEDGER : "extended by"
  SUBSCRIPTION ||--o{ ENTITLEMENT_BALANCE : tracks
  SUBSCRIPTION ||--o{ DAY_WALLET_LOT : "has lots"
  DAY_WALLET_LOT ||--o{ VOUCHER_CONSUMPTION : "used by"
  SUBSCRIPTION ||--o{ LEAVE_REQUEST : "paused by"
  SUBSCRIPTION { uuid id  uuid plan_id  uuid price_version_id  text category  date start_date  date base_end_date  int cap_days  text status  uuid queued_after_id }
  EXTENSION_LEDGER { uuid id  text type  int days  text source_ref  text reason  uuid approved_by  timestamptz at }
  VOUCHER_CONSUMPTION { uuid subscription_id  date business_date  uuid entry_event_id  uuid lot_id }
  LEAVE_REQUEST { uuid id  daterange period  text status  text reason  int days_absent  int extension_days  text otp_proof_jti }
```

- `subscription.derived_end_date` is a **computed projection** (stored for querying and recomputed on ledger change): `min(base_end + sum(capped ledger days), hard_cap)`, with the rules in `HardCapPolicy`.
- `UNIQUE (subscription_id, business_date)` on `voucher_consumption` and `visit_consumption` makes day-wallet and day-pack consumption idempotent at the database level.
- `leave.leave_request`: `EXCLUDE USING gist (subscription_id WITH =, period WITH &&) WHERE (status IN ('PENDING_OTP','SCHEDULED','ACTIVE'))` prevents overlapping leaves.

**arena (resource occupancy)**

```mermaid
erDiagram
  FACILITY_UNIT ||--o{ UNIT_LEAF_MAP : "occupies leaves"
  LEAF_RESOURCE ||--o{ UNIT_LEAF_MAP : ""
  BOOKING ||--o{ RESOURCE_OCCUPANCY : reserves
  LEAF_RESOURCE ||--o{ RESOURCE_OCCUPANCY : ""
  BOOKING ||--o{ BOOKING_PLAYER : includes
  FACILITY_UNIT { uuid id  uuid parent_id  text name  text sport  text layout_code }
  LEAF_RESOURCE { uuid id  text label }
  RESOURCE_OCCUPANCY { uuid booking_id  uuid leaf_id  tstzrange period  text status }
  BOOKING { uuid id  text status  tstzrange period  timestamptz hold_expires_at  text customer_type  bigint price_paise }
```

**billing-payments**

```mermaid
erDiagram
  ORDER ||--o{ ORDER_LINE : contains
  ORDER ||--o{ PAYMENT_INTENT : "paid via"
  PAYMENT_INTENT ||--o{ PAYMENT : results
  GATEWAY_EVENT_INBOX }o--|| PAYMENT_INTENT : updates
  ORDER ||--o| INVOICE : "invoiced as"
  INVOICE ||--o{ INVOICE_LINE : has
  INVOICE ||--o{ CREDIT_NOTE : "reversed by"
  INVOICE_SERIES ||--o{ INVOICE : numbers
  CUSTOMER_DUES ||--o{ DUES_ENTRY : ledger
  INVOICE_LINE { text sac  bigint taxable_paise  numeric rate  bigint cgst_paise  bigint sgst_paise  bigint igst_paise }
  INVOICE_SERIES { text gstin  text fy  bigint next_seq }
  GATEWAY_EVENT_INBOX { text gateway  text event_id  text type  jsonb raw  text status }
```

Other modules (member, notification, access-control, thermal, spa, staff, crm, reporting, audit, device-integration) list their tables in §4.4. Their detailed ERDs are produced in each epic's design story (EPIC-xx "data model" task) using the conventions above.

### 5.4 Data lifecycle and retention

| Data | Retention | Mechanism |
|---|---|---|
| Biometric templates | Never in cloud DB (ADR-008); on devices until consent withdrawal / erasure / 90 days after last subscription | `distribution_task` with per-device acknowledgement |
| Member PII | Until erasure request or archive + policy | Anonymise in place; keep pseudonymous ID |
| Financial records (invoices, payments) | Statutory (ASSUMPTION 8 years – CA to confirm) | Kept; PII minimised to legal fields |
| Audit | 7 years | Monthly partitions; detach + archive to object storage after 1 year |
| Entry events | 3 years online (ASSUMPTION), then aggregated | Partition drop after export |
| Archived domain events | 2 years (for read-model rebuilds) | Partition drop |

---

## 6. Key designs

### 6.1 Gate decision path and offline sync (ADR-008, ADR-009)

**Principles.** The cloud is never in the scan-to-turnstile path. Each branch's **edge gateway** keeps an **access snapshot** (member validity, zones, leave windows, voucher balance, flags) replicated from the cloud's `access-control.access_snapshot` read model. It runs the same `libs/access-rules` engine as the cloud.

**Decision modes per device** (configurable; ADR-009):
- **Mode E (edge-enforced, default for gym-floor gates):** the terminal identifies the person (on-device face/finger match with liveness) and pushes the event to the edge in real time. The edge decides and actuates the turnstile relay (device relay command or an edge-controlled IO module), and shows the message on the gate display. **SPIKE S-1** must confirm ADMS real-time push + relay latency < 700 ms on the target ZKTeco/eSSL models.
- **Mode D (device-enforced, fallback):** the edge writes simplified state into the terminal (user enabled/disabled + validity window). The terminal decides alone. Used if the edge is down, or for doors where rule richness is not needed. Leave, zero vouchers, dues and blacklist map to "disabled". Messages are generic.

```mermaid
sequenceDiagram
  autonumber
  participant T as Terminal (ZKTeco/eSSL)
  participant E as Edge gateway
  participant R as access-rules engine (in edge)
  participant Q as Edge outbox (SQLite)
  participant C as Cloud edge-sync API
  participant AC as access-control module
  T->>T: Face/finger 1:N match + liveness (on-device)
  T->>E: ADMS real-time event {pin, method, score, time}
  E->>R: decide(snapshot[pin], zone, now(location tz))
  R-->>E: ALLOW / DENY(reason) / WARN
  E->>T: Relay open (ALLOW) + display message
  E->>Q: append event {edgeEventId = edgeId+seq, deviceTime, decision}
  alt online
    Q->>C: batch POST /edge/v1/events (mTLS, idempotent by edgeEventId)
    C->>AC: record EntryAllowed/Denied (dedupe)
    AC-->>C: ack seq
    C-->>Q: ack → mark sent
  else offline (≤ 24 h)
    Q-->>Q: keep queued; snapshot keeps validity windows
  end
  Note over C,E: Snapshot deltas flow cloud → edge over the same long-lived<br/>outbound connection (HTTP/2 stream or WebSocket), cursor-based, resumable
```

**Offline details**
- Snapshot rows carry **validity windows** (start, derived end, leave periods, grace), so expiry and leave are enforced offline without cloud input.
- Day-wallet offline: the edge keeps a local per-day "consumed" marker and a local balance. It denies at 0. Sync is idempotent through `UNIQUE(subscription_id, business_date)` in the cloud. Over-consumption becomes dues (FR-138).
- Leave cancellation needs a cloud OTP, so it is unavailable offline (UX handles this with manual check-in, reason `DEVICE_OFFLINE_MANUAL`).
- Clock: the edge syncs NTP and sets device time. Events keep `deviceTime` and `edgeReceivedTime`; if drift > 60 s, the edge time is used and the event is flagged (FR-208).
- Snapshot staleness > `device.offlineMaxHours` (24 h) → the edge switches to a "staff-assisted" mode: deny with `DEVICE_OFFLINE_MANUAL`, except staff and safety exits.
- Server-match path (QR, member-app face later) uses the cloud `GateDecisionService` with the same engine; QR is verified at the edge when the QR signature key is available locally (ADR-009).

### 6.2 Leave lifecycle and extension ledger

```mermaid
stateDiagram-v2
  [*] --> PendingOtp: apply (validated)
  PendingOtp --> Scheduled: OTP proof consumed
  PendingOtp --> Expired: OTP validity passed
  Scheduled --> Active: local midnight of start (job)
  Scheduled --> CancelledByMember: OTP cancel (0 days)
  Scheduled --> CancelledByStaff
  Active --> Completed: local midnight after end (job)
  Active --> CancelledByMember: OTP cancel
  Active --> CancelledByEntry: entry + OTP (gate)
  Active --> CancelledByStaff
  Completed --> [*]
  CancelledByMember --> [*]
  CancelledByEntry --> [*]
```

```mermaid
sequenceDiagram
  participant G as Gate (edge)
  participant AC as access-control
  participant L as leave
  participant N as notification
  participant S as subscription
  G->>AC: EntryDenied(ON_LEAVE) event
  AC-->>L: EntryDeniedOnLeaveV1 (async)
  Note over L: desk / kiosk shows "cancel leave?"
  L->>N: OtpService.issue(purpose=LEAVE_CANCEL, ref=leaveId, to=primary member)
  N-->>L: OTP sent
  L->>N: OtpVerifier.consume(proof, LEAVE_CANCEL, leaveId)
  L->>L: status CancelledByEntry; daysAbsent = D-07 rule; extension = daysAbsent ≥ min ? daysAbsent : 0
  L-->>S: LeaveCancelledV1 {daysAbsent, extensionDays}
  S->>S: append ledger(LEAVE, days) → recompute derived end (cap) → recompute queued renewal start
  S-->>AC: EndDateChangedV1 + SubscriptionStatusChangedV1 → snapshot delta → edge
  S-->>N: ExtensionAppliedV1 → message to member
```

- **Jobs at local midnight:** a worker job runs every 15 min and processes locations whose local date has changed (time-zone aware) to activate and complete leaves and to expire subscriptions.
- `HardCapPolicy`, `EndDateCalculator` and `DaysAbsentCalculator` are pure domain classes with property-based tests (jqwik) for month-end, leap year and cap edges, plus mutation testing (PIT ≥ 70%).

### 6.3 Day-wallet voucher idempotency

1. `EntryAllowedV1(zone = GYM_FLOOR, businessDate = local date at entry location)` → subscription listener.
2. `INSERT INTO voucher_consumption(subscription_id, business_date, entry_event_id, lot_id) … ON CONFLICT (subscription_id, business_date) DO NOTHING`.
3. If a row was inserted, decrement the FIFO lot (`UPDATE day_wallet_lot SET remaining = remaining - 1 WHERE id = ? AND remaining > 0`) and publish `VoucherConsumedV1`. Otherwise do nothing (re-entry, replay or duplicate).
4. If no lot has a remaining balance (offline over-use), write a `dues` request event instead.

Duplicate events, offline replays and re-entries all collapse to one row per day.

### 6.4 Spa multi-resource locking (Phase 1.5, ADR-014)

One appointment writes **occupancy rows for every resource it needs**: therapist(s), room and equipment. Each row's period includes the buffers. All rows are inserted in **one transaction** under an exclusion constraint, so either all resources are locked or none is.

```sql
CREATE TABLE spa.resource_occupancy (
  tenant_id uuid NOT NULL, appointment_id uuid NOT NULL,
  resource_id uuid NOT NULL, period tstzrange NOT NULL, status text NOT NULL,
  EXCLUDE USING gist (tenant_id WITH =, resource_id WITH =, period WITH &&)
    WHERE (status IN ('HELD','CONFIRMED'))
);
```

Availability search (which times are free?) runs on a read-optimised query over occupancy + rosters and only *suggests*. The constraint is the final arbiter. A conflict returns `409` with alternatives. Couples bookings insert 2 therapist rows + 1 couples-room row in the same transaction.

### 6.5 Arena atomic hold, parent/child conflicts and split-payment expiry (ADR-014)

**Leaf model.** Every bookable unit maps to a set of **leaf resources**. A full turf maps to {halfA, halfB}; half A maps to {halfA}. A hall layout "basketball" maps to {seg1…seg4}, and "badminton court 2" maps to {seg2}. Booking writes one occupancy row per leaf, so whole/part and layout conflicts are caught by the same exclusion constraint as plain double booking.

```mermaid
sequenceDiagram
  participant U as User (PWA/desk)
  participant A as arena BookingService
  participant DB as PostgreSQL
  participant B as billing
  U->>A: POST /bookings/holds {unit, period, customerType} + Idempotency-Key
  A->>A: CapabilityGate(ARENA booking) · booking window · per-organiser limits · price quote
  A->>DB: BEGIN; release lapsed holds on these leaves (status HELD and hold_expires_at < now) ;<br/>INSERT booking(HELD, expires +10 min); INSERT occupancy rows per leaf; COMMIT
  alt exclusion violation
    DB-->>A: 23P01
    A-->>U: 409 slot-unavailable + alternatives
  else ok
    A-->>U: 201 hold {expiresAt, price breakdown}
    U->>B: checkout(bookingId) → payment intent (gateway)
    B-->>A: PaymentCapturedV1
    A->>DB: UPDATE booking SET status=CONFIRMED WHERE status=HELD (or re-hold if expired and still free)
    alt hold expired and slot taken
      A-->>B: refund request (auto) → RefundCompleted
    end
  end
```

- **Hold expiry:** a worker job runs every 30 s and expires holds past `hold_expires_at` (`HoldExpiredV1`). Holds are also released lazily inside the insert transaction (above), so an expired hold never blocks a new booking even if the job lags.
- **Split payment (1.5):** the organiser converts a HELD booking to `SPLIT_HELD` with `hold_expires_at = +2 h` (config). Share payment intents are created per player. A reminder job runs at T-1 h. On expiry, the organiser can pay the balance, otherwise the booking moves to `RELEASED` and captured shares are refunded. A share captured after release is auto-refunded.
- **Performance:** the hold path is one short transaction with indexed GiST checks. Target p95 < 300 ms at 500 concurrent contenders (QAS-2), verified by a Gatling scenario. Valkey is **not** used for correctness, only as an optional fast-fail cache of hot cells.
- **Thermal capacity** uses a different pattern (seat quota, not exclusive leaves): `UPDATE slot SET booked = booked + 1 WHERE id = ? AND booked + walkin_reserved < capacity` (row-level atomic), with a CHECK constraint `booked <= capacity`.

### 6.6 Payment webhooks, idempotency and reconciliation

```mermaid
sequenceDiagram
  participant GW as Razorpay
  participant WH as /webhooks/razorpay (billing)
  participant IN as gateway_event_inbox
  participant P as PaymentProcessor (async)
  GW->>WH: POST event (raw body, X-Razorpay-Signature)
  WH->>WH: HMAC-SHA256 verify on raw bytes (tenant's webhook secret)
  WH->>IN: INSERT (gateway, event_id) ON CONFLICT DO NOTHING
  WH-->>GW: 200 (fast, even for duplicates)
  IN->>P: poll/notify
  P->>P: load payment_intent FOR UPDATE; apply transition only if rank(new) > rank(current)
  P-->>P: publish PaymentCapturedV1 once (state change only)
```

- **Forward-only state ranks:** created < authorised < captured < refunded_partial < refunded. Failed applies only if the current state is created or authorised. Late or out-of-order events cannot move the state backwards.
- **Client idempotency:** every POST that creates an order, payment, booking, sale or refund requires an `Idempotency-Key` header. `idempotency_key(tenant, key, request_hash, response, expires)` replays the stored response, and the same key with a different payload returns 422.
- **Reconciliation:** a nightly job pulls gateway payments and settlements for each tenant and compares them with `payment`. Mismatches go to the billing exceptions screen (SCR-BI-03).
- **Merchant model (D-19):** each tenant's gateway credentials and webhook secrets are stored encrypted (KMS). The platform never holds funds. Razorpay Route is supported as an option for tenants without their own merchant account.
- **SSRF / abuse:** webhook endpoints accept only POST with an allow-listed content type, verify the signature before parsing JSON and are rate-limited per tenant; outbound calls go through an egress allow-list.

### 6.7 OTP service (rate limits, replay protection)

- **Issue:** `OtpService.issue(purpose, subjectRef, recipientCustomerId)`:
  - Generates 6 digits with `SecureRandom` and stores `HMAC-SHA256(pepper, code + challengeId)`, never the code.
  - Records expiry (5 min), attempt counter and channel plan (WhatsApp auth template → SMS DLT fallback after 30 s undelivered).
- **Rate limits** (Valkey token buckets + DB authoritative counters):
  - Per recipient and purpose: 1 per 30 s, 3 resends per hour.
  - Per tenant: burst limits.
  - Per IP: on the public endpoints.
- **Verify:** constant-time compare; 3 failures lock the purpose + recipient pair for 15 min (`OtpLockedV1`). Success returns an **OTP proof**, a signed short-lived token (JWS, 2 min) bound to `purpose`, `subjectRef`, `challengeId` and `jti`.
- **Consume:** the calling module calls `OtpVerifier.consume(proof, expectedPurpose, expectedRef)`, which checks the signature, binding and expiry, then records `jti` as used (unique). A proof is therefore single-use and cannot be replayed for another leave, booking or purpose.
- **Logs:** OTP codes are never logged. Message bodies containing an OTP are redacted in `outbound_message`.

### 6.8 Licensing / capability check (ADR-013)

```mermaid
flowchart LR
  REQ[API request / job / event handler] --> ANN["@RequiresCapability('arena.booking')"]
  ANN --> GATE[CapabilityGate.check tenant, location, capability]
  GATE --> L1{Licensed?<br/>licence active window + state}
  L1 -- no --> X1[403 problem: capability-not-available · gate=LICENSED]
  L1 -- yes --> L2{Enabled by tenant?}
  L2 -- no --> X2[403 · gate=ENABLED]
  L2 -- yes --> L3{Configured?<br/>owning module ConfigurationProbe}
  L3 -- no --> X3[409 problem: capability-not-configured]
  L3 -- yes --> ST{Licence state rules}
  ST -- Restricted and write op not exempt --> X4[403 · gate=STATE]
  ST -- ok --> OK[proceed]
```

- `CapabilityGate` reads from a Caffeine cache (TTL 60 s) backed by Valkey (TTL 5 min) and evicted by `LicenceChangedV1` / `CapabilityToggledV1`, which meets NFR-064 (≤ 5 min).
- **Never-block exemptions** (FR-008) are declared on endpoints with `@CapabilityExempt(SAFETY | PAID_ENTRY | PAYMENTS)`, e.g. gate decisions for valid subscriptions, pool safety close, incident logging, and payment of licence-restricted dues.
- Each line module implements `ConfigurationProbe` (e.g. arena: "at least one bookable unit exists"), registered by capability.
- **UI:** the backend exposes `GET /api/v1/me/navigation?location=` built from permissions ∩ capabilities. The zones render from it (UX §2.2). The client-side check is cosmetic; the server is authoritative.
- **Edge:** the snapshot carries per-zone capability flags so the edge never admits to a zone whose line was removed. Paid-entry exemptions still apply.

---

## 7. Frontend architecture (ADR-005, ADR-018, ADR-021)

### 7.1 Routing across zones

- **Nginx routes by path prefix** (UX §2.1, ADR-020) to the zone services, and `/api/**`, `/auth/**` and `/edge/**` straight to the backend (`core.war`) – there is no separate gateway (ADR-021). The shell zone is the default route. This is the "proxy" option of the Next.js multi-zones guide, implemented in Nginx. Before a zone page is served, Nginx makes an `auth_request` to the backend's `/auth/session` endpoint, which returns the signed `X-User-Context`.
- Each zone sets `assetPrefix: '/_z/<zone>'`, and Nginx serves `/_z/<zone>/_next/static/**` straight from the deployed build on disk. Shared fonts and CSS from the `ui` package are emitted with content hashes and long cache headers, so hard navigations between zones reuse the browser cache (UX §6: frame visible < 1 s).
- Cross-zone links use plain `<a>` through a `ZoneLink` helper that picks `<Link>` or `<a>` from the route ownership table in `packages/config/zones.ts`. A lint rule forbids raw `<Link>` to another zone's prefix.
- Server Actions are not used for mutations across zones. Mutations go through the generated API client to `/api/v1`. Where Server Actions are used, `allowedOrigins` is set to the platform domain.
- **Platform console** is a separate deployment on `admin.<domain>`, with its own Nginx server block, its own Keycloak realm/client and cookie (ADR-017, ADR-021).

### 7.2 Session and auth across zones – backend-hosted, no gateway (ADR-021, ADR-007)

```mermaid
sequenceDiagram
  participant Br as Browser
  participant NG as Nginx
  participant API as Backend core.war (identity-access session)
  participant KC as Keycloak
  participant Z as Zone (Next.js server)
  Br->>NG: GET /desk (no session)
  NG->>API: auth_request /auth/session
  API-->>NG: 401
  NG-->>Br: 302 → /auth/login
  Br->>NG: GET /auth/login
  NG->>API: /auth/login
  API-->>Br: 302 → KC authorize (PKCE, state, nonce)
  Br->>KC: login + MFA
  KC-->>API: code → tokens (kept in the server-side session, Valkey)
  API-->>Br: set cookie __Host-sid (HttpOnly, Secure, SameSite=Lax) → 302 /desk
  Br->>NG: GET /desk (cookie)
  NG->>API: auth_request /auth/session (cookie)
  API-->>NG: 204 + X-User-Context (signed JWS, 60 s, aud=zones)
  NG->>Z: GET /desk + X-User-Context (incoming copies stripped)
  Z->>Z: verify X-User-Context (backend JWKS) – server-side session check
  Z->>NG: server fetch /api/v1/... (forwards cookie, internal address)
  NG->>API: /api/v1/... (cookie)
  API-->>Z: data (tenant-scoped)
```

- **No tokens in the browser.** One `__Host-` session cookie on the shared domain serves all zones. CSRF protection uses a double-submit token for state-changing requests from the browser (`X-CSRF-Token`), issued by the backend.
- Every zone validates the session **server-side** from the backend-signed `X-User-Context` (identity, tenant, current location, roles, permissions hash). Zones are reachable only from Nginx (VLAN firewall rules). Nginx strips any incoming `X-User-Context` and sets it only from the `auth_request` response.
- **Member PWA** uses the same backend session layer, a separate Keycloak client and a separate cookie path (`/m`). Members log in with mobile OTP (ADR-007).
- Login, logout (RP-initiated + back-channel logout from Keycloak) and session expiry are handled by the backend's `identity-access` module. Idle timeout follows `session.staff.idleMinutes`.

### 7.3 Monorepo packages

| Package | Content |
|---|---|
| `packages/ui` | Design system: tokens generated from `docs/design/DESIGN.md` frontmatter → Tailwind v4 theme; shadcn (Base UI) components + domain components (UX §5.2); Storybook |
| `packages/api-client` | Generated from `backend/libs/contracts/*.yaml` with openapi-typescript + openapi-fetch; TanStack Query hooks; problem-details error type |
| `packages/auth` | `getUserContext()` (verifies X-User-Context), `requirePermission()`, `CapabilityGate` component, CSRF helper |
| `packages/i18n` | next-intl setup, EN/HI catalogues (ICU), `Intl` money/date formatters (en-IN, hi-IN) |
| `packages/config` | Zone route table, feature-flag client (OpenFeature + Unleash provider), env schema (Zod) |
| `packages/feature-*` | Line widgets embedded in other zones (UX §2.3): `feature-arena-quick-book`, `feature-thermal-quick-book`, `feature-member-card`, `feature-payment-panel` |
| `packages/eslint-config`, `packages/tsconfig` | Shared lint (incl. zone-link rule, no `use cache` on tenant data) and TS strict config |

### 7.4 Data fetching and caching

- **Server components** fetch the first view from the backend through Nginx, with `cache: 'no-store'` for tenant data. **ADR-018:** no `use cache`, `unstable_cache` or ISR for tenant or user data (research H-4). Only static, non-tenant assets and public marketing pages are cached.
- **Client:** TanStack Query, with query keys always prefixed by `[tenantId, locationId]`; stale times per data type (dashboard 30 s, catalogue 5 min, live gate feed via SSE).
- **Live updates:** server-sent events from the API (`/api/v1/streams/*`) for the desk entry feed, occupancy and hold timers, passed through by Nginx with buffering off.
- **Forms:** react-hook-form + Zod schemas generated from OpenAPI where possible; server errors (RFC 9457 `errors[]`) are mapped to fields.

### 7.5 Feature flags, errors and budgets

- **Feature flags:** OpenFeature SDK with an Unleash provider (self-hosted), evaluated server-side with context {tenant, location, role}. Flags handle rollout; licences handle entitlement (FR-013).
- **Error boundaries** per route segment (`error.tsx`) with the UX error patterns; a global boundary in the shell; errors are reported to OTel (browser SDK) with correlation IDs, and no PII.
- **Performance budgets** are enforced by Lighthouse CI and bundle-size checks per zone: UX §6 (PWA ≤ 170 KB JS gzip, booking grid render < 1 s, LCP < 2.5 s).

---

## 8. Security architecture (Part E)

### 8.1 Trust boundaries and STRIDE highlights

The full model lives in `docs/security/threat-model.md`, created in EPIC-00 and updated per epic.

| Boundary | Main threats (STRIDE) | Controls |
|---|---|---|
| Internet → Nginx → backend | Spoofing (credential stuffing), DoS, CSRF, XSS | Keycloak brute-force protection, MFA, rate limits, ModSecurity WAF on Nginx, strict CSP (nonces), HSTS, `__Host-` cookies, CSRF tokens |
| Nginx → zones / backend | Elevation (forged user context), session hijack | X-User-Context signed by the backend and stripped by Nginx; VLAN firewall rules; sessions server-side in Valkey with rotation on login; machine clients use mTLS or Keycloak bearer tokens |
| API → database | Information disclosure across tenants | RLS + tenant context + location scope + tests (QAS-3) |
| Edge ↔ cloud | Spoofed edge, replayed events, tampered snapshots | mTLS with per-edge client certificate (short-lived, auto-rotated), signed snapshot deltas, idempotent event IDs, edge registered to one location |
| Device ↔ edge (LAN) | ADMS over plain HTTP; rogue device | Isolated branch VLAN; device serial allow-list; the edge is the only ADMS server; no inbound internet exposure |
| Webhooks (payment, WhatsApp) | Forged callbacks, replay, SSRF | Signature on raw body, event-ID dedupe, timestamp tolerance, egress allow-list |
| OTP | Brute force, SIM-swap-style replay, enumeration | §6.7; generic responses ("If this number is registered…") |
| QR | Screenshot reuse | Rotating signed QR (30 s window, device-bound key), replay cache at the edge |
| File uploads (documents, photos) | Malware, polyglots, PII leaks | Type/size allow-list, re-encode images, ClamAV scan, private bucket, presigned URLs (5 min) |
| Platform support access | Insider misuse | Owner approval, time-box ≤ 24 h, full audit, separate admin host |

### 8.2 Controls mapping

- **Identity:** Keycloak with MFA (TOTP/passkeys) required for Owner, Manager, Accountant and Platform roles; access token 5 min; refresh rotation; DPoP optional for the mobile/PWA client later.
- **Authorisation:** `@PreAuthorize` with permission + scope on every endpoint (method security), `CapabilityGate`, and RLS. Default deny. ArchUnit checks that every controller method has an authorisation annotation.
- **Data protection:**
  - TLS 1.2+ (1.3 preferred) everywhere, and mTLS inside the cluster via the service mesh (Linkerd, ASSUMPTION) or app-level TLS.
  - AES-256 at rest (managed storage encryption), plus field-level envelope encryption with KMS keys per environment, and per-tenant data keys for PII.
  - Biometric templates never leave devices (ADR-008).
- **Secrets:** Vault (or OpenBao) holds all secrets; the Ansible deploy injects them into Tomcat and Node service environments; no secrets in Git or artefacts; gitleaks in CI (ADR-020).
- **Supply chain:** CodeQL (Java, TS), OWASP Dependency-Check/Grype, Trivy (filesystem/SBOM of artefacts + IaC/Ansible), Checkov, gitleaks, CycloneDX SBOM per build, cosign blob signatures on every artefact (WARs, zone tarballs, edge JAR), verified by the Ansible deploy playbook, SLSA L2 provenance from GitHub Actions, Renovate.
- **DAST:** OWASP ZAP baseline against staging nightly; external pen test before GA.
- **Audit:** `audit` module, per-tenant hash chain (`hash = SHA-256(prev_hash ‖ canonical_json(entry))`), single writer per tenant (advisory lock), daily root hash anchored to an object-lock bucket; verification job and alert (NFR-040).
- **Incident response:** runbooks in `docs/runbooks/`; CERT-In 6 h and DPDP notification workflow; log retention 1 year archived.

---

## 9. Observability, performance and profiling (Part F)

| Signal | Implementation |
|---|---|
| Traces | OpenTelemetry (Micrometer tracing bridge in Spring Boot 4.2, OTel JS in zones and gateway, OTel Java in edge), W3C trace context propagated gateway → zone → API → edge sync; tail sampling in the collector (keep errors and slow traces) |
| Metrics | Micrometer → Prometheus: RED per endpoint, JVM, HikariCP, Modulith event publication backlog, job durations; **business metrics:** `gate_decisions_total{decision,reason,zone,offline}`, `gate_decision_latency_seconds`, `biometric_frr_total{device}`, `edge_offline_seconds`, `booking_hold_conflicts_total`, `holds_expired_total`, `payments_failed_total`, `messages_failed_total{channel}`, `licence_denials_total{gate}` |
| Logs | JSON (ECS-like) with `trace_id`, `tenant_id`, `location_id`, `correlation_id`; PII masking filter + CI log-scan test; Loki |
| Profiling | JFR continuous in staging/prod; Pyroscope Java agent (CPU, alloc, lock); JFR event `jdk.VirtualThreadPinned` alert; async-profiler on demand |
| DB | `pg_stat_statements`, auto_explain for > 200 ms queries in staging; Hibernate statistics with an **N+1 detector that fails tests** (e.g. a query-count assertion per request); Hikari pool sized for virtual threads (pool ≠ thread count; limit by DB capacity) |
| Front end | Web-vitals RUM to the collector; Lighthouse CI; React profiler for the booking grid |
| SLOs and alerts | SLOs from NFR-001–010 with multi-window burn-rate alerts; device offline > 15 min; audit chain broken; webhook backlog; event publication incomplete > 10 min; every alert links to a runbook |
| Load tests | Gatling (backend) / k6 (gateway paths) in CI against staging: morning gate rush (edge sync + cloud server-match), slot-release burst (QAS-2), month-end reports, reminder batch, webhook storm |

**Virtual threads:** enabled (`spring.threads.virtual.enabled=true`) for the API and worker. JDBC concurrency is bounded by HikariCP (e.g. 30 per pod), not by threads. Native-frame pinning is monitored through JFR.

---

## 10. Reporting architecture (Part G, ADR-011)

```mermaid
flowchart LR
  M[Module events<br/>event publication registry] --> RL[reporting listeners<br/>idempotent upserts]
  RL --> RM[(reporting schema<br/>rm_* read models)]
  RM --> MV[Materialised views<br/>daily/monthly aggregates]
  MV --> Q[jOOQ report queries<br/>RLS + location scope]
  RM --> Q
  Q --> API[/api/v1/reports/*/]
  Q --> EXP[Export jobs → Excel/PDF → object storage → signed URL]
  ARCH[(archived events<br/>completion mode ARCHIVE)] -. rebuild .-> RL
  REC[Reconciliation jobs] --> RM
  REC --> SRC[module APIs: totals of invoices,<br/>payments, vouchers, ledgers]
```

- **Read models** (examples): `rm_membership_daily`, `rm_subscription_fact`, `rm_revenue_line`, `rm_deferred_revenue`, `rm_dues_ageing`, `rm_attendance_hourly`, `rm_leave_extension`, `rm_access_exception`, `rm_voucher`, `rm_thermal_slot`, `rm_court_hour`, `rm_pool_safety`, `rm_spa_utilisation` (1.5).
- **Rebuild:** read models are rebuilt from the archived event table (Modulith `ARCHIVE` completion mode, 2-year retention), in a shadow table, then swapped.
- **Freshness:** listeners are async after commit; the dashboard tolerates ≤ 60 s (GAP-50). The dashboard query result is cached in Valkey for 30 s per tenant + location.
- **Scale:** reporting queries run on a **read replica** from M3. Heavy exports run in the worker.
- **Reconciliation:** nightly jobs compare read-model totals with source-module totals (via their public query APIs) and raise a mismatch alert. The UX shows a reconciliation badge.
- **Security:** reporting tables carry `tenant_id` + RLS, and location filters come from the user's scope; exports are tenant-scoped, encrypted and expire after 7 days.

---

## 11. Deployment and operations

> **Current target (ADR-022, PO-DIR-03, 1 Dec 2026):** no VMs for now. Everything deploys to the product owner's local Windows PC – `core.war` on Tomcat 11.0.27 (`C:\Users\user\apache-tomcat-11.0.27`) and Nginx 1.30.5 (`C:\Users\user\nginx-1.30.5`) in front of the Next.js zones – using local PowerShell deploy scripts. §11.2–11.5 below describe the **deferred** production design (ADR-020) for when hosting is chosen.

### 11.1 Environments

| Env | Purpose | Data | Deploy |
|---|---|---|---|
| dev | Shared integration of trunk | Synthetic seed + simulator | Every merge to main |
| test | Automated e2e, contract, load (nightly) | Synthetic | Nightly + on demand |
| staging | Release candidate, DAST, pen test, pilot UAT | Anonymised / synthetic only | Release branch tag |
| prod | Live (Indian provider data centre) | Real | Canary VM → rolling, approval gate |
| local | Developer machine (Windows): Tomcat 11.0.27 at `C:\Users\user\apache-tomcat-11.0.27`, Nginx 1.30.5 at `C:\Users\user\nginx-1.30.5` | Synthetic seed + simulator | WARs deployed to the local Tomcat; local Nginx routes to local zones and the gateway |

No per-PR preview environments (no Kubernetes); front-end changes are previewed locally against dev.

### 11.2 VM topology (prod) – Tomcat and Nginx at a local Indian provider (ADR-020, PO-DIR-02)

- **Hosting:** Linux VMs in an Indian data-centre provider's primary site, with a second site in another Indian city for DR. No Kubernetes. *QUESTION:* which provider (to be chosen by the product owner). Check that it offers S3-compatible storage with object lock and a Terraform provider.
- **Tiers and VMs** (private VLAN per tier; only Nginx is public):

| Tier | VMs (prod) | Runs |
|---|---|---|
| Edge | 2 (active/passive, keepalived VIP) | Nginx 1.30.x + ModSecurity/OWASP CRS: `app.<domain>` (zones, `/api`, `/auth`), `edge.<domain>` (mTLS to edge-sync API), `admin.<domain>` (platform console, IP allow-list) |
| API | 3 | Tomcat 11 + `core.war` (profile `api`), virtual-thread executor |
| Worker | 2 | Tomcat 11 + `core.war` (profile `worker`), ShedLock leaders |
| Web | 3 | Node 24 LTS, 11 Next.js zones (`output: standalone`) as systemd services, 2 instances per zone on different VMs |
| Identity | 2 | Keycloak 26.8 (Quarkus distribution) |
| Database | 3 + 1 | PostgreSQL 18 with Patroni + etcd, PgBouncer, pgBackRest; + 1 reporting replica |
| Cache | 3 (small) | Valkey 9 primary + replica + Sentinel quorum |
| Secrets | 3 (small) | Vault / OpenBao (secrets, transit keys) |
| Object storage | provider service, or 4 × MinIO | Exports, documents, invoice PDFs, audit anchors (object lock) |
| Observability | 2 | OTel Collector, Prometheus, Loki, Tempo, Pyroscope, Grafana, Unleash |
| Access | 1 | Bastion + VPN, deploy runner |

- **Tomcat standards:**
  - One application per Tomcat instance; a systemd unit runs it as a non-root user.
  - Remove the manager, host-manager, examples, docs and ROOT apps.
  - Disable AJP and the shutdown port; hide server info.
  - Use the `StandardVirtualThreadExecutor`.
  - Harden per the CIS Tomcat benchmark.
  - Access logs go as JSON to Loki; JMX goes to Micrometer.
- **Nginx standards:**
  - TLS 1.3 (1.2 allowed), HSTS, OCSP stapling and the security headers from §8 (zones set the CSP with nonces).
  - `proxy_buffering off` for SSE paths; upstream health checks.
  - Rate-limit zones for login, OTP and holds.
  - Strip incoming `X-User-Context`.
  - Harden per the CIS Nginx benchmark.
- **Provisioning:** Ansible roles for every tier (`infra/ansible`); Terraform only if the provider supports it. OS images are patched monthly through Ansible with a rolling drain.

### 11.3 Release strategy

- **Artefacts:** GitHub Actions builds `core.war`, one tarball per zone and the edge JAR. Each gets an SBOM (CycloneDX), a Trivy filesystem scan and a cosign blob signature, and is pushed to the artefact repository. The deploy playbook verifies the signatures before installing.
- **Backend:** rolling per VM.
  1. Mark the VM unhealthy in the Nginx upstream (drain).
  2. Stop Tomcat, replace the WAR, start Tomcat.
  3. Wait for actuator health, then re-add the VM.
  4. **Canary:** the first API VM runs the new version for 30 minutes under SLO watch (error rate, p95, event-publication backlog) before the rest. Feature flags reduce the blast radius per capability.
- **Zones:** each zone deploys independently, one instance at a time, by draining it in the Nginx upstream.
- **Edge gateways:** staged rollout by ring (internal → pilot → 10% → all), signed artefacts, automatic rollback on health-check failure, **N-1 protocol compatibility** of the edge-sync API.
- **Database migrations: expand → migrate → contract.**
  1. *Expand:* additive only (new columns nullable or with defaults, new tables, new indexes `CONCURRENTLY`).
  2. *Migrate:* backfill in batches via jobs; code writes both shapes during the transition.
  3. *Contract:* remove old shapes ≥ 1 release later.
  - Flyway is disabled at application start-up and runs as a pre-deploy Ansible step with the `app_owner` role. Migrations must work with N-1 code; CI checks this by running N-1 tests against the new schema.

### 11.4 Backup and DR (NFR-012)

| Item | Approach | Meets |
|---|---|---|
| PostgreSQL | Patroni HA in the primary site; pgBackRest full + incremental backups with continuous WAL archiving (PITR); streaming replica + copied backup repository in the DR site | RPO ≤ 1 h (minutes in practice) |
| Object storage | Replication to the DR site; object lock on the audit bucket | – |
| Vault | Raft snapshots every hour to the DR site | – |
| Valkey | Rebuildable (cache, sessions); sessions lost on DR → users sign in again | – |
| Keycloak DB | Same as PostgreSQL | – |
| DR runbook | Warm, small app VMs in the DR site; Ansible scales them and deploys the last released artefacts; promote the DB replica; switch DNS; edges reconnect automatically and replay queued events | RTO ≤ 4 h |
| Drills | Quarterly restore + Patroni failover drill; annual full site failover | NFR-012 |

Edge gateways keep gates working during a data-centre outage (NFR-011), so a DR event never stops member entry.

### 11.5 Cost estimate (ASSUMPTION – order of magnitude for Indian provider VM pricing; replace with real quotes)

| Item (prod, MVP to ~300 locations) | Sizing | ₹ / month (approx.) |
|---|---|---|
| Nginx edge | 2 × 2 vCPU / 4 GB | 6,000 |
| API + worker Tomcat VMs | 5 × 4 vCPU / 8–16 GB | 40,000 |
| Next.js web VMs | 3 × 4 vCPU / 8 GB | 21,000 |
| Keycloak | 2 × 2 vCPU / 4 GB | 6,000 |
| PostgreSQL HA + reporting replica | 4 × 4–8 vCPU / 32 GB + 1 TB SSD | 70,000 |
| Valkey, Vault, bastion | 7 small VMs | 14,000 |
| Object storage (1–2 TB) + backup storage | – | 10,000 |
| Observability | 2 × 4 vCPU / 16 GB + 1 TB | 14,000 |
| Bandwidth, public IPs, DDoS protection | – | 10,000 |
| DR site (warm, small) + replication | – | 40,000 |
| **Prod total** | | **≈ ₹2.35 lakh** |
| Non-prod (dev/test/staging, smaller VMs) | | ≈ ₹70,000 |
| **Per licensed location at 300 locations** | | **≈ ₹800 / month** |
| People | ≥ 1 DevOps/SRE engineer from M0 (OS, Tomcat, Nginx, PostgreSQL, Vault operations) | – |
| Edge gateway hardware (per branch, one-time) | Fanless mini-PC 4 GB/64 GB SSD + UPS | ≈ ₹20–35k (recover via onboarding fee) |

Messaging (WhatsApp/SMS) and payment-gateway fees are pass-through (NFR-081) and excluded above. Yearly provider commitments usually lower VM prices; get quotes. The per-location infrastructure cost must stay within NFR-080 (≤ 15% of the lowest tier price); the PO should check this against LQ-1 pricing.

---

## 12. Source tree and coding standards

### 12.1 Monorepo source tree

```text
/
├── CLAUDE.md · README.md · .editorconfig · .gitattributes
├── .github/workflows/           ci-backend.yml · ci-frontend.yml · ci-edge.yml · security.yml · release.yml
├── docs/                         brd, brief, prd, ux-spec, architecture, adr/, design/, epics/, stories/, qa/, security/, runbooks/, generated/
├── backend/
│   ├── settings.gradle.kts · build.gradle.kts · gradle/libs.versions.toml
│   ├── app/                      Spring Modulith application (all modules as packages)
│   ├── libs/access-rules/        pure-Java gate decision engine (shared with edge)
│   ├── libs/device-protocol/     ADMS/PUSH codec + adapter SPI
│   ├── libs/contracts/           OpenAPI 3.1 specs per module + edge-sync API + event JSON schemas
│   └── libs/test-support/        embedded PostgreSQL base, native service fixtures, synthetic data builders
├── edge-gateway/                 Spring Boot app (Gradle, uses backend/libs via composite build)
├── device-simulator/             CLI + REST control; scenario files (YAML) for BRD 5.3 cases
├── frontend/
│   ├── package.json · pnpm-workspace.yaml · turbo.json
│   ├── apps/  shell · front-desk · members-admin · billing · access-attendance · spa-sauna · arena · reports · settings-config · member-portal · platform-console
│   └── packages/  ui · api-client · auth · i18n · config · feature-* · eslint-config · tsconfig
├── infra/
│   ├── ansible/    inventories {local,dev,test,staging,prod,dr} · roles: nginx, tomcat, node-zones, postgres-patroni, valkey-sentinel, keycloak, vault, minio, observability, edge
│   ├── nginx/      config templates (zone routing, auth_request, edge mTLS, admin host, WAF)
│   ├── tomcat/     server.xml and context templates, CIS hardening, virtual-thread executor
│   ├── terraform/  only if the chosen provider has a Terraform provider
│   └── observability/  collector, dashboards (JSON), alert rules
└── tests/
    ├── e2e/        Playwright (per journey UJ-01…)
    ├── load/       Gatling + k6 scenarios
    └── contract/   consumer contracts (frontend ↔ API), edge-sync contract
```

### 12.2 Coding standards (summary – full version in `docs/standards/`, written in EPIC-00)

**Backend (Java)**
- Java 25: records for DTOs, value objects and events; sealed interfaces for state results (e.g. `GateDecision`); `var` only where the type is obvious; no Lombok.
- Domain first: aggregates enforce invariants in constructors and methods; there are no setters on domain objects; application services orchestrate; controllers are thin and implement the generated OpenAPI interfaces.
- Validation: Bean Validation on request DTOs plus domain validation; errors are thrown as typed exceptions and mapped to RFC 9457 `ProblemDetail` with stable `type` URIs (`https://errors.<domain>/<code>`) and `errors[]` per field.
- Persistence: Flyway SQL migrations per module location; no `ddl-auto`; every query is tenant-scoped; jOOQ for read-heavy queries; no lazy loading across aggregates; the N+1 detector is on in tests.
- Time: never `LocalDate.now()` without a location zone; inject `Clock`; use `BusinessCalendar`.
- Money: only the `Money` type; no `double`/`float` for amounts.
- Logging: SLF4J structured arguments; no PII; correlation IDs from MDC.
- Tests: a test per acceptance criterion; `@ApplicationModuleTest` for module integration; real PostgreSQL via embedded or local install (no H2, no Docker); property-based tests for date/money rules; PIT on `..internal.domain..`.

**Frontend (TypeScript)**
- `strict: true`, `noUncheckedIndexedAccess`; server components by default, `'use client'` only where interactive.
- Data access only through `packages/api-client`; Zod at boundaries; no `any`.
- UI only from `packages/ui`; no raw colours (tokens only); every string through i18n; a11y lint (`jsx-a11y`) + axe tests in Storybook and Playwright.

**Process**
- Trunk-based development with short-lived branches; Conventional Commits; PR template linked to the STORY ID; CODEOWNERS per module and zone; protected main.
- Required checks: build, tests, Modulith verify, ArchUnit, contract tests, Sonar quality gate, security scans, Lighthouse budgets.
- Each ADR is a Markdown file in `docs/adr/` (MADR format). A new ADR is needed for any change to module boundaries, data ownership, external providers or security posture.

---

## 13. Architecture decision records

| ADR | Title | Status |
|---|---|---|
| [ADR-001](adr/ADR-001-modular-monolith.md) | Modular monolith (Spring Modulith) instead of microservices | Proposed |
| [ADR-002](adr/ADR-002-module-boundaries.md) | Module boundaries, package layout and verification | Proposed |
| [ADR-003](adr/ADR-003-multi-tenancy-rls.md) | Multi-tenancy: shared database, schema per module, tenant_id + RLS | Proposed |
| [ADR-004](adr/ADR-004-events-outbox-broker.md) | Domain events via Modulith outbox; no broker in MVP | Proposed |
| [ADR-005](adr/ADR-005-nextjs-multi-zones.md) | Next.js multi-zones instead of Module Federation | Proposed |
| [ADR-006](adr/ADR-006-bff-auth.md) | BFF on Spring Cloud Gateway instead of Auth.js | Superseded by ADR-021 |
| [ADR-007](adr/ADR-007-keycloak.md) | Keycloak realms, organisations and member OTP login | Deferred (ADR-023) |
| [ADR-008](adr/ADR-008-biometric-matching-on-device.md) | Biometric matching on-device; no templates in the cloud | Proposed |
| [ADR-009](adr/ADR-009-edge-gateway-offline.md) | Edge gateway, access snapshot and decision modes | Proposed – SPIKE S-1 |
| [ADR-010](adr/ADR-010-money-and-time.md) | Money in paise; data-driven tax; business dates per location | Proposed |
| [ADR-011](adr/ADR-011-reporting-store.md) | Reporting: event-fed read models in PostgreSQL | Proposed |
| [ADR-012](adr/ADR-012-api-versioning-contract-first.md) | REST /api/v1, OpenAPI contract-first, RFC 9457 | Proposed |
| [ADR-013](adr/ADR-013-licensing-capability-gate.md) | Licensing and the three-gate capability check | Accepted |
| [ADR-014](adr/ADR-014-reservations-exclusion-constraints.md) | Reservations via PostgreSQL exclusion constraints | Proposed |
| [ADR-015](adr/ADR-015-valkey.md) | Valkey instead of Redis | Deferred (ADR-023) |
| [ADR-016](adr/ADR-016-cloud-region-residency.md) | Cloud, India regions and data residency | Superseded by ADR-020 |
| [ADR-017](adr/ADR-017-platform-console-host.md) | Platform console as a separate zone and host | Accepted |
| [ADR-018](adr/ADR-018-no-shared-server-cache-tenant-data.md) | No Next.js server caching of tenant or user data | Proposed |
| [ADR-020](adr/ADR-020-tomcat-nginx-vm-deployment.md) | Deployment on Tomcat and Nginx VMs at a local Indian provider | Accepted (PO-DIR-02) |
| [ADR-021](adr/ADR-021-backend-hosted-session-no-gateway.md) | No separate gateway – backend hosts login and sessions behind Nginx | Accepted |
| [ADR-022](adr/ADR-022-local-pc-deployment-for-now.md) | Deploy to the product owner's local PC for now – no VMs | Accepted (PO-DIR-03) |
| [ADR-023](adr/ADR-023-no-keycloak-no-tls-for-now.md) | No Keycloak, no TLS and no Valkey for now – backend-owned login on localhost | Accepted (PO-DIR-04) |

---

## 14. Implementation readiness

See [implementation-readiness.md](implementation-readiness.md). **Summary: CONCERNS.**
- EPIC-00 (engineering foundation) can start once the PRD and UX spec are approved.
- Five technical spikes and several business sign-offs block specific later epics.

---
*Change log:* v0.1 (30 Nov 2026) – first draft by the Architect agent. v0.2 (1 Dec 2026) – deployment changed to Tomcat 11 + Nginx on VMs at a local Indian provider (PO-DIR-02, ADR-020); no separate gateway – backend hosts login and sessions (ADR-021); no Docker/Kubernetes; plain PostgreSQL.
