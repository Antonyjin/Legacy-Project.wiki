# ADR-013: Query String Semantics Compatibility

Date: 2025-10-31
Status: Accepted
Owner: Project Team

## Context
GeneWeb uses semicolons (`;`) to separate query parameters in gwsetup. Many Python frameworks normalize to `&`.

## Decision
- Preserve the original `request.query_string` for admin passthrough to retain `;`.
- Do not rebuild query strings from parsed dicts for gwsetup routes.

## Consequences
+ Admin UI remains functional through proxy.
- Proxy code must treat admin queries as opaque strings.

## Links
- docs/PYTHON_PROXY_SERVER.md

