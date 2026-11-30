---
type: epic
title: "Catalogue, plans and entitlements (EPIC-04)"
parent: initiative-sms-gym-platform
covers: ["R7"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: medium
---

# Catalogue, plans and entitlements (EPIC-04)

## Description

An Owner publishes versioned plans, bundles, entitlements and arena rate cards that can be sold only at locations licensed for them.

## Outcome

An Owner can launch or change plans, bundles and arena prices without code, and only sell them where licensed.

## Done when

- Plans of every type, with price versions, entitlements and bundles, can be created and published.
- Bundles and plans are sellable only at locations licensed for every included line.
- Arena rate cards (customer type × time band × season) need Owner approval before publishing.

## Boundaries

- Subscriptions created from plans belong to epic-subscriptions.
- Spa packages and gift cards belong to epic-spa (1.5).

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R7
- prd — docs/prd.md, PRD §4.5 FR-090–106, FR-110
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 4 because: licence check for bundle sellability
