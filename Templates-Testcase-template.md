# Test Case: <ID> — <Title>

## Suite
Unit | Functional (Golden) | Integration | Performance | Security/Privacy

## Preconditions
- Environment (OCaml version, locale/TZ)
- Feature flags (e.g., USE_PY_SLICE=false)

## Input
- Files / fixture names
- Config / CLI flags
- Any env vars

## Steps
1) ...
2) ...
3) ...

## Expected Results
- Exit code: 0
- Outputs: files created, schema/fields, ordering rules
- Golden: equals <path to expected>
- Logs: contains/does not contain <markers>
- Performance (if perf): time <= X sec, RSS <= Y MB

## Notes
- Edge cases covered
- Known non-deterministic fields masked/normalized

## Artifacts
- Paths to produced files, diffs, screenshots (if any)
