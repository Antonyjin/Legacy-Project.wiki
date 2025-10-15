# Conventions & Documentation

## Documentation Standards
- One README per top-level component (how to build, run, test).
- Stable Runbook under 02-Product/Runbook.
- ADRs for decisions that affect behavior, formats, tooling, or delivery.
- Diagrams: use ASCII or Markdown; avoid tool-specific embeds that don’t render on GitHub Wiki.
- Changelogs per release with Security/Fixed/Changed/Added sections.

## Coding Conventions
- OCaml:
  - Prefer ocamlformat if compatible with the repo; otherwise document manual style (indentation, naming).
  - Pure functions where possible; explicit types on public functions.
  - Clear error handling; avoid silent failures; return non-zero exit codes on errors.
- Scripts (bash/python):
  - Bash: `set -euo pipefail`; quote variables; use shellcheck.
  - Python: PEP8/flake8; black formatting; type hints (mypy) on new modules.
- Logging:
  - Structured key=value lines; include context (base name, request id, route).
  - No secrets; log levels: trace, debug, info, warn, error.

## Git & PR Flow
- Branch naming: `feat/...`, `fix/...`, `chore/...`, `docs/...`, `test/...`.
- Conventional Commits (examples):
  - `feat(import): add gedcom normalization step`
  - `fix(render): avoid leaking birth year for living persons`
  - `chore(ci): add dual-run job`
- PR checklist:
  - Tests pass (unit/functional/integration/perf).
  - Golden diffs reviewed (0 unless ADR approved).
  - Security notes updated if relevant.
  - Docs/Runbook/ADR updated.

## Issue & Label Conventions
- Labels (minimal set):
  - `type:bug`, `type:feat`, `type:chore`, `type:docs`, `type:test`
  - `prio:P0`, `prio:P1`, `prio:P2`
  - `severity:S1..S4`
- Templates: use Bug Report, Test Case; link to ADR when behavior may change.

## Backwards Compatibility Rules
- No change to HTML or GEDCOM outputs without ADR + golden updates.
- Default privacy settings must not regress (hide living persons).
- Exported files must be reproducible (same inputs -> same outputs).
