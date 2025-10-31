# Security Hardening (Deployment)

## Scope
Guidelines to safely run GeneWeb (OCaml `gwd`/`gwsetup`) and the Python proxy in demo or internet-facing environments.

## Network Exposure
- Do not expose `gwsetup` publicly. Restrict by IP, VPN, or SSH tunnel.
- Place `gwd` and the Python proxy behind a reverse proxy (nginx/Caddy) with HTTPS.
- Prefer loopback binding for backends: `127.0.0.1:2317` (gwd), `127.0.0.1:2318` (proxy), and publish only the reverse proxy port.

## Process & Users
- Run services as a dedicated non‑root user; use systemd units with `User=` and `ProtectSystem=strict` where possible.
- Limit capabilities; avoid `sudo` in runtime scripts.

## Configuration
- Pin locale/timezone for deterministic behavior where needed: `LC_ALL=C.UTF-8`, `TZ=UTC`.
- Keep bases and logs on separate volumes; set correct permissions (read‑only for public instances where appropriate).

## Headers & Rate Limiting
- Add security headers at the reverse proxy:
  - `Content-Security-Policy: default-src 'self'` (tune for GeneWeb assets)
  - `X-Content-Type-Options: nosniff`
  - `Referrer-Policy: no-referrer-when-downgrade`
  - `X-Frame-Options: SAMEORIGIN`
- Apply basic rate limiting on public endpoints to mitigate scraping.

## Authentication
- Admin access (`gwsetup`) should be IP‑restricted; if exposed, protect with basic auth at the proxy and strong passwords.
- Do not store credentials in the repo; use environment variables or secrets storage.

## Subprocess Safety (Python Proxy)
- Never use `shell=True`.
- Pass absolute binary paths and validated arguments.
- Sanitize/whitelist query parameters before invoking subprocesses.

## Dependency & Image Hygiene
- Regularly run `pip-audit` and `bandit` on `python_app/`.
- Keep base images updated if containerizing; apply OS security updates.

## Backups & Recovery
- Back up `GeneWeb/bases/` regularly; test restore procedures.
- Keep at least one prior release artifact for rollback.

## Monitoring
- Forward access/error logs to a central location.
- Track uptime and basic latency.

## Checklist
- [ ] Reverse proxy with HTTPS in front of backends
- [ ] `gwsetup` not publicly reachable
- [ ] Non‑root service users
- [ ] Security headers and rate limiting
- [ ] Deterministic env for testing (LC_ALL, TZ)
- [ ] Regular dependency scans (Bandit, pip‑audit)
- [ ] Backups configured and tested

