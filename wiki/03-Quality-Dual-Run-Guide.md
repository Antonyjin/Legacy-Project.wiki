# Dual-Run Guide (OCaml vs Python)

## Goal
Prove Python slice equals the OCaml behavior before enabling in production.

## Process
1) Run OCaml path -> capture outputs (JSON/CSV/HTML snippets) and checksums.
2) Run Python path with identical inputs and config.
3) Normalize outputs (encoding, line endings, sorted keys).
4) Compare: byte or checksum equality; if not possible, structural diff with a whitelist of ignorable fields (time, build id).
5) Publish artifacts in CI; fail on diffs.

## CI Hints
- Use a matrix job that runs both paths and a compare step.
- Store golden diffs and perf CSV as artifacts.
- Gate merges on “diff == 0”.

## Shadow Mode
- In staging, run both paths; serve OCaml results; log/compare Python results for confidence.
