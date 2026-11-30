---
id: 4
type: story
title: "Above-limit requests go to approval and nobody approves their own"
parent: epic-identity-rbac-audit
covers: [R3]
after: [3, 5]
refined: true
hitl: false
risk: medium
---

# Above-limit requests go to approval and nobody approves their own

## Description

When a staff user asks for more than their role's approval limit, the request becomes an approval task for the next role up, shown in the approvals inbox. The approver approves or rejects with a comment, nobody can approve their own request, and an Owner who approves their own request must give a reason. Until goodwill and refunds exist, this is proven with the sample approvable action from the test harness (epic Decision).

## Requirements

1. **An above-limit request creates an approval task** (R3 / FR-044)
   **Given** a Manager at location A and the sample action with a Manager limit of 15
   **When** the Manager requests 20
   **Then** a task appears in the Owner's approvals inbox with the requester, location, amount against the limit and the reason
   **And** the Manager sees the request as waiting, with who must approve it.

2. **A request within the limit needs no approval** (R3 / FR-044)
   **Given** the same Manager limit of 15
   **When** the Manager requests 15, and then 10
   **Then** both are applied at once and no approval task is created.

3. **A Receptionist's request goes to the Manager of that location** (R3 / FR-044)
   **Given** a Receptionist at location A asking above the reception limit
   **When** the request is submitted
   **Then** the task appears in the inbox of location A's Manager
   **And** it does not appear for a Manager of location B.

4. **The approver approves with a comment** (R3 / FR-044)
   **Given** a pending task in the Owner's inbox
   **When** the Owner approves it with a comment
   **Then** the sample action is applied with the approved amount
   **And** the requester sees the request as approved, with the comment.

5. **The approver rejects with a comment** (R3 / FR-044)
   **Given** a pending task
   **When** the approver rejects it with a comment
   **Then** nothing is applied
   **And** the requester sees the request as rejected, with the comment.

6. **Nobody approves their own request** (R3 / FR-045)
   **Given** a Manager who also holds `approval.decide`
   **When** they open the inbox with their own pending request
   **Then** the request is listed but cannot be approved or rejected
   **And** approving it through the API is refused with 403.

7. **Owner self-approval needs a reason** (R3 / FR-045)
   **Given** an Owner whose own request is above a limit and has no higher role
   **When** they approve it without a reason
   **Then** the approval is refused with a validation message
   **And** with a reason it is approved and marked as an Owner self-approval for the weekly summary.

8. **The limit is checked on the server** (R3 / FR-044)
   **Given** a Receptionist above their limit
   **When** they call the API directly, skipping the screen
   **Then** the request still becomes an approval task and is not applied.

9. **A Manager decides only what their permission allows** (R3 / FR-044)
   **Given** a Manager with `approval.decide` for location A
   **When** they try to decide another Manager's request, or a Receptionist request from location B
   **Then** the first is refused and the second answers 404.

10. **Roles without approval.decide cannot decide** (R3 / FR-044)
    **Given** a Receptionist, a Trainer and an Accountant
    **When** each calls the approve endpoint for a pending task
    **Then** each is refused with 403.

11. **Two decisions at once give one result** (R3 / FR-044)
    **Given** one pending task open for two approvers
    **When** both decide at the same moment, or one approver submits twice
    **Then** exactly one decision is recorded
    **And** the other approver sees that the task was already decided.

12. **Every request and decision is audited** (R3, R4 / FR-044, FR-045, FR-047)
    **Given** the requests and decisions above
    **When** the Owner searches the audit log
    **Then** each request, approval, rejection and Owner self-approval is there with requester, approver, amount, limit and reason or comment.

13. **The approvals inbox meets the accessibility rules** (R3 / NFR-050, NFR-051; epic C13)
    **Given** the approvals inbox in English and Hindi, with tasks and with none
    **When** it is run through the automated accessibility check and used by keyboard only
    **Then** there are no violations, approve and reject work by keyboard, the empty state explains why it is empty, and the waiting chip names the approver in text.

## Constraints

| Permission | Roles (scope) | Limit |
|---|---|---|
| `approval.decide` | OWN (T); MGR (L, for REC requests) | SoD: not own request |

| Config key | Default | Level |
|---|---|---|
| `goodwill.limitDays.manager` | 15 (cumulative per term) | T |
| `discount.limit.reception` / `.manager` | 10% / 25% | T |
| `refund.limit.manager` | ₹5,000 | T |

- Approval limits are tenant configuration (PRD §6), never code; the sample action reads its limit the same way.

## Boundaries

- Touch point: roles and the permission check from 2.3 — used, must not change.
- Touch point: audit log from 2.5 — receives the approval events.
- Goodwill, discounts, refunds, price overrides and fee waivers use this approval flow in their own epics (epic-subscriptions for goodwill); the cumulative goodwill limit is checked there.
- Support-access approval reuses the inbox in 2.6.
- Notifications to the approver or requester belong to the notifications epic.
- The weekly summary itself is not built here.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-identity-rbac-audit/epic-identity-rbac-audit.md, Requirements R3; Notes (sample approvable action)
- prd — docs/prd.md, §4.3 FR-044, FR-045, FR-047; §5.6 NFR-050, NFR-051; §6.4, §6.7 limit keys; §7.1, §7.2
- architecture — docs/architecture.md, §4.4 identity-access (ApprovalService, approval invariants); §4.5 ApprovalRequested and ApprovalDecided events
- design — docs/ux-spec.md, §4.3 SCR-SH-04 Approvals inbox; §4.1 Global state patterns (Approval pending, Conflict, Empty); §5.3 Accessibility
- design — docs/design/DESIGN.md, Colors (status with icon and text)
- glossary — docs/domain-glossary.md, Approval limit, Segregation of duties (SoD)
- standards — docs/bmad-build-prompt.md, Part D

## Notes

- Open question: is the comment mandatory on approve, on reject, or on neither (the inbox spec says "with comment" only)?
- Open question: where and to whom the weekly summary of Owner self-approvals is sent; this story only marks the entries.
- Open question: what happens to a pending task when the limit changes or the approver loses the permission before deciding.
- Open question: where a Receptionist's request goes when the location has no Manager (PRD §7 says "usually OWN").
- Test levels: unit, module, contract, end to end (request to decision), security negative tests per role, concurrency test.
- Definition of Done: build prompt Part D (epic constraint C12).
