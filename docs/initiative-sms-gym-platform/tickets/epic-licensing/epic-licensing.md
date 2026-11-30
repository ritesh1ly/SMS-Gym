---
type: epic
title: "Platform packaging and licensing (EPIC-20)"
parent: initiative-sms-gym-platform
covers: ["R4"]
sources: [docs/initiative-sms-gym-platform/initiative-sms-gym-platform.md, docs/prd.md]
companions: [docs/architecture.md, docs/ux-spec.md, docs/design/DESIGN.md]
after: []
refined: true
risk: high
---

# Platform packaging and licensing (EPIC-20)

## Description

The vendor licenses lines and add-ons per location, and every API, menu and job obeys the three-gate rule and licence states; edge snapshots apply licence changes from epic 11.

## Outcome

The vendor can sell Gym, Spa and Arena separately per location, and the product shows and allows exactly what was sold.

## Requirements

- R1 (parent R4; FR-001, FR-002, FR-003, FR-014): Platform Admin maintains the product catalogue and assigns audited per-location licences for lines and add-ons in the platform console.
- R2 (parent R4; FR-005, FR-006, FR-013, NFR-064): Every API, menu, job and handler applies the three-gate rule, the Owner enables licensed capabilities per location, and changes apply within 5 minutes.
- R3 (parent R4; FR-004, FR-007, FR-008, FR-011): Licence states (trial to terminated) restrict the back office as specified but never block paid entry, safety functions or data.
- R4 (parent R4; FR-009, FR-010, FR-012): Usage is metered daily per location, tier thresholds alert, and usage exports to the licence billing tool.
- R5 (parent R4; FR-015): A terminated tenant can export its data within the window before deletion.
- R6 (parent R3; FR-029): The Owner onboards a location through a wizard showing only licensed steps.
- R7 (parent R4; PRD §10.2, SM-30–SM-35): Licence and capability analytics events are emitted.

## Constraints

- C2, C4, C10, C12 (parent constraints)
- ADR-013 (capability gate), ADR-017 (platform console on separate host).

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
- Decision (2026-11-30): no prd-epic needed – PRD FRs, architecture and the system UX spec settle this epic (PRD judgment gate).
- Decision (2026-11-30): stories sized to the build prompt Part D limit (≤ 3 days, vertical slice) rather than BMAD's 1–3 chunky stories; each still verifiable end to end.
- Decision (2026-11-30): 4.1 waits on 2.3, 2.5 and 3.1; 4.2 on 3.2; 4.6 on 3.3. Metering and export are contributor interfaces that later epics plug into (each later epic adds its contributor).
- Decision (2026-11-30): story split approved by the product owner.
- Decision (2026-11-30): epic-level UX (ux-epic) and architecture (arch-epic) passes declined by the product owner; the system UX spec and architecture/ADRs settle this epic.
