# Scope and Constraints

## In Scope
- Build, test, and deploy GeneWeb on modern environments.
- Add wrappers, scripts, and infrastructure to stabilize operation.
- Create characterization (golden) tests for import/export and HTML rendering.
- Document privacy and GDPR-relevant behaviors and settings.
- Provide deployment documentation and playbooks.

## Out of Scope
- Rewriting the core GeneWeb logic or changing data semantics.
- Breaking template rendering expectations without a documented ADR.
- Introducing new features that alter outputs unless justified and approved.

## Non-Negotiables
- Preserve database semantics and rendering behavior.
- Any change that affects outputs (HTML, GEDCOM, base files) requires:
  1) an ADR describing the reason and impact,
  2) updated golden tests or schemas,
  3) reviewer approval.

## Assumptions
- We can create a project-local opam switch and pin a supported OCaml version.
- We have access to (or can create) sample GEDCOM/base fixtures for tests.
- A reverse proxy (nginx/Apache) can be used in staging/production.

## Constraints
- Timeboxed defense window: October 20–24.
- Limited changes to source; prefer non-intrusive adapters and configuration.
- Security and privacy must be addressed (hide living persons, backups, HTTPS).
- Determinism required for tests (fixed locale/timezone, pinned versions).

## Deliverables (Legacy Track)
- Stable build instructions and scripts (Runbook).
- Golden tests for import/export and selected pages (home, person).
- Documented privacy settings and checks.
- ADRs for toolchain, templates, and delivery decisions.
- Backup and restore procedures for bases.
