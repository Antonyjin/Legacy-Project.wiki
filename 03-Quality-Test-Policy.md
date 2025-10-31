# Test Policy

This policy integrates quality across the lifecycle for GeneWeb. Core behavior must remain unchanged. Tests focus on import/export parity, rendering correctness, privacy, and non-regression.

## Lifecycle Integration
- Design: decisions recorded via ADRs; risks tracked in Risk Register.
- Build: reproducible builds (project-local opam switch, pinned OCaml and dependencies).
- Test: unit (UT), functional (FT), golden (regression lock), integration (IT/smoke), performance.
- Deploy: release gates; artifacts are immutable and versioned.
- Operate: logs, metrics, reproducible re-runs (run manifest).

## Strategy and Targets
- **Unit tests (UT)**: 
  - **Python tests ONLY**: Test OCaml behavior via HTTP/CLI interfaces. Black-box testing of individual functions. 10 tests planned (issues #97-106). These serve as behavioral specifications for Python migration. **No OCaml unit tests will be implemented.**
- **Functional tests (FT)**: 
  - **Python tests ONLY**: Test complete user scenarios via HTTP/browser. 10 tests planned (issues #122-126, #132-136). Language-agnostic, validate behavior regardless of implementation. These test end-to-end workflows like navigation, search, GEDCOM roundtrip.
- **Golden tests (Regression Lock)**: Freeze legacy OCaml behavior by snapshotting outputs (GEDCOM exports, HTML pages). Normalize outputs (sorted lists, trimmed whitespace, normalized dates, random IDs, query times, NBSP) before comparison. Store goldens under versioned folder (`tests/golden/goldens/v1/`). **12 tests implemented** (100% coverage of OCaml baseline).
- **Integration tests (IT)**: 
  - **Smoke tests (existing)**: Basic shell script smoke tests already implemented (5 tests) in CI.
  - **Python tests ONLY**: Test component integration (server + DB + templates + HTTP). 10 tests planned (issues #107-116). Validate that components work together correctly.
- **Performance tests**: Import time and page latency for S, M, L datasets.
- **Contract tests**: Enforce the Compatibility Contract (schemas, encodings, sorting, exit codes).
- **Dual-run tests (Migration Validation)**: For migrated slices, run OCaml and Python in parallel and assert identical outputs. Golden Master tests serve this purpose.

## Coverage Expectations
- **Golden tests**: 10 page types (home EN/FR, person, family, calendar, first names, surnames, statistics, descendants, ancestors) + GEDCOM export + import roundtrip. **12 tests = 100% complete**.
- **Integration tests (Smoke)**: Home, person, FR localization, logging, GEDCOM export (5 smoke checks). **100% complete**.
- **Python Unit Tests**: 10 test files covering HTTP params, name normalization, dates, numbers, strings, GEDCOM, encoding, files. Target: >80% coverage. **Status**: ✅ **191 tests implemented** across 10 test files. Exceeds target.
- **Python Integration Tests**: Tests covering server lifecycle, API routes, database, HTML generation, i18n, GEDCOM export/import, logging, auth, performance. Target: >80% coverage. **Status**: ✅ **21 tests passing** (IT-PY-001, IT-PY-002, IT-PY-003 complete).
- **Python Functional Tests**: Tests covering navigation, search, person page, relationships, calendar, statistics, GEDCOM roundtrip, data modification, privacy, i18n. Target: >70% coverage. **Status**: ✅ **14 tests implemented** (FT-PY-001, FT-PY-002 complete).
- **Migration**: 10 functions (name_lower, name_strip, roman_of_arabian, HTTP params, date validation, date comparison, string utils, number format, URL encoding, HTML escaping). **Status**: ✅ **10/10 COMPLETE** (MIG-001 through MIG-010). 322 utility tests, all passing. See `docs/MIGRATION_STATUS.md`.
- Edge cases: encodings, duplicates, malformed records, very large trees.
- Privacy rules: "hide living persons" verified in pages and exports.

**Overall Progress**: ✅ **226 Python tests implemented** (191 UT + 21 IT + 14 FT), target 30+ ✅ **EXCEEDED**. ✅ **10/10 migrations complete** (322 utility tests). Defense: October 29, 2024.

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

---

### Finalization (Oct 2025)
- Golden reference strategy enforced in CI (see [[06-Governance-ADR-011-Golden-Tests-Determinism]] and [[06-Governance-ADR-003-Golden-Normalization]]).
- Quality gates: Black, Ruff, Pylint, Mypy, Bandit (see [[06-Governance-ADR-007-CI-Quality-Gates]]).
