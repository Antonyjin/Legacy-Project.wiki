# Compatibility Contract

## Scope
When replacing a slice, new outputs must match legacy behavior.

## Rules
- I/O schemas: same fields, types, and ordering.
- Sorting: identical for equal inputs.
- Encodings: default UTF-8; accept legacy input encodings; outputs normalized.
- Whitespace/formatting: normalized for comparisons (avoid false diffs).
- Exit codes/messages: same codes; messages semantically equivalent.

## Verification
- Contract tests per slice.
- Golden files for representative and edge cases.
- Dual-run in CI with diff artifacts (fail if diffs != 0).
