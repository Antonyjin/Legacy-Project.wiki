# Feature Flags and Rollback

## Flags
- One flag per migrated slice; default OFF.
- Flags configurable via env variables or config file (documented in Runbook).

## Cutover
- Enable flag only after dual-run parity and perf thresholds are met.
- Monitor logs and metrics; keep ability to disable instantly.

## Rollback
- Disabling the flag reverts to OCaml path without redeploy.
- Keep both code paths buildable for at least two releases after cutover.
