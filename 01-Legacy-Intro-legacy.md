# What is Legacy Code?

## Definition
Legacy code is software inherited from earlier eras whose toolchains, dependencies, data formats, or design are outdated. It often lacks comprehensive tests and complete documentation.

## Why this matters for GeneWeb
- Historical OCaml versions and dependencies.
- Long-lived data formats (GEDCOM and GeneWeb bases).
- Templating and rendering behavior users expect to remain unchanged.
- Operational habits (scripts, deployment, backup) that may be implicit.

## Golden Rule
Preserve observable behavior. Add tests, wrappers, and automation around the core. Do not rewrite the core logic unless there is an ADR and explicit approval.

## Typical Risks
- Behavioral drift when “cleaning up” code.
- Toolchain mismatch (OCaml/opam versions, build system differences).
- Encoding and locale issues (UTF-8 vs legacy encodings).
- Data integrity problems during GEDCOM/base import or export.
- Privacy regressions (data of living persons visible when it should be hidden).
- Fragile build or deployment scripts that assume old environments.

## Strategy for Safe Restoration
- Characterize current behavior with golden tests:
  - GEDCOM import/export parity (round-trip).
  - Stable HTML snippet snapshots for key pages.
- Use adapters/wrappers:
  - CLI flags and config loaders instead of invasive changes.
  - Reverse proxy and systemd units instead of changing the daemon.
- Make builds reproducible:
  - Project-local opam switch with a fixed OCaml version.
  - Pinned dependencies and lockfiles.
- Add documentation:
  - Runbook for build/run/ops.
  - ADRs for decisions that affect behavior or formats.
  - Clear constraints and non-negotiables.

## What Success Looks Like
- The daemon builds and runs reliably on modern systems.
- Key workflows pass golden tests (import, render, export).
- Privacy rules are enforced consistently.
- Deployment is scripted and reversible (backups, rollback).
