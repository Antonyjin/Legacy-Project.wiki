# OCaml Program Overview

## Purpose
GeneWeb is a legacy OCaml genealogy suite that serves and maintains family trees through a web daemon (gwd).
Our goal is to keep observable behavior unchanged while making the system buildable, testable, and deployable on modern environments.

## Inputs and Outputs
- Inputs: GEDCOM files, existing GeneWeb base directories (often under bases/), configuration files, templates/skins.
- Outputs: rendered HTML pages via gwd, exported GEDCOM, updated base files, and logs.

## Main Components
- gwd: GeneWeb web server/daemon that serves pages and handles edits.
- Tools (for example gw utilities): import/export and maintenance helpers.
- Bases: on-disk storage of persons, families, notes.
- Templates/Skins: presentation of pages rendered by gwd.

## Non-negotiables
- Preserve database semantics, import/export behavior, and page rendering rules.
- Any change to formats or templates requires an ADR and updated golden tests.

## Open TODOs
- Confirm supported OCaml version and build toolchain for the chosen repo tag.
- Define where bases/ reside per environment (dev, staging, prod).
- Prepare small anonymized GEDCOM fixtures for tests.
- Document default privacy settings for living persons (hide living).

## Migration Note
No front-end modernization in this phase. New logic may be introduced in Python behind feature flags, with strict parity to legacy behavior. See [[Compatibility Contract|02-Product/Compatibility-Contract]].

---

### Finalization (Oct 2025)
- OCaml remains the authoritative backend; Python proxy introduced for routing and future migration.
- Admin (gwsetup) routed via `/admin` through the proxy.
