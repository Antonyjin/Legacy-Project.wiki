# Risk Register

| Risk                                  | Prob | Impact | Mitigation                                      | Owner     | Due       |
|---------------------------------------|------|--------|--------------------------------------------------|-----------|-----------|
| Toolchain mismatch (OCaml/opam)       | M    | H      | Pin switch; lock deps; Runbook; CI matrix (1)    | <name>    | YYYY-MM-DD|
| Behavioral drift (Python slice)       | M    | H      | Dual-run; goldens; feature flag + rollback       | <name>    | YYYY-MM-DD|
| Privacy leak (living persons)         | L    | H      | Privacy tests; manual checks; restrict demo data | <name>    | YYYY-MM-DD|
| Data corruption during import/export  | M    | H      | Backups; round-trip tests; restore SOP           | <name>    | YYYY-MM-DD|
| Time overrun (1–2 month scope)        | M    | M      | Student Edition scope; weekly milestones          | <name>    | YYYY-MM-DD|
| Flaky CI                              | M    | M      | Cache opam; deterministic locale/TZ; retries     | <name>    | YYYY-MM-DD|

Legend: Prob = L/M/H; Impact = L/M/H
