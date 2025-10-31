# ADR-011: Golden Tests Determinism Strategy

Date: 2025-10-31
Status: Accepted
Owner: Project Team

## Context
Time-dependent pages (calendar) produced diffs in CI. We need deterministic goldens.

## Decision
- Pin calendar routes to fixed date parameters using `yg`, `mg`, `dg`.
- Normalize volatile fields in golden normalization where needed.

## Consequences
+ Stable CI runs; reproducible goldens.
- Routes must be curated; some pages cannot use "today".

## Follow-ups
- Update `scripts/golden/run_golden.sh` when adding time-dependent routes.

## Alternatives Considered
- Mocking time inside GeneWeb (rejected: invasive to OCaml runtime).

## Links
- docs/GOLDEN_TESTS.md
