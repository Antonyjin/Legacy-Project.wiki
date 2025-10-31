# DevOps Roadmap (vision)

> Transparency: this page describes the target state; it is not implemented yet.

## Today (implemented)
- GitHub Actions CI/CD: quality gates (Ruff, Black, Pylint, Mypy, Bandit, pip-audit) + blocking tests (unit/integration); golden tests on‑demand
- Runtime: docker-compose or systemd with `gwd:2317` and Python proxy `2318`

## Next steps (short term)
- Dedicated Docker images (proxy, gwd) and a container registry
- Reverse proxy/TLS (nginx/Caddy) + security headers
- Centralized logs and health checks

## Following steps (mid term)
- Terraform (IaC) to describe and deploy infra via CI (VPC/LB/DNS/certs)
- Monitoring: Prometheus + Grafana (metrics, alerts)
- Secrets management (AWS Secrets Manager/SSM or equivalent)

## Ambition (long term)
- Kubernetes: auto‑scaling, rolling/blue‑green, HPA; ingress + cert‑manager
- Full observability: logs, metrics, traces (correlated)

## 3‑line summary
- Today: CI/CD + docker‑compose
- Next: Docker images + reverse proxy/TLS + logs/health
- Later: Terraform → Kubernetes + Grafana/Prometheus

