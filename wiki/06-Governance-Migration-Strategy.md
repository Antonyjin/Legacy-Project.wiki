# Migration Strategy (Strangler Pattern)

## Principle
Stabilize first (build, tests, backups, rollback). Introduce new logic in small slices behind feature flags. Prove parity (dual-run) before cutover. Keep instant rollback.

## Steps (per slice)
1) Identify a bounded slice (parser/transform/export step).
2) Create a seam (CLI command or small adapter) to isolate the slice.
3) Implement the slice in Python behind a feature flag (default OFF).
4) Dual-run in CI: OCaml vs Python on identical inputs; normalize; compare; diff must be 0.
5) Shadow in staging (optional): run both paths; serve OCaml; log diffs only.
6) Cutover: enable the flag; keep rollback ready.
7) Monitor; after sustained stability, retire the legacy path for that slice.

## Acceptance Criteria (must meet before enabling)
- Functional parity: diffs == 0 across representative datasets
- Performance within agreed thresholds
- No new S1/S2 defects; logs clean
- Runbook + docs updated; rollback SOP verified

## Rollback
- Feature flag OFF instantly reverts to OCaml path
- Keep both paths buildable for at least 1–2 releases after cutover
