---
id: 3
type: story
title: "A pull request is built, tested and scanned, and cannot merge red"
parent: epic-engineering-foundation
covers: [R1, R5]
after: []
refined: true
hitl: false
risk: medium
---

# A pull request is built, tested and scanned, and cannot merge red

## Description

Every later story lands through this pipeline, so it must block any red pull request from the first day. The monorepo holds empty skeletons for the backend, gateway, edge gateway, device simulator and front-end zones, and CI builds, tests and scans all of them. The Modulith verify and ArchUnit checks are wired here; story 4 fills in their rules. The threat model and coding standards are committed and linked from the PR template.

## Requirements

1. **A clean pull request passes** (R1)
   **Given** a pull request that changes the backend, gateway, edge gateway, device simulator and one zone skeleton without errors
   **When** CI runs
   **Then** every required check passes: build, unit and module tests, contract tests, Modulith verify, ArchUnit, Sonar quality gate, Lighthouse budgets and every Part E scan
   **And** the pull request can merge after review.

2. **A failing test blocks the merge** (R1)
   **Given** a pull request with one failing unit test in any skeleton
   **When** CI runs
   **Then** the test check fails and the merge button stays blocked.

3. **A committed secret blocks the merge** (R1)
   **Given** a pull request that adds a credential-shaped string to any file
   **When** CI runs
   **Then** the secret scan fails and the merge is blocked.

4. **A vulnerable dependency blocks the merge** (R1)
   **Given** a pull request that adds a dependency with a known High or Critical vulnerability, in the backend or the front end
   **When** CI runs
   **Then** the dependency scan fails and the merge is blocked.

5. **A lint error blocks the merge** (R1)
   **Given** a pull request with a lint error in Java or TypeScript
   **When** CI runs
   **Then** the lint check fails and the merge is blocked.

6. **A boundary violation blocks the merge** (R1)
   **Given** the Modulith verify and ArchUnit checks are wired into CI
   **When** a pull request makes either check fail
   **Then** the check is red and the merge is blocked.

7. **A failing contract test blocks the merge** (R1)
   **Given** a sample contract test between a zone and the API
   **When** a pull request breaks the contract
   **Then** the contract-test check fails and the merge is blocked.

8. **The Sonar quality gate blocks the merge** (R1)
   **Given** a pull request that adds a new bug or vulnerability, or leaves new code below 80 % line coverage
   **When** CI runs
   **Then** the Sonar quality gate fails and the merge is blocked.

9. **Static analysis blocks the merge** (R1)
   **Given** a pull request with a High finding from static analysis in Java or TypeScript
   **When** CI runs
   **Then** the static-analysis check fails and the merge is blocked.

10. **Infrastructure and container scans block the merge** (R1)
    **Given** a pull request with an insecure infrastructure definition, or a container image with a High or Critical vulnerability
    **When** CI runs
    **Then** the infrastructure scan or the container scan fails and the merge is blocked.

11. **A performance budget breach blocks the merge** (R1)
    **Given** a pull request that pushes the shell zone over its Lighthouse budget
    **When** CI runs
    **Then** the Lighthouse check fails and the merge is blocked.

12. **Each build produces an SBOM** (R1)
    **Given** any CI build that produces an image
    **When** the build finishes
    **Then** a CycloneDX SBOM for that build is stored with the build results.

13. **A check that does not finish does not pass** (R1)
    **Given** a required check that errors, times out or is skipped
    **When** the author tries to merge
    **Then** the merge stays blocked until the check passes.

14. **Main is protected** (R1)
    **Given** a contributor without admin rights
    **When** they push directly to main, or merge without an approving review or code-owner approval
    **Then** the push or merge is rejected.

15. **Code owners are set per module and zone** (R1)
    **Given** a pull request that changes a backend module or a zone
    **When** it is opened
    **Then** the code owners of that module or zone are requested as reviewers.

16. **Dependency updates arrive as pull requests** (R1)
    **Given** a newer version of a pinned dependency is released
    **When** the update bot runs
    **Then** it opens a pull request that goes through the same required checks.

17. **The threat model exists** (R5)
    **Given** the repository after this story
    **When** a reviewer opens the threat model
    **Then** it covers each trust boundary in architecture §8.1 with STRIDE threats and controls
    **And** it says it is updated whenever a story changes a trust boundary.

18. **The coding standards exist** (R5)
    **Given** the repository after this story
    **When** a reviewer opens the coding standards
    **Then** they cover the backend, front-end and process rules summarised in architecture §12.2.

19. **The PR template points at the story, the threat model and the standards** (R5)
    **Given** a new pull request
    **When** the author opens it
    **Then** the template asks for the story ID and links the threat model and the coding standards
    **And** it asks whether the change touches a trust boundary.

## Constraints

- Part E scans on every pull request: SAST (CodeQL or Semgrep), SCA (OWASP Dependency-Check or Grype), secrets (gitleaks), IaC (Checkov or Trivy), container (Trivy), CycloneDX SBOM.
- NFR-026: no new High or Critical finding at merge. Remediation SLAs: Critical 7 days, High 30 days, Medium 90 days. An exception needs a recorded risk acceptance by the Owner (Part E).
- Sonar quality gate: no new bugs or vulnerabilities, coverage ≥ 80 % on new code (Part H, NFR-071).
- Required checks per architecture §12.2: build, tests, Modulith verify, ArchUnit, contract tests, Sonar gate, security scans, Lighthouse budgets.
- Toolchain pins per technical research §1: JDK ≥ 25.0.5.1 equivalent, Gradle 9, Spring Boot 4.2.x, Next.js 16.4.x ≥ 16.4.5, pnpm and Turborepo 2.11.x.
- Threat model at docs/security/threat-model.md; coding standards in docs/standards/ (architecture §8.1, §12.2).

## Boundaries

- Touch point: Modulith verify and ArchUnit rules — this story wires the checks; the rules are written in story 4.
- Touch point: deploy to dev — story 6 adds the deploy job after merge; image signing and provenance belong there.
- Edge gateway and device simulator stay empty skeletons; their code belongs to epic-devices-edge.
- DAST (ZAP baseline) runs nightly against staging, which does not exist yet; it is out of this story.
- Must not change: the epic's pins; a pin change needs a new technical-research check.

## References

- parent — docs/initiative-sms-gym-platform/tickets/epic-engineering-foundation/epic-engineering-foundation.md, Requirements R1, R5
- architecture — docs/architecture.md, §4.3 (boundary verification), §8.1 (trust boundaries), §8.2 (supply chain), §12.1 (source tree), §12.2 (coding standards and required checks)
- architecture — docs/adr/ADR-001-modular-monolith.md, ADR-002-module-boundaries.md (checks in CI from EPIC-00)
- prd — docs/prd.md, §5.3 NFR-026, §5.8 NFR-070, NFR-071
- prd — docs/bmad-build-prompt.md, Part D (Definition of Done), Part E (security scans), Part H (repository and quality gates)
- architecture — docs/research/technical-research.md, §1 (version pins)
- architecture — docs/implementation-readiness.md, §1 (threat model and standards scheduled in EPIC-00)

## Notes

- Open question: is a Conventional Commits format check on pull request titles a required check, or a convention only (Part H, §12.2)?
- Open question: is there a target time for the pull request pipeline? None is set in the sources.
- Open question: which tools are chosen where Part E offers two (CodeQL or Semgrep, Dependency-Check or Grype, Checkov or Trivy, Renovate or Dependabot)?
- Test levels: unit · module (@ApplicationModuleTest) · contract · e2e · load as applicable.
- Definition of Done: build prompt Part D (epic constraint C12).
