# ADR-011: Golden Tests Determinism Strategy

Date: 2025-10-31
Status: Accepted
Owner: Project Team

## Context
Time-dependent pages (calendar) produced diffs in CI. We need deterministic goldens.

## Decision
- Pin calendar routes to fixed date parameters using `yg`, `mg`, `dg`.
- Normalize volatile fields in golden normalization where needed.

### Deterministic Environment

Set locale and timezone for stable output in golden tests:

```bash
export LC_ALL=C.UTF-8
export TZ=UTC
```

### Route Pinning (Examples)

- Calendar (Gregorian): `?m=CAL&cal=greg&yg=2020&mg=01&dg=15`
- Calendar (French): `?m=CAL&cal=fr&yg=1793&mg=01&dg=01`
- Stats with fixed lang: `?m=STAT&lang=en`

### Normalization Rules

When creating or validating goldens, normalize the following fields:

- Timestamps and dates not controlled by parameters
- Generated IDs, CSRF tokens, or session-related values
- Whitespace differences (collapse multiple spaces, trim)

See `docs/GOLDEN_TESTS.md` for the canonical normalization steps used by `scripts/golden/run_golden.sh`.

## Consequences
+ Stable CI runs; reproducible goldens.
- Routes must be curated; some pages cannot use "today".

## Follow-ups
- Update `scripts/golden/run_golden.sh` when adding time-dependent routes.
 - Add new routes to the allowlist with pinned params.

## Alternatives Considered
- Mocking time inside GeneWeb (rejected: invasive to OCaml runtime).

## Links
- docs/GOLDEN_TESTS.md

