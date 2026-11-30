---
type: epic
title: "Notifications and OTP (EPIC-10)"
parent: initiative-sms-gym-platform
covers: ["R5"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: medium
---

# Notifications and OTP (EPIC-10)

## Description

Purpose-bound OTPs and event-driven messages reach people by WhatsApp, DLT SMS, e-mail or push within consent, quiet hours and throttles.

## Outcome

People receive OTPs and the right messages on the right channel, legally and within budget.

## Done when

- OTP issue/verify/consume meets the rules in FR-260 (validity, attempts, resend, lockout) with single-use purpose-bound proofs.
- WhatsApp authentication template first with DLT SMS fallback works end to end in sandbox, then live once registrations exist.
- DLT and WhatsApp templates are managed per tenant in English and Hindi; marketing is blocked without consent and for under-18s.
- Expiry reminders follow the configured schedule and stop on renewal; delivery is tracked with fallback for critical messages.
- Message usage is metered per location (feeds licensing).

## Boundaries

- Messages triggered by subscription, leave, thermal and arena events are wired by those epics using this epic's API.
- Campaigns belong to epic-crm-retention (1.5).

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R5
- prd — docs/prd.md, PRD §4.11 FR-260–270; architecture §6.7; research §5
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 3 because: tenant templates and configuration resolver
