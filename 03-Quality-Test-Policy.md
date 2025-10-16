# Test Policy

This policy integrates quality across the lifecycle for GeneWeb. Core behavior must remain unchanged. Tests focus on import/export parity, rendering correctness, privacy, and non-regression.

## Lifecycle Integration
- Design: decisions recorded via ADRs; risks tracked in Risk Register.
- Build: reproducible builds (project-local opam switch, pinned OCaml and dependencies).
- Test: unit (UT), functional (FT), golden (regression lock), integration (IT/smoke), performance.
- Deploy: release gates; artifacts are immutable and versioned.
- Operate: logs, metrics, reproducible re-runs (run manifest).

## Strategy and Targets
- **Unit tests (UT)**: Small OCaml modules and utilities.
- **Functional tests (FT)**: End-to-end user workflows (e.g., complete GEDCOM import, user registration, privacy enforcement).
- **Golden tests (Regression Lock)**: Freeze legacy OCaml behavior by snapshotting outputs (GEDCOM exports, HTML pages). Normalize outputs (sorted lists, trimmed whitespace, normalized dates, random IDs, query times, NBSP) before comparison. Store goldens under versioned folder (`tests/golden/goldens/v1/`).
- **Integration tests (IT)**: gwd on a test port; HTTP checks for key routes (home, person) and runtime behavior.
- **Performance tests**: Import time and page latency for S, M, L datasets.
- **Contract tests**: Enforce the Compatibility Contract (schemas, encodings, sorting, exit codes).
- **Dual-run tests**: For migrated slices, run OCaml and Python in parallel and assert identical outputs.

## Coverage Expectations
- **Golden tests**: 10 page types (home EN/FR, person, family, calendar, first names, surnames, statistics, descendants, ancestors) + GEDCOM export + import roundtrip = 12 total golden tests.
- **Integration tests**: Home, person, FR localization, logging, GEDCOM export (5 smoke checks).
- **Functional tests**: End-to-end user workflows (to be implemented).
- **Unit tests**: Critical utility functions (to be implemented).
- Edge cases: encodings, duplicates, malformed records, very large trees.
- Privacy rules: "hide living persons" verified in pages and exports.

## Non-Regression
- Golden files are versioned (normalized GEDCOM; normalized HTML snippets).
- Any output change requires ADR, updated goldens, and reviewer approval.
- CI fails on golden diffs unless explicitly approved.
- Shadow mode allowed: new Python path may run in parallel but must not affect user-visible outputs until approved.

## Environments
- CI runs with a pinned OCaml version and fixed locale/timezone (e.g., LC_ALL=C.UTF-8, TZ=UTC).
- Define three datasets: tiny (≤20 persons), small (≤1k), medium (≤50k); record baseline performance per dataset.
- Local runs follow the Runbook; same flags and config.

## Pass/Fail Gates
A change is release-eligible only if:
1) All suites pass (unit, functional, golden, integration, performance)
2) No open S1 or S2 defects
3) Security scans clean (see Security Audit)
4) Docs updated (Runbook, ADRs) where required
5) For any slice enabled by feature flag: dual-run diffs == 0 and performance within thresholds.
6) Release job builds a reproducible artifact with checksum; only tagged commits produce releases.

## Defect Severity and Priority
- S1 Critical: data corruption or crash on standard inputs
- S2 High: wrong output on valid inputs; privacy/security exposure
- S3 Medium: degraded performance or minor feature malfunction
- S4 Low: cosmetic or documentation issues

Priorities P0..P3 set delivery urgency (decided by tech lead).

## Reporting
- CI publishes JUnit/HTML reports, performance CSV, and golden diffs.
- Weekly quality status: pass/fail trends, defect burn-down, top risks.
