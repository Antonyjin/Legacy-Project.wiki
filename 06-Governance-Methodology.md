# Methodology

Goal: deliver safe, incremental improvements, with clear evidence (tests, CI, rollback).

## Process
- Iterations: weekly
- Ceremonies (lightweight)
  - Planning: pick 1–2 achievable slices + tests
  - Standup (as needed): blockers/next steps
  - Review: demo CI, golden diffs = 0, backup/rollback
  - Retro: what to simplify next week

## Workflow
- Issue → Branch → PR → CI → Review → Merge
- Conventional Commits (feat/fix/chore/docs/test)
- ADR for impactful decisions (toolchain, migration slices, outputs)

## Definition of Done
- Tests green (unit/functional/integration)
- Golden diffs = 0 (or ADR-approved)
- Dual-run parity (if slice behind a flag)
- Runbook/Docs updated
- Rollback path verified

## Roles
- Lead: scope/acceptance, ADR approvals
- Dev/QA: implementation + tests
- Infra helper (optional): CI + backup/restore scripts
