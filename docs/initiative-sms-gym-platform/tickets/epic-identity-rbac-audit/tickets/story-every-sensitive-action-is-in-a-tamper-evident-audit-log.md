---
id: 5
type: story
title: "Every sensitive action is in a tamper-evident audit log"
parent: epic-identity-rbac-audit
covers: [R4]
after: [2, '1.6']
refined: true
hitl: false
risk: high
---

# Every sensitive action is in a tamper-evident audit log

## Description

Modules publish auditable events, and the audit module writes them into an append-only log, hash-chained per tenant, that names customers only by a pseudonymous id. Owners search and export the log, Managers read their own locations, and a daily check raises an alert when the chain is broken. This gives every later story one place to prove who did what (R4).

## Requirements

1. **An auditable action is recorded in full** (R4 / FR-047)
   **Given** a Manager at location A performing an auditable action with a reason
   **When** the action is saved
   **Then** one audit entry holds who, what, when, before and after values, location, device or IP and the reason.

2. **Entries carry no member PII** (R4 / FR-048, NFR-035)
   **Given** an auditable change to a member record
   **When** its audit entry is read
   **Then** the member appears only as a pseudonymous id
   **And** mobile, ID number and health values are not in the before or after values.

3. **Each action type in this epic is covered by a test** (R4 / FR-047, NFR-041)
   **Given** every auditable action type that exists when this story is done (including those of 2.2 and 2.3 when built)
   **When** the coverage tests run
   **Then** each action type has a test that performs it and finds its entry
   **And** stories built later (2.4, 2.6 and other epics) add their own coverage tests the same way.

4. **The log cannot be changed through the application** (R4 / FR-047, NFR-040)
   **Given** existing audit entries
   **When** the application's database role tries to update or delete one
   **Then** the database refuses it.

5. **The chain is kept per tenant** (R4 / FR-047)
   **Given** entries written for tenant X and tenant Y at the same time
   **When** each tenant's chain is verified
   **Then** both chains are valid and neither contains the other tenant's entries.

6. **Concurrent writes keep the chain valid** (R4 / FR-047)
   **Given** many auditable actions in one tenant at the same moment
   **When** the chain is verified
   **Then** it is valid, with no gap and no fork.

7. **The same event delivered twice is recorded once** (R4 / FR-047)
   **Given** an auditable event delivered a second time
   **When** the audit module handles it
   **Then** there is still exactly one entry for it.

8. **A direct edit is detected and alerted within 1 hour** (R4 / FR-051, NFR-040)
   **Given** an audit row edited directly in the database with an owner-level account
   **When** the verification job next runs
   **Then** it reports the broken chain at that entry
   **And** an alert with a runbook link fires within 1 hour of the run.

9. **Deleted recent entries are detected** (R4 / FR-051, NFR-040)
   **Given** the last entries of a day removed directly in the database
   **When** the verification job compares the chain with that day's anchored root hash
   **Then** it reports the mismatch and the alert fires.

10. **An intact chain passes every day** (R4 / NFR-040)
    **Given** no tampering
    **When** the daily verification job runs
    **Then** it passes, records its run, and the day's root hash is stored in write-once storage.

11. **The Owner searches the log** (R4 / FR-048)
    **Given** an Owner on the audit log screen
    **When** they filter by user, action, location and date range
    **Then** only matching entries of their tenant are shown
    **And** a filter with no match shows the active filters and a clear-filters action.

12. **The Owner exports a filtered range** (R4 / FR-048)
    **Given** an Owner with a filter set
    **When** they export it
    **Then** the file holds exactly the filtered entries
    **And** the export itself is recorded in the audit log.

13. **A Manager reads only their locations** (R4 / FR-048)
    **Given** a Manager of location A
    **When** they search the audit log, or request an entry of location B by id
    **Then** they see only location A entries, have no edit action, and get 404 for location B.

14. **Other roles cannot read the log** (R4 / FR-048)
    **Given** a Receptionist, a Trainer, an Accountant and a Platform Admin without support access
    **When** each calls the audit search or export endpoint
    **Then** each is refused with 403.

15. **The audit screen meets the accessibility rules** (R4 / NFR-050, NFR-051; epic C13)
    **Given** the audit log screen in English and Hindi
    **When** it is run through the automated accessibility check and used by keyboard only
    **Then** there are no violations, filters and export work by keyboard, and the results table scrolls in its own region at narrow widths.

## Constraints

| Permission | Roles (scope) | Limit |
|---|---|---|
| `audit.view` | OWN (T); MGR (L, read) | – |

- Retention is 7 years (FR-048, NFR-032).
- Exports that take longer than 10 s run in the background (NFR-004).

## Boundaries

- Touch point: dev environment alerting from 1.6 — used for the tamper alert; owner: epic-engineering-foundation.
- Touch point: auditable events from other modules — each epic adds its own action types and coverage tests (NFR-041).
- Erasure keeping the pseudonymous id while PII is removed belongs to epic-members-consent.
- Licence changes in the audit log are checked in epic-licensing.
- The audit tab on Member 360 belongs to the members epics.
- Must not change: masking and location scope from 2.2.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-identity-rbac-audit/epic-identity-rbac-audit.md, Requirements R4
- prd — docs/prd.md, §4.3 FR-047, FR-048, FR-051; §5.1 NFR-004; §5.4 NFR-032, NFR-035; §5.5 NFR-040, NFR-041; §5.7 NFR-063; §7.2 `audit.view`
- architecture — docs/architecture.md, §4.4 audit; §4.5 auditable events; §8.2 Controls mapping (Audit)
- architecture — docs/adr/ADR-003-multi-tenancy-rls.md
- design — docs/ux-spec.md, §2.5 settings-config sitemap (SCR-SE-14 Audit log); §4.1 Global state patterns (Empty – filtered, Loading > 3 s); §5.3 Accessibility
- design — docs/design/DESIGN.md, Typography, Components
- glossary — docs/domain-glossary.md, Audit log
- standards — docs/bmad-build-prompt.md, Part D, Part E (Audit)

## Notes

- Open question: may a Manager export the audit log for their locations? FR-048 says "read-only" for Managers, while `audit.view` reads "view and export".
- Open question: the export file format is not set in the sources.
- Extra check: run the tamper test in the dev environment against a real alert route, not only in a test, and record the time from edit to alert.
- Test levels: unit, module, contract, end to end (search and export), security negative tests per role, tamper and concurrency tests.
- Definition of Done: build prompt Part D (epic constraint C12).
