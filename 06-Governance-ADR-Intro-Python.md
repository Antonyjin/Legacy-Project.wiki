# ADR-Intro-Python — Introduce Python via Strangler Pattern
Date: 2025-10-07
Status: Accepted
Owner: <your name>

Context: We must modernize GeneWeb safely and quickly without changing behavior.

Decision: Allow small Python slices behind adapters and feature flags (default OFF). Legacy OCaml stays source of truth.

Alternatives: Big rewrite; OCaml-only; FFI. Rejected for risk/time/coupling.

Safeguards: Dual-run parity (diff==0); Compatibility Contract; perf thresholds; rollback; privacy/security unchanged.

Exit criteria: After sustained 0-diff + no incidents, we can retire the OCaml path for that slice.

Links: Migration Strategy, Compatibility Contract, Dual-Run Guide, Test Policy.
