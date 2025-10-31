# ADR-015: Container Volumes and Runtime Config

Date: 2025-10-31
Status: Accepted
Owner: Project Team

## Context
Mounting `etc/` from host caused config drift for `gwsetup_only`. We want reproducible containers.

## Decision
- Do not mount `etc/` in dev; let the container create `etc/gwsetup_only` at startup.
- Make the allowlist value configurable via env if needed.

## Consequences
+ Predictable runtime; fewer differences between machines.
- Operational override requires container restart.

## Links
- docs/DEPLOYMENT_GUIDE.md

