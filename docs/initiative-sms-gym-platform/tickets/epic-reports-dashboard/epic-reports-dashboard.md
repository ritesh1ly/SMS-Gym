---
type: epic
title: "Reporting and dashboards – MVP scope (EPIC-17)"
parent: initiative-sms-gym-platform
covers: ["R14"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: medium
---

# Reporting and dashboards – MVP scope (EPIC-17)

## Description

The Owner dashboard and the MVP report set run from event-fed read models, filter and export, and reconcile with source ledgers.

## Outcome

The Owner sees today's business and month-end numbers they can trust.

## Done when

- Owner dashboard ≤ 60 s stale and < 3 s at 50k members (NFR-004).
- MVP reports (membership, renewals, revenue, deferred revenue, collections, attendance, leave/extension, access exceptions, day-wallet, staff) filter, export and schedule.
- Nightly reconciliation compares report totals with source ledgers.

## Boundaries

- Thermal, arena and pool reports are delivered by epics 15–17.
- P&L, cohorts and cross-sell belong to epic-advanced-analytics (1.5).

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R14
- prd — docs/prd.md, PRD §4.19 FR-435–445, FR-454–455; ADR-011
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 9 because: subscription events
- Waits on epic 11 because: entry events
- Waits on epic 8 because: payment and invoice events
- Waits on epic 12 because: leave and extension events (FR-442)
