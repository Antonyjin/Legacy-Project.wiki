# Scope & Constraints

**In Scope**  
- Build, test, and deploy the legacy OCaml program  
- Stabilize execution via wrappers, scripts, infra changes  
- Add tests (unit/functional/integration/perf) and CI  
- Security hardening and compliance documentation

**Out of Scope**  
- Rewriting or altering the core OCaml algorithm/logic  
- Changing observable outputs (except documented bug fixes via ADR)

**Constraints**  
- Program behavior must remain stable (golden tests)  
- Minimal changes to source; prefer non-intrusive adapters  
- Defense due: **Oct 20–24**  
- Data sensitivity: apply GDPR guidance if personal data is processed
