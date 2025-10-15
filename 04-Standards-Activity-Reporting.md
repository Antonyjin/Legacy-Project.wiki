# Activity Reporting

## Cadence
- Weekly status report shared in the repo (issue or wiki).
- Brief daily standup notes (if needed).

## Weekly Report Template
- Progress:
  - What shipped (features/tests/infra)
  - ADRs proposed/accepted
- Quality:
  - Test status (unit/functional/integration/perf)
  - Golden diffs (0 unless accepted via ADR)
  - Open defects by severity (S1..S4)
- Security/Privacy:
  - New findings and mitigations
  - SBOM/vuln scan highlights
- Risks:
  - Top 3 risks and mitigations
- Next Week:
  - Planned slices, acceptance criteria (diff=0, perf thresholds)
  - ETA

## Metrics to Track (lightweight)
- CI pass rate and duration.
- Number of golden diffs detected/approved.
- Dual-run parity runs (count of consecutive 0-diff runs).
- Import and key page latency versus thresholds.

## Communication Channels
- GitHub Issues/PRs with labels and templates.
- Wiki updates for Runbook and ADRs.

## Definition of Done
- Code + tests + docs updated (Runbook/ADR).
- CI green; dual-run parity for a slice is 0 diffs.
- Rollback path documented and tested.
