# Security Audit and Vulnerability Management

## Scope
Secure build, test, and runtime without altering core behavior.

## Attack Surface
- GEDCOM import/export and base storage I/O
- Templating/rendering and HTTP endpoints in gwd
- Admin actions (edits, imports)
- Third-party libraries and transitive dependencies
- Secrets/keys, temporary files, backups

## Controls
- Static analysis and linting for OCaml and scripts
- Dependency scanning with SBOM and vulnerability reports
- Secrets scanning on commits and artifacts
- Runtime hardening:
  - least-privilege service user
  - read-only filesystem where possible
  - locked-down temp directories
  - restricted network egress when appropriate

## Privacy and GDPR
- Treat genealogical data as personal data
- Enforce privacy settings (for example hide living persons) in pages and exports
- TLS via reverse proxy; force HTTPS and proper security headers
- Access control for admin/edit endpoints
- Backups encrypted and access-controlled; documented deletion/rectification flow

## Vulnerability Management
- Triage by CVSS and project impact
- Mitigation: patch, pin, or compensating control
- Verification: re-test and note in release docs
- Track issues with severity/priority and link to ADRs if behavior changes
