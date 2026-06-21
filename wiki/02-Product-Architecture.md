# Architecture and Data Flow

## Components
- Browser/Client -> HTTP to gwd (GeneWeb daemon).
- gwd -> read/write Bases (filesystem).
- Templates/Skins -> used by gwd to render HTML pages.
- Import/Export -> GEDCOM <-> Bases with tools.

## ASCII Schematic

```
┌───────────────┐
│   Browser     │
└──────┬────────┘
       │  HTTP
       v
┌────────────────────┐
│   gwd (web daemon) │
└───┬─────────┬──────┘
    │         │
    │         └─────────► uses Templates/Skins ──► renders HTML pages
    │
    └── read/write ─────► Bases directory (on disk)
             │
             ├──────────► Import GEDCOM  ──► into Bases
             └◄───────── Export GEDCOM  ◄── from Bases

```

## Cross-cutting Concerns
- Authentication and privacy rules (for example hide living persons).
- Logging, audit trail of edits, and error handling.
- Backups and integrity checks for Bases.
- Deterministic behavior: fixed locale/timezone where applicable.
- Reverse proxy in front of gwd for TLS and access control (optional).

## Risks and Mitigations
- Privacy leaks in pages or exports -> enable privacy options; test that living persons are hidden.
- Encoding and legacy data quirks -> standardize on UTF-8 where possible; validate during import.
- Corruption of Bases -> take backups before import/upgrade; verify integrity; restore procedures documented.

## Ports
- Historically: `gwsetup` 2316, `gwd` 2317
- You can change with flags (see Runbook); ensure links and docs consistently use the chosen ports

---

### Finalization (Oct 2025)
- Python proxy in front of OCaml gwd/gwsetup (see [[06-Governance-ADR-009-Python-Proxy-Framework-Selection]]).
- URL/redirect rewriting rules documented (see [[06-Governance-ADR-014-URL-Rewriting-Rules]]).
- Semicolon query compatibility for gwsetup (see [[06-Governance-ADR-013-Query-String-Compatibility]]).
