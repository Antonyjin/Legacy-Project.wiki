# Test Protocols and Scenarios

This page defines suites, data, and example scenarios. Use synthetic or anonymized data wherever possible.

## Suites

1) Unit Tests (UT)
- Scope: pure functions and small modules.
- Outcome: fast feedback; mocks/stubs as needed.
- Purpose: Verify individual units of code work correctly in isolation.

2) Functional Tests (FT)
- Scope: End-to-end user-facing features and workflows.
- Outcome: Validates complete user scenarios work as expected.
- Purpose: Test features from a user's perspective (e.g., import GEDCOM, search person, generate report).
- Examples: Full GEDCOM import workflow, user registration flow, privacy settings enforcement.

3) Golden Tests (Regression Lock)
- Scope: Capture and freeze legacy OCaml behavior for regression detection.
- Technique: Snapshot current outputs (GEDCOM, HTML) and compare against frozen references.
- Script: `scripts/golden/run_golden.sh` with `create` or `validate` mode.
- Goldens stored in `tests/golden/goldens/v1/` (versioned folder).
- **Coverage**:
  - GEDCOM roundtrip: export from `test.gwb` -> normalize (remove timestamps) -> compare to golden.
  - HTML rendering: GET home page (EN + FR), person page, family page, calendar page, first name list, surname list, statistics page, descendant list, and ancestor list from gwd -> normalize (remove random IDs, query times, dice icons, ages, timestamps, whitespace) -> compare to golden.
  - Person page validates presence of key fields (name, person, id markers) as per issue #49.
  - Family page validates parents, marriage info, and children list as per issue #91.
  - Calendar page validates birthday/anniversary rendering with normalized timestamps as per issue #84.
  - First name list validates alphabetical ordering and counts as per issue #5.
  - Surname list validates alphabetical ordering and counts as per issue #6.
  - Statistics page validates base stats (person count, family count, distribution) as per issue #7.
  - Descendant list validates hierarchical descendant structure as per issue #93.
  - Ancestor list validates hierarchical ancestor structure as per issue #9.
- **Normalization**: Converts UTF-8 non-breaking spaces (`\xC2\xA0`) to regular spaces, collapses multiple spaces, masks age variations, timestamps (HH:MM:SS), removes random IDs/times/dice. Critical for cross-environment stability.

4) Integration Tests (IT / Smoke: runs on every push)
- Boot gwd on a test port and run runtime checks:
  - ✅ Home page: HTTP 200 + "GeneWeb" marker (issue #48)
  - ✅ Person page (Charles Windsor): HTTP 200 + name/person/id markers (issue #49)
  - ✅ FR localization: HTTP 200 + French text present (issue #52)
  - ✅ Logging validation: gwd.out exists + no critical errors (issue #53)
  - ✅ Export GEDCOM: gwb2ged succeeds + file size > 0 (issue #54)
  - ⏭️ Tree page: Skipped - requires Sosa reference configuration (issue #50)
  - ⏭️ Search page: Skipped - requires Sosa reference configuration (issue #51)
  - **Note**: Tree and search pages require Sosa reference configuration (via gwsetup) and are skipped in CI for the minimal test database. See `docs/Issues/ISSUE_50_SKIPPED.md` and `docs/Issues/ISSUE_51_SKIPPED.md` for details.
  - On failure, tail of `gwd.out` is printed for debugging

5) Performance Tests
- Import time and memory for S, M, L GEDCOM datasets.
- Page load latency under light concurrency (smoke).

## Data Policy
- Synthetic/anonymized GEDCOM fixtures emulating legacy quirks.
- Include accented characters, odd dates, duplicates, malformed rows, large trees.
- Keep S and M fixtures in repo; fetch L fixture in CI if too big.

## Example Scenario Table

| ID     | Suite       | Title                    | Input            | Steps                              | Expected                              | Status |
|--------|-------------|--------------------------|------------------|------------------------------------|---------------------------------------|--------|
| UNIT-1 | Unit        | Parse date util          | inline samples   | call parse_date on cases           | parsed values                          | ❌ Not impl |
| FUN-1  | Functional  | GEDCOM export parity     | test.gwb         | export -> normalize -> compare     | matches expected_export.ged.norm       | ✅ Done |
| FUN-2  | Functional  | Home page rendering (EN) | test.gwb         | GET http://localhost:PORT/test     | matches expected_home.html.norm        | ✅ Done |
| FUN-3  | Functional  | Home page rendering (FR) | test.gwb         | GET with ?lang=fr                  | matches expected_home_fr.html.norm     | ✅ Done |
| INT-1  | Integration | Home page check          | test.gwb         | start gwd, GET /, assert marker    | 200 status, "geneweb" marker           | ✅ Done (#48) |
| INT-2  | Integration | Person page check        | test.gwb         | GET /?p=Charles&n=Windsor          | 200 status, name/person/id markers     | ✅ Done (#49) |
| INT-3  | Integration | Tree page check          | test.gwb         | GET /?m=TP&n=I1                    | 200 status, tree rendered              | ⏭️ Skipped (#50) |
| INT-4  | Integration | Search check             | test.gwb         | GET /?m=LR&v=John                  | 200 status, results present            | ⏭️ Skipped (#51) |
| PERF-1 | Performance | Medium import timing     | medium.ged       | import and time                    | t <= 60s and memory <= 1GB             | ❌ Not impl |

## Naming and Layout

```
tests/
├── golden/
│   ├── goldens/v1/              # versioned golden references
│   │   ├── expected_export.ged.norm
│   │   ├── expected_home.html.norm
│   │   └── expected_home_fr.html.norm
│   ├── reports/                 # validation diffs
│   └── tmp/                     # temporary test artifacts
├── unit/                        # (future) unit tests
├── integration/                 # (future) integration tests
└── performance/                 # (future) performance tests
```

## Golden Update Procedure
1) Run `LC_ALL=C.UTF-8 TZ=UTC ./scripts/golden/run_golden.sh validate` to produce a diff
2) Review `tests/golden/reports/diff.txt` to confirm the change is intentional
3) If approved, document in an ADR if the change affects compatibility
4) Run `LC_ALL=C.UTF-8 TZ=UTC ./scripts/golden/run_golden.sh create` to update goldens
5) Commit the new goldens with a clear message (e.g., "Update golden: fix date rendering")
6) Re-run validate to confirm green
