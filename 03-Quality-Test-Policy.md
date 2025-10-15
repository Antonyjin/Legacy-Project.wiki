# Test Policy

This policy integrates quality across the lifecycle for GeneWeb. Core behavior must remain unchanged. Tests focus on import/export parity, rendering correctness, privacy, and non-regression.

## Lifecycle Integration
- Design: decisions recorded via ADRs; risks tracked in Risk Register.
- Build: reproducible builds (project-local opam switch, pinned OCaml and dependencies).
- Test: unit, functional (golden), integration (HTTP), performance.
- Deploy: release gates; artifacts are immutable and versioned.
- Operate: logs, metrics, reproducible re-runs (run manifest).

## Strategy and Targets
- Unit tests: small OCaml modules and utilities.
- Functional tests (golden): GEDCOM import/export parity; stable HTML snippet snapshots (home page EN/FR, person page). Normalize outputs (sorted lists, trimmed whitespace, normalized date formats, random IDs, query times) before comparison and store goldens under a versioned folder.
- Integration tests: gwd on a test port; HTTP checks for key routes (home, person, search) and privacy banners.
- Performance tests: import time and page latency for S, M, L datasets.
- Contract tests: enforce the Compatibility Contract (schemas, encodings, sorting, exit codes).
- Dual-run tests: for migrated slices, run OCaml and Python in parallel and assert identical outputs.

## Coverage Expectations
- Behavior coverage for import, export, and rendering paths.
- Key page types: home page (list view), person page (detail view with 200+ fields).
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
1) All suites pass (unit, functional, integration, performance)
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
