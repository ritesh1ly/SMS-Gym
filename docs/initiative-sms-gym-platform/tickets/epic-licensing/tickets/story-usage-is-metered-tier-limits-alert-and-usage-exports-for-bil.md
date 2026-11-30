---
id: 4
type: story
title: "Usage is metered, tier limits alert, and usage exports for billing"
parent: epic-licensing
covers: [R4, R7]
after: [2]
refined: true
hitl: false
risk: medium
---

# Usage is metered, tier limits alert, and usage exports for billing

## Description

Licensing counts each location's usage once a day through a meter that every module can feed. Later epics plug in active members, treatment rooms, bookable units, devices and messages. When usage nears or reaches a tier limit, the Owner and Platform Sales are told, and no member sale is ever blocked. Licence, usage and price data export to the external billing tool.

## Requirements

1. **Daily usage from contributors** (R4 / FR-009, LIC-09)
   **Given** a test contributor that reports 451 active members for Andheri
   **When** the daily metering run completes
   **Then** Andheri's usage for that day shows 451 active members
   **And** usage is kept per location, per metric, per day.

2. **Every registered contributor is counted** (R4 / FR-009)
   **Given** two test contributors for different metrics
   **When** the daily run completes
   **Then** both metrics are stored for each location they report on.

3. **A failing contributor does not stop the others** (R4 / FR-009)
   **Given** one contributor fails during the run
   **When** the run completes
   **Then** the other metrics are stored
   **And** the failed metric for that day shows as missing, not as zero.

4. **Reruns do not double count** (R4 / FR-009)
   **Given** the run for a day has finished
   **When** it runs again for the same day
   **Then** each location still has one value per metric for that day.

5. **90% alert** (R4 / FR-010, LIC-11)
   **Given** Andheri's Gym licence is tier S with a limit of 500 active members
   **When** the daily run records 451
   **Then** the Owner and Platform Sales get a tier alert for Andheri Gym at 90%
   **And** the usage meter on SCR-SE-04 shows "451 / 500 active members" in amber.

6. **100% alert and next-cycle tier** (R4 / FR-010, packaging §4.3)
   **Given** the same licence
   **When** the daily run records 500 or more
   **Then** the Owner and Platform Sales get a tier alert at 100%
   **And** the next tier applies from the next billing cycle; the current cycle's tier and price are unchanged.

7. **Soft limit never blocks sales** (R4 / FR-010, LQ-6)
   **Given** Andheri is above 100% of its Gym tier
   **When** a test sale action guarded by the Gym capability is called at Andheri
   **Then** the sale is not blocked by the tier.

8. **One alert per threshold per day** (R4 / FR-010)
   **Given** the 90% alert was sent today
   **When** the run repeats for the same day
   **Then** no second 90% alert is sent.

9. **Below threshold, no alert** (R4 / FR-010)
   **Given** the limit is 500
   **When** the run records 449
   **Then** no alert is sent and the meter is not amber.

10. **Tier threshold event** (R7 / PRD §10.2)
    **Given** a threshold is reached
    **When** the alert is raised
    **Then** one `licence.tier_threshold_reached` event is emitted with metric, percent, tenant id, location id, occurred-at (UTC) and actor role, and no personal data.

11. **Usage and tiers in the console** (R4 / FR-009, FR-010)
    **Given** a Platform Admin or Platform Sales user on SCR-PC-04
    **When** they filter by tenant and location
    **Then** they see daily usage per metric against each licence's tier limit, with locations at or above 90% marked.

12. **Export for the billing tool** (R4 / FR-012)
    **Given** licences and daily usage for several tenants
    **When** a Platform Admin exports a date range as CSV, or the billing tool calls the export API for the same range
    **Then** both hold, per tenant, location and licence: item, tier, price, billing cycle, state and daily usage per metric for that range
    **And** both give the same rows.

13. **Export holds no member data** (R4 / PRD §7.1)
    **Given** any export
    **When** it is opened
    **Then** it holds counts only, with no member names, mobile numbers or IDs.

14. **Owner sees own usage only** (R4 / FR-006; PRD §7 `tenant.licence.view`)
    **Given** the FitZone Owner
    **When** they open SCR-SE-04 or call the usage API
    **Then** they see FitZone usage only, and a call for another tenant's location is refused.

15. **Permission denied** (R4 / PRD §7)
    **Given** a Branch Manager, a Receptionist and a tenant Owner
    **When** each calls the billing export
    **Then** each call is refused with a permission error.

## Constraints

| Permission | Roles (scope) | Use here |
|---|---|---|
| `tenant.licence.view` | Owner (tenant); Branch Manager (locations, read) | Usage meter on SCR-SE-04 |

| Config key | Default | Use here |
|---|---|---|
| `licence.tierAlert.thresholds` | 90%, 100% | Alert points; ascending, at most 100% |

## Boundaries

- Touch point: later epics each add their own meter to this interface — active members, treatment rooms, bookable units (child units count, parents do not), devices, and messages by channel. This story ships only the interface and a test contributor.
- Touch point: alert delivery uses the notification centre (SCR-SH-05) and the meter on SCR-SE-04.
- Licence dashboard with MRR and overdue belongs to epic-licence-ops-corporate.
- Native licence invoicing, pro-rata and e-mandate collection are Phase 2 (FR-018).
- Must not change: member sales and renewals; the tier never gates them.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-licensing/epic-licensing.md, Requirements R4, R7
- prd — docs/prd.md, §2.2 P-02, P-07, P-08; §4.1 FR-009, FR-010, FR-012; §6.1; §7.2; §10.2 `licence.tier_threshold_reached`
- prd — docs/product-packaging-and-licensing.md, §4.1 tier metrics, §4.3 tier overage, §5 LIC-09, LIC-11, §7 LQ-1, LQ-6, LQ-7
- architecture — docs/architecture.md, §4.4 licensing row (usage meter)
- architecture — docs/adr/ADR-013-licensing-capability-gate.md
- design — docs/ux-spec.md, SCR-PC-04, SCR-SE-04, SCR-SH-05, §5.2 CapacityMeter
- design — docs/design/DESIGN.md
- glossary — docs/domain-glossary.md, §9a

## Notes

- Open question: LQ-1 tier bands and prices; the 500 limit in these criteria is a test value.
- Open question: LQ-7 which billing tool reads the export, and its file or API shape.
- Open question: is the next-cycle tier applied automatically at 100%, or confirmed by a Platform Admin? FR-010 does not say.
- Open question: after the first 90% alert, does the alert repeat on later days in the same cycle?
- Open question: is a metering day the location's local date or UTC?
- Open question: which platform permission covers the billing export (PRD §7 lists none); these criteria assume Platform Admin only.
- Open question: may Platform Sales see SCR-PC-04 (FR-010 alerts them, PRD §7 gives them no usage permission)?
- Test levels: unit (threshold maths and soft limit), module (metering run with test contributors, rerun and failure), contract (export API), E2E Playwright (SCR-SE-04 meter and SCR-PC-04), security negative tests per role.
- Definition of Done: build prompt Part D (epic constraint C12).
