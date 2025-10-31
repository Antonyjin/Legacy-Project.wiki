# ADR-014: Redirect and URL Rewriting Rules

Date: 2025-10-31
Status: Accepted
Owner: Project Team

## Context
gwsetup returns absolute links and redirects to `geneweb:2316` or `geneweb:2317`. The proxy must keep navigation under its domain.

## Decision
- Rewrite `Location` headers to proxy-relative paths.
- In HTML, rewrite `href`, `action`, and `src` for gwsetup pages to include `/admin` when needed.

## Consequences
+ Consistent UX via proxy; works with port mappings.
- Rewriter must be maintained when upstream markup changes.

## Links
- docs/PYTHON_PROXY_SERVER.md

