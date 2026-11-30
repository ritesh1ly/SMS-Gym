---
id: 2
type: story
title: "A capability appears only where it is licensed, enabled and configured"
parent: epic-licensing
covers: [R2, R7]
after: [1, '3.2']
refined: true
hitl: false
risk: high
---

# A capability appears only where it is licensed, enabled and configured

## Description

Every API, menu, scheduled job and event handler applies the three-gate rule for the location in context. The Owner switches licensed capabilities on or off per location on the Capabilities page. Each gate failure is named, so staff, the Owner and support can tell which gate is closed. Changes take effect everywhere within 5 minutes, which later epics rely on.

## Requirements

1. **All three gates open** (R2 / FR-005, LIC-03)
   **Given** Arena is licensed and enabled at Thane and a bookable unit facility exists there
   **When** a permitted user at Thane opens the arena menu and calls an arena API
   **Then** the menu item shows and the call succeeds.

2. **Not licensed** (R2 / FR-005, LIC-03)
   **Given** Arena is not licensed at Thane
   **When** any user at Thane looks for arena features, and a client calls an arena API directly
   **Then** arena items are hidden from navigation, search results, report lists and dashboard tiles
   **And** the API call returns problem type `capability-not-available` with gate `LICENSED`.

3. **Licensed but not enabled** (R2 / FR-005, FR-006)
   **Given** Arena is licensed at Thane but not enabled
   **When** staff look for arena features and a client calls an arena API
   **Then** staff see no arena items
   **And** the call returns `capability-not-available` with gate `ENABLED`.

4. **Enabled but not configured** (R2 / FR-005; UX §2.4)
   **Given** Arena is licensed and enabled at Thane but no bookable unit exists
   **When** a user opens the arena screen and a client calls an arena booking API
   **Then** the nav item shows with a set-up card: "Start set-up" for users who can set it up, "Not set up yet – ask your manager" for others
   **And** the call returns problem type `capability-not-configured`.

5. **Configured as soon as the facility exists** (R2 / FR-005; architecture §6.8)
   **Given** the state in criterion 4
   **When** the Owner adds the first bookable unit at Thane
   **Then** the set-up card is replaced by the arena screen and the booking API passes the configured gate.

6. **Gates are per location** (R2 / FR-005)
   **Given** Arena is licensed, enabled and configured at Andheri but not licensed at Thane
   **When** the same Owner switches from Andheri to Thane
   **Then** arena items show at Andheri and are hidden at Thane.

7. **Platform Core needs no line licence** (R2 / packaging §2.1)
   **Given** a location licensed only for Spa
   **When** a permitted user uses a Platform Core capability such as billing
   **Then** it is available without any Gym or Arena licence.

8. **Feature flag and licence both needed** (R2 / FR-013, LIC-14)
   **Given** a capability that is licensed, enabled and configured at Thane
   **When** its rollout feature flag is off
   **Then** the capability is not available
   **And** turning the flag on does not make it available at a location where it is not licensed.

9. **Owner enables a licensed capability** (R2 / FR-006, LIC-04)
   **Given** Arena is licensed at Thane and disabled
   **When** the Owner switches its Enabled toggle on SCR-SE-04
   **Then** the row shows enabled with its set-up status
   **And** the audit log holds an entry with actor, location, capability, before and after.

10. **Owner cannot enable what is not licensed** (R2 / FR-006; UX §2.4)
    **Given** Spa is not licensed at Thane
    **When** the Owner opens SCR-SE-04 for Thane, or calls the enable API for Spa
    **Then** Spa appears under "Available for this location" with "Talk to sales" and no toggle
    **And** the API call is refused with gate `LICENSED`.

11. **Owner sees licences read-only** (R2 / FR-006)
    **Given** the Owner on SCR-SE-04
    **When** they view a licensed row
    **Then** they see the licence state, tier, dates and set-up status, and cannot edit the licence itself.

12. **Permission denied** (R2 / PRD §7 `tenant.capability.enable`, `tenant.licence.view`)
    **Given** a Branch Manager, a Receptionist and a Platform Sales user
    **When** each calls the enable or disable API for Arena at Thane
    **Then** each call is refused with a permission error and nothing changes
    **And** the Branch Manager can view SCR-SE-04 for assigned locations read-only, while the Receptionist cannot open it.

13. **Capability events** (R7 / PRD §10.2)
    **Given** the Owner enables or disables a capability
    **When** the change is saved
    **Then** one `capability.enabled` or `capability.disabled` event is emitted with the capability, tenant id, location id, occurred-at (UTC) and actor role, and no personal data.

14. **Scheduled jobs and event handlers obey the gates** (R2 / FR-005)
    **Given** a test job and a test event handler bound to a capability, running for Andheri (all gates open) and Thane (not licensed)
    **When** they run
    **Then** they do the work for Andheri and skip Thane, and the skip for Thane does not stop Andheri.

15. **Every endpoint declares its gate** (R2 / FR-005; ADR-013)
    **Given** a line controller method with neither a capability requirement nor a declared exemption
    **When** the build runs its architecture rules
    **Then** the build fails and names that method.

16. **The server decides, not the menu** (R2 / FR-005; architecture §6.8)
    **Given** arena menus are hidden at Thane
    **When** a client calls the arena API at Thane with a valid session
    **Then** the call is refused with the failing gate, whatever the client shows.

17. **Licence window boundary** (R2 / FR-003, FR-005)
    **Given** an Arena licence at Thane ending 31 Mar
    **When** an arena API is called at 23:59 and again at 00:01 on 1 Apr, location time
    **Then** the first call passes the licensed gate and the second returns gate `LICENSED`.

18. **Tenant isolation of gate results** (R2 / initiative C4)
    **Given** FitZone has Arena at its location and Serene Spa does not
    **When** both tenants call an arena API at the same moment
    **Then** FitZone passes and Serene Spa is refused; neither sees the other's cached result.

19. **Changes apply within 5 minutes** (R2 / NFR-064)
    **Given** Arena at Thane is enabled and served by every running application instance
    **When** the Owner disables it, or a Platform Admin changes its licence
    **Then** within 5 minutes every instance refuses arena calls at Thane and the menu no longer shows arena items
    **And** re-enabling it opens it again within 5 minutes.

20. **Freshness is measured in production** (R2 / NFR-064)
    **Given** licence and enablement changes in production
    **When** each change is applied
    **Then** the time from the change to its effect on every instance is recorded as a metric
    **And** the metric stays at or under 5 minutes.

## Constraints

| Permission | Roles (scope) | Use here |
|---|---|---|
| `tenant.capability.enable` | Owner (tenant) | Enable or disable licensed capabilities |
| `tenant.licence.view` | Owner (tenant); Branch Manager (locations, read) | See licences on SCR-SE-04 |

- No new config keys; the 5-minute freshness is a fixed limit from NFR-064.

## Boundaries

- Touch point: configured-ness for each line — later epics plug their own set-up checks into this gate (arena units, thermal facilities, spa rooms, pools).
- Touch point: the usage meter on SCR-SE-04 comes with story 4; licence state banners and never-block exemptions come with story 3.
- Edge snapshot licence flags and gate decisions are applied in epic-access-control.
- Member PWA tabs follow the same rule in epic-member-pwa.
- Licence dashboard and self-service upgrade belong to epic-licence-ops-corporate.
- Must not change: permission checks from epic-identity-rbac-audit; the menu is permissions and capabilities together, never capabilities alone.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-licensing/epic-licensing.md, Requirements R2, R7
- prd — docs/prd.md, §4.1 FR-005, FR-006, FR-013; §5.7 NFR-064; §7.2; §10.2 `capability.enabled` / `disabled`
- prd — docs/product-packaging-and-licensing.md, §2.1, §3.1 three-gate rule, §5 LIC-03, LIC-04, LIC-14
- architecture — docs/architecture.md, §4.4 licensing row, §6.8 capability check flow
- architecture — docs/adr/ADR-013-licensing-capability-gate.md
- design — docs/ux-spec.md, §2.2 navigation model, §2.4 licence-aware UX rules, §4.1 state patterns, SCR-SE-04, §5.2 CapabilityGate and SetupChecklist
- design — docs/design/DESIGN.md, Do's and Don'ts (hide unlicensed features)
- glossary — docs/domain-glossary.md, §9a

## Notes

- Open question: what disabling a capability does to existing subscriptions, bookings and data of that capability; FR-011 covers removing a licence, not tenant disablement.
- Open question: whether a licence end date is inclusive and judged in the location's time zone (criterion 17 assumes both).
- Test levels: unit (gate order and problem types), module (gate with test capability and test set-up check), contract (problem types), E2E Playwright (menus and set-up card for Owner, Manager, Receptionist), architecture rule test, multi-instance freshness test in staging, security negative tests per role.
- Definition of Done: build prompt Part D (epic constraint C12).
- Extra check: in staging, change a licence while two application instances serve Thane and time both until refusal.
