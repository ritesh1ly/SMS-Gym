---
id: 3
type: story
title: "Licence states restrict the back office but never paid members or safety"
parent: epic-licensing
covers: [R3, R7]
after: [2]
refined: true
hitl: false
risk: high
---

# Licence states restrict the back office but never paid members or safety

## Description

Each licence moves through Trial, Active, Grace, Restricted, Suspended and Terminated on schedule or by Platform Admin override. The back office narrows with each state, and the Owner and Manager see why. Paid entry, safety functions, payments and data stay protected by the never-block rules. Lines added or removed follow the timing rules so members keep what they paid for.

## Requirements

Criteria 1–7 use a test capability set at one location: a normal read, a normal write, a safety-exempt action, a paid-entry-exempt action and a payments-exempt action.

1. **Trial, Active and Grace allow everything** (R3 / FR-007, LIC-08)
   **Given** the licence is in Trial, Active or Grace
   **When** each action in the test set is called
   **Then** all of them succeed.

2. **Restricted is read-only except payments and renewals** (R3 / FR-007)
   **Given** the licence is Restricted
   **When** each action in the test set is called
   **Then** the normal write is refused with problem type `capability-not-available` and gate `STATE`
   **And** the normal read, a renewal, and the safety, paid-entry and payments actions succeed.

3. **Suspended allows paid entry and safety only** (R3 / FR-007, FR-008)
   **Given** the licence is Suspended
   **When** each action in the test set is called, and a new sale or booking is attempted
   **Then** the paid-entry action for a valid paid subscription and the safety action succeed
   **And** the normal write, new sales and new bookings are refused
   **And** the Owner can still sign in to pay and start a data export.

4. **Terminated ends paid entry** (R3 / FR-008, LIC-P1)
   **Given** the licence is Terminated
   **When** the paid-entry action is called for a member with a valid paid subscription
   **Then** it is refused, because the paid-entry exemption holds only until Terminated.

5. **Paid entry is never blocked before Terminated** (R3 / FR-008, LIC-P1)
   **Given** a member with a valid paid subscription
   **When** the licence is in each state from Trial to Suspended
   **Then** the paid-entry action allows the member in every one of them.

6. **Safety is never blocked** (R3 / FR-008, LIC-P2)
   **Given** the safety action stands for lifeguard gate, pool safety close, incident logging, sauna timer and fail-safe exit
   **When** the licence is in each state from Trial to Suspended
   **Then** the safety action succeeds in every one, and safety screens never show a licence lock.

7. **No data is deleted or hidden before the export window ends** (R3 / FR-008, LIC-P3)
   **Given** records exist for the test capability
   **When** the licence moves through every state up to Terminated
   **Then** the records stay readable by the Owner in every state before Terminated, and none are deleted.

8. **Timed transitions** (R3 / FR-004)
   **Given** default config and a licence entering Grace on 1 Mar
   **When** the daily transition run passes each period end
   **Then** the licence moves to Restricted after `licence.grace.days`, to Suspended after `licence.restricted.days`, and to Terminated after `licence.suspendedNotice.days`
   **And** a Trial licence ends after `licence.trial.days`.

9. **Transition boundary at midnight** (R3 / FR-004)
   **Given** a Grace period ending at the end of 15 Mar
   **When** a normal write is called at 23:59 on 15 Mar and at 00:01 on 16 Mar, location time
   **Then** the first succeeds and the second is refused with gate `STATE`.

10. **Transitions run once** (R3 / FR-004)
    **Given** the transition run has already moved a licence today
    **When** the run is repeated, or two runs overlap
    **Then** the licence moves only once and only one audit entry and one event exist.

11. **Payment returns the licence to Active** (R3 / FR-004)
    **Given** licences in Grace, Restricted and Suspended
    **When** payment is recorded for each, plus reactivation for the Suspended one
    **Then** each licence becomes Active and the back office is full again within 5 minutes.

12. **Platform Admin override** (R3 / FR-004; PRD §7 `platform.licence.override`)
    **Given** an Active licence
    **When** a Platform Admin moves it to Grace on SCR-PC-03
    **Then** the state changes at once and the audit log records actor, from state, to state and time.

13. **Only allowed transitions** (R3 / FR-004)
    **Given** a Terminated licence
    **When** anyone, including a Platform Admin, tries to move it to Active
    **Then** the change is refused and the state stays Terminated.

14. **Override permission denied** (R3 / PRD §7)
    **Given** a Platform Sales user and a tenant Owner
    **When** either calls the state override
    **Then** the call is refused with a permission error and the state does not change.

15. **Every transition is audited and emitted** (R3, R7 / FR-014, LIC-P4; PRD §10.2)
    **Given** any timed or override transition
    **When** it is applied
    **Then** one audit entry and one `licence.changed` event are written, with line or add-on, tier, from state, to state, tenant id, location id, occurred-at (UTC) and actor role, and no personal data.

16. **Owner and Manager banners** (R3 / FR-007; UX §2.2, §2.4)
    **Given** a licence in Grace, Restricted or Suspended at Andheri
    **When** the Owner, a Branch Manager and a Receptionist open any back-office screen at Andheri
    **Then** the Owner and Manager see the licence banner (amber for Grace with the pay-by date, red with a pay action for Restricted); the Receptionist sees no banner
    **And** the Restricted banner cannot be dismissed.

17. **Locked actions explain themselves** (R3 / FR-007; UX §2.4)
    **Given** the licence is Restricted
    **When** staff open a screen with write actions
    **Then** those actions show a lock icon with a tooltip that says why, except payment and renewal actions, which stay active.

18. **Trial shows days left** (R3 / FR-004; SCR-SE-04)
    **Given** a Trial licence with 5 days left
    **When** the Owner opens SCR-SE-04
    **Then** the row shows the Trial state chip and 5 days left.

19. **Adding a line takes effect at once** (R3 / FR-011)
    **Given** Andheri has Gym only
    **When** a Platform Admin adds the Thermal add-on today
    **Then** Thermal passes the licensed gate within 5 minutes, without waiting for the next billing period.

20. **Removing a line waits for the period end** (R3 / FR-011)
    **Given** Andheri's Thermal licence is removed mid-period with a member holding a Thermal subscription and a future booking
    **When** the billing period ends
    **Then** until that day Thermal works as before; from then on new Thermal sales and bookings are refused
    **And** the existing subscription and booking run to their end, and Thermal records stay visible read-only with no create actions.

## Constraints

| Permission | Roles | Use here |
|---|---|---|
| `platform.licence.override` | Platform Admin (audited) | Manual state change |
| `tenant.licence.view` | Owner (tenant); Branch Manager (locations, read) | Banners and state chips |

| Config key | Default | Use here |
|---|---|---|
| `licence.trial.days` | 30 | Trial length |
| `licence.grace.days` | 15 | Grace length; settable per tenant contract |
| `licence.restricted.days` | 15 | Restricted length; settable per tenant |
| `licence.suspendedNotice.days` | 30 | Suspended to Terminated |

- Exemptions are declared per action as safety, paid entry or payments, and are checked in review.

## Boundaries

- Touch point: real gate entry, lifeguard gate and sauna timer actions come with later epics; they declare the exemptions this story enforces.
- Touch point: the export window and deletion after Terminated belong to story 5.
- Edge snapshot licence state and offline whitelist behaviour are applied in epic-access-control.
- Licence invoicing stays outside the platform in MVP; native invoicing is Phase 2 (FR-018).
- Licence dashboard and self-service upgrade belong to epic-licence-ops-corporate.
- Must not change: the three-gate order and problem types from story 2.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-licensing/epic-licensing.md, Requirements R3, R7
- prd — docs/prd.md, §4.1 FR-004, FR-007, FR-008, FR-011, FR-014; §6.1; §7.2; §10.2 `licence.changed`
- prd — docs/product-packaging-and-licensing.md, §4.2 licence lifecycle and LIC-P1–P4, §4.3, §5 LIC-08
- architecture — docs/architecture.md, §6.8 never-block exemptions and gate `STATE`
- architecture — docs/adr/ADR-013-licensing-capability-gate.md
- design — docs/ux-spec.md, §2.2 licence state banner, §2.4 licence-aware UX rules, §4.1 licence error pattern, SCR-SE-04, SCR-PC-03, §5.2 LicenceBanner and StatusChip
- design — docs/design/DESIGN.md, Colors (status colours with icon and label)
- glossary — docs/domain-glossary.md, §9a

## Notes

- Open question: LQ-7 — with an external billing tool, how do "invoice overdue" and "paid" reach the platform? Platform Admin override is the only path these criteria assume.
- Open question: the packaging diagram has an Expired state when a trial ends unpaid, but FR-004 and the §4.2 table do not; what are back office, gate and data rules in Expired?
- Open question: does the payments exemption still apply in Suspended, where §4.2 lets only the Owner pay and export?
- Open question: can non-Owner staff sign in and read in Suspended?
- Open question: do safety functions stay on after Terminated? LIC-P2 has no end, the epic's Done when says every state, but §4.2 turns the gate off.
- Open question: are timed transitions judged in the location's time zone? Criterion 9 assumes so.
- Open question: can an override skip states (for example Active straight to Suspended), or only follow the lifecycle diagram?
- Test levels: unit (state machine and exemption rules), module (per-state test with the test capability set), E2E Playwright (banners and locks for Owner, Manager, Receptionist), security negative tests per role.
- Definition of Done: build prompt Part D (epic constraint C12).
- Extra check: run the full per-state matrix (six states × five test actions) as one table-driven test and keep it as the regression for every later epic.
