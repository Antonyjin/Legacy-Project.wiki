# ADR-010: GeneWeb Admin Access Policy

Date: 2025-10-31
Status: Accepted
Owner: Project Team

## Context
Admin (gwsetup) is needed at dev time, but must be restricted in production. The proxy exposes `/admin` and we generate `gwsetup_only` at runtime.

## Decision
- In development: write `etc/gwsetup_only` with `0.0.0.0` and expose via proxy `/admin`.
- In production: set `gwsetup_only` to a specific IP/CIDR or disable external exposure of `/admin`.
- Access must go through the proxy for URL/redirect rewriting.

## Consequences
+ Simple dev setup; consistent admin UX through proxy.
- Requires configuration discipline in prod.

## Safeguards
- Document how to replace `gwsetup_only` and restart.
- Ensure admin port is not internet-exposed directly.

## Alternatives Considered
- Expose gwsetup directly (rejected: inconsistent UX, security).

## Links
- [[06-Governance-ADR-009-Python-Proxy-Framework-Selection]]
- docs/PYTHON_PROXY_SERVER.md

