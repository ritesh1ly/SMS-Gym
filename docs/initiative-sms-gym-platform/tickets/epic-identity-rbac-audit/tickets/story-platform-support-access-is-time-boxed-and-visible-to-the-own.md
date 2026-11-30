---
id: 6
type: story
title: "Platform support access is time-boxed and visible to the Owner"
parent: epic-identity-rbac-audit
covers: [R5]
after: [4, 5]
refined: true
hitl: false
risk: medium
---

# Platform support access is time-boxed and visible to the Owner

## Description

A Platform Admin asks for access to one tenant through the API, and the tenant's Owner approves or rejects it in the approvals inbox. Approved access is limited in time, ends by itself, and every action taken with it is in the audit log where the Owner can see it. The console screen for these requests comes later with epic-licensing story 4.1.

## Requirements

1. **A Platform Admin requests access** (R5 / FR-049)
   **Given** a Platform Admin signed in to the platform realm with MFA
   **When** they request access to the seeded tenant with a reason and a duration of 4 hours
   **Then** a pending support-access request appears in that tenant Owner's approvals inbox with requester, reason and duration.

2. **The duration cannot pass the maximum** (R5 / FR-049)
   **Given** `platform.supportAccess.maxHours` is 24
   **When** a Platform Admin requests 25 hours
   **Then** the request is refused with a validation message.

3. **No access before approval** (R5 / FR-049)
   **Given** a pending request
   **When** the Platform Admin calls a tenant endpoint for that tenant
   **Then** the request is denied and no member data is returned.

4. **The Owner approves and access works for that tenant only** (R5 / FR-049)
   **Given** a pending request for tenant X
   **When** the Owner of tenant X approves it
   **Then** the Platform Admin can read tenant X data until the end time
   **And** calls for tenant Y are still denied.

5. **The Owner rejects** (R5 / FR-049)
   **Given** a pending request
   **When** the Owner rejects it with a comment
   **Then** the Platform Admin has no access and sees the request as rejected.

6. **Access ends by itself at expiry** (R5 / FR-049)
   **Given** approved access with an end time
   **When** the first request after the end time arrives
   **Then** it is denied, with no manual step by anyone.

7. **Only the Owner approves** (R5 / FR-049)
   **Given** a pending support-access request
   **When** a Manager, a Receptionist or an Accountant of that tenant tries to approve it
   **Then** each is refused with 403.

8. **Only a Platform Admin can request** (R5 / FR-049)
   **Given** a Platform Sales user and a tenant Owner
   **When** each calls the support-access request endpoint
   **Then** each is refused with 403.

9. **Every support action is audited and visible to the Owner** (R5, R4 / FR-049, FR-047)
   **Given** approved access used to read two member records
   **When** the Owner opens the audit log and filters for support access
   **Then** the request, the approval, each read and the expiry are listed with the Platform Admin's identity, time and reason.

10. **Emergency break-glass is time-boxed and audited** (R5 / FR-049)
    **Given** the emergency break-glass path is used without prior Owner approval
    **When** the access is granted
    **Then** it ends by itself within `platform.supportAccess.maxHours`
    **And** it is in the audit log, marked as break-glass, and shown to the Owner.

11. **Support access never mixes with a tenant session** (R5 / FR-049)
    **Given** a Platform Admin with approved access
    **When** they act on tenant X
    **Then** they do so through the platform host and session, never through a tenant staff login
    **And** no tenant role or permission is added to their account.

12. **The inbox shows support requests accessibly** (R5 / NFR-050, NFR-051; epic C13)
    **Given** a support-access request in the approvals inbox in English and Hindi
    **When** it is run through the automated accessibility check and used by keyboard only
    **Then** there are no violations, and requester, duration and end time are readable as text, with times in the location time zone.

## Constraints

| Permission | Roles (scope) | Limit |
|---|---|---|
| `platform.supportAccess.request` | PA | Owner approval |
| `approval.decide` | OWN (T) for support access | – |

| Config key | Default | Level | Validation |
|---|---|---|---|
| `platform.supportAccess.maxHours` | 24 | P | 1–72 |

- Platform roles never see member PII except through approved support access (PRD §7.1).
- Platform permissions are never assignable to tenant roles (ADR-017).

## Boundaries

- Touch point: approvals inbox and SoD from 2.4 — reused for the Owner's decision, must not change.
- Touch point: audit log from 2.5 — receives every support action.
- The console screen for requesting and viewing support access belongs to epic-licensing 4.1.
- Must not change: masking, location scope and tenant isolation from 2.2.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-identity-rbac-audit/epic-identity-rbac-audit.md, Requirements R5
- prd — docs/prd.md, §4.3 FR-047, FR-049; §5.6 NFR-050, NFR-051, NFR-054; §6.1 `platform.supportAccess.maxHours`; §7.1, §7.2
- architecture — docs/architecture.md, §8.1 Trust boundaries (Platform support access)
- architecture — docs/adr/ADR-007-keycloak.md
- architecture — docs/adr/ADR-017-platform-console-host.md
- design — docs/ux-spec.md, §4.3 SCR-SH-04 Approvals inbox; §2.5 settings-config sitemap (SCR-SE-14 Audit log); §2.1 Zones (platform-console); §5.3 Accessibility
- design — docs/design/DESIGN.md, Colors (status with icon and text)
- glossary — docs/domain-glossary.md, Support access
- standards — docs/bmad-build-prompt.md, Part D, Part E (Identity & access)

## Notes

- Open question: FR-049 caps support access at 24 h, but PRD §6.1 lets `platform.supportAccess.maxHours` go up to 72. Which wins?
- Open question: the sources do not say who may trigger emergency break-glass, who approves it afterwards, or how the Owner is told.
- Open question: does the time box start at the request or at the Owner's approval, and can the Owner end access early?
- Open question: is the Owner notified of a new request outside the inbox?
- Test levels: unit, module, contract, end to end (request, approve, expire), security negative tests per role.
- Definition of Done: build prompt Part D (epic constraint C12).
