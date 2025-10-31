# ADR-012: Python Proxy Security Posture

Date: 2025-10-31
Status: Accepted
Owner: Project Team

## Context
The proxy calls subprocesses and internal HTTP services. We need clear security rules enforced by CI.

## Decision
- Subprocess: `shell=False`, fixed arg lists; allow only whitelisted binaries.
- HTTP: internal-only (localhost/container network) with timeouts.
- Bandit is a gate; use targeted `# nosec` with rationale for safe patterns.
- Avoid bare `except/pass`.

## Consequences
+ Consistent hardening; fewer false positives.
- Minor code verbosity (timeouts, annotations).

## Links
- docs/CODE_QUALITY.md
- docs/PYTHON_PROXY_SERVER.md

