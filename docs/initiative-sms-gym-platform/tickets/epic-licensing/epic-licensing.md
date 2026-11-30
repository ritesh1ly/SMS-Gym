---
type: epic
title: "Platform packaging and licensing (EPIC-20)"
parent: initiative-sms-gym-platform
covers: ["R4"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: []
after: []
refined: false
risk: high
---

# Platform packaging and licensing (EPIC-20)

## Description

The vendor licenses lines and add-ons per location, and every API, menu and job obeys the three-gate rule and licence states; edge snapshots apply licence changes from epic 11.

## Outcome

The vendor can sell Gym, Spa and Arena separately per location, and the product shows and allows exactly what was sold.

## Done when

- Platform Admin creates tenants, contracts and per-location licences with tier, dates, price and state.
- The three-gate check (licensed → enabled → configured) is enforced on every API, menu, scheduled job and event handler, with an ArchUnit rule requiring @RequiresCapability or @CapabilityExempt.
- Never-block rules hold: paid entry and safety functions work in every licence state (tests per state).
- A licence or enablement change takes effect everywhere within 5 minutes (NFR-064).
- Usage is metered daily and exported for licence billing; licence analytics events (PRD §10.2) are emitted for SM-30–SM-35.

## Boundaries

- Edge snapshot licence flags are applied in epic-access-control.
- Licence dashboard and self-service upgrade belong to epic-licence-ops-corporate (1.5).

## References

- parent — docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, Requirements R4
- prd — docs/prd.md, PRD §4.1 FR-001–015; packaging §2–5; ADR-013, ADR-017
- architecture — docs/architecture.md; docs/adr/README.md
- design — docs/ux-spec.md; docs/design/DESIGN.md

## Notes

- Waits on epic 2 because: platform roles and audit
- Waits on epic 3 because: tenants, locations, facilities and capability enablement storage
