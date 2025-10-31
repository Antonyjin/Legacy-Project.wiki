# Environments (GeneWeb)

## Goals
- Dev: fast local iteration.
- Staging: production-like checks with privacy and access control.
- Prod: stable, secure, monitored.

## Dev
- gwd runs locally on a non-standard port (example 2317).
- bases/ kept under repo or user home.
- Use sample or anonymized GEDCOM data.
- Feature flags default OFF; enable for tests only.

## Staging
- gwd bound to localhost, exposed via reverse proxy (nginx/Apache).
- HTTPS enforced; basic auth to prevent indexing and leaks.
- Use anonymized but realistic bases; nightly backup.
- Dual-run allowed in shadow mode; do not serve Python results yet.

## Production
- Reverse proxy with TLS and security headers.
- bases/ on durable storage with daily encrypted backups.
- Logs shipped to central storage; minimal PII in logs.
- Feature flags toggled via config or env; rollback tested.

## Version Matrix
- OS base image
- OCaml version (opam switch)
- gwd/tools versions (commit/tag)
- Template set revision
- Reverse proxy version
