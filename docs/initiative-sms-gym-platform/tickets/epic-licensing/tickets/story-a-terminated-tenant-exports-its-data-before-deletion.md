---
id: 5
type: story
title: "A terminated tenant exports its data before deletion"
parent: epic-licensing
covers: [R5]
after: [3]
refined: true
hitl: false
risk: medium
---

# A terminated tenant exports its data before deletion

## Description

When a tenant is terminated, its Owner can take a full copy of its data during the export window. Each module adds its own data to the export through one export interface; later epics add members, subscriptions, invoices and bookings. When the window ends, data is deleted except legally retained financial and audit records. Nothing is deleted early, which keeps LIC-P3.

## Requirements

1. **Export window opens on termination** (R5 / FR-015)
   **Given** FitZone's licences become Terminated today
   **When** the Owner signs in
   **Then** the Owner can start a data export and sees the window's last day, `licence.exportWindow.days` from today.

2. **Export holds every contributor's data** (R5 / FR-015)
   **Given** two registered test export contributors with FitZone data
   **When** the Owner runs the export on day 1
   **Then** the download holds both contributors' data for FitZone
   **And** it holds no data of any other tenant.

3. **Incomplete exports are not passed off as complete** (R5 / FR-015)
   **Given** one contributor fails during the export
   **When** the export finishes
   **Then** the Owner sees that the export is incomplete and which part is missing, and can run it again.

4. **Export can be repeated in the window** (R5 / FR-015)
   **Given** the Owner exported on day 1
   **When** they export again on day 20
   **Then** a new complete export is produced.

5. **Nothing is deleted inside the window** (R5 / FR-008, FR-015, LIC-P3)
   **Given** the window lasts 30 days
   **When** the deletion run checks FitZone on the last day of the window
   **Then** no FitZone data is deleted.

6. **Deletion after the window** (R5 / FR-015)
   **Given** the window has ended
   **When** the deletion run completes
   **Then** test contributor data for FitZone is gone
   **And** records marked as legally retained (financial records and the audit log) remain.

7. **No export after the window** (R5 / FR-015)
   **Given** the window has ended
   **When** the Owner tries to start an export
   **Then** it is refused with a message that the export window has closed.

8. **Deletion is safe to repeat** (R5 / FR-015)
   **Given** a deletion run stopped part way
   **When** it runs again
   **Then** it finishes the remaining deletion without error and without touching retained records.

9. **Deletion is audited** (R5 / FR-014; initiative C10)
   **Given** the deletion run for FitZone
   **When** it completes
   **Then** the audit log records the tenant, the window end date, the time of deletion and which data was deleted or retained.

10. **Only the Owner exports** (R5 / FR-015)
    **Given** a Branch Manager, an Accountant and a Platform Admin
    **When** each tries to start or download FitZone's termination export
    **Then** each is refused with a permission error.

11. **Download stays with the tenant** (R5 / FR-015; initiative C4)
    **Given** an export link for FitZone
    **When** someone signed in to another tenant, or not signed in, opens it
    **Then** the download is refused.

12. **Sensitive data never leaves** (R5 / initiative C11)
    **Given** any termination export
    **When** it is opened
    **Then** it holds no biometric templates and no full Aadhaar numbers.

13. **Other tenants are untouched** (R5 / initiative C4)
    **Given** FitZone is terminated and Serene Spa is active
    **When** the deletion run removes FitZone data
    **Then** all Serene Spa data is unchanged.

## Constraints

| Config key | Default | Use here |
|---|---|---|
| `licence.exportWindow.days` | 30 | Window length; allowed 7–90 |

- Retention of financial and audit records follows the data lifecycle table in architecture §5.4.

## Boundaries

- Touch point: later epics each add their contributor to the export interface (members, subscriptions, invoices, bookings) and mark which of their records are legally retained. This story ships the interface and test contributors.
- Touch point: the Terminated state and its timing come from story 3.
- Biometric template deletion on devices stays with epic-devices-edge.
- Must not change: per-member DPDP export and erasure in epic-members-consent.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-licensing/epic-licensing.md, Requirements R5
- prd — docs/prd.md, §4.1 FR-008, FR-014, FR-015; §6.1
- prd — docs/product-packaging-and-licensing.md, §4.2 Terminated row and LIC-P3, §7 LQ-11
- architecture — docs/architecture.md, §5.4 data lifecycle and retention
- glossary — docs/domain-glossary.md, §9a

## Notes

- Open question: is termination per tenant or per licence? If one location or one line ends, does its data follow this window or LIC-P3's read-only rule for removed lines?
- Open question: export file format (FR-015 names the content, not the format).
- Open question: no ux-spec screen hosts the termination export; where does the Owner start and download it?
- Open question: no PRD §7 permission covers a tenant termination export; these criteria assume Owner only.
- Open question: is the Owner told before the window closes, and by which channel?
- Test levels: unit (window dates), module (export and deletion runs with test contributors, failure and rerun), E2E Playwright (Owner export flow), security negative tests per role and per tenant.
- Definition of Done: build prompt Part D (epic constraint C12).
