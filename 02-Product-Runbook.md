# Runbook (Execution and Ops)

This runbook describes how to build, run, import/export, and operate GeneWeb without changing core behavior.

## Prerequisites
- OCaml and opam installed.
- Build tooling per repository (make or dune, as documented).
- Free port for the web daemon.
- Shell tools for backups (tar, gzip).

## Setup and Build

```bash
git clone https://github.com/geneweb/geneweb.git
cd geneweb
```

## Create a project-local opam switch (pick a version supported by the repo tag)

```bash
opam switch create . <ocaml-version>
eval "$(opam env)"
```

## Install dependencies and build

```bash
opam install . --deps-only -y
make # or: dune build (use the method documented in the repo)
```

## Directory Conventions
- bases/ : GeneWeb base(s) storage (one directory per base).
- etc/ or config path : templates/skins/configuration (naming may vary by version).
- log/ : server logs if configured.

## Import a GEDCOM (example)

```bash
mkdir -p GeneWeb/bases
```

Replace input.ged and basename with your files.
Use the repo-provided import tool from this repo layout:

```bash
GeneWeb/gw/ged2gwb input.ged -o GeneWeb/bases/basename
```

## Start the server (gwd)

Example: run gwd on port 2317 with a base named "demo"

```bash
# macOS (bundled binaries)
GeneWeb/gw/gwd -hd GeneWeb/gw -bd GeneWeb/bases -p 2317 -lang en

# Linux (download official binaries and point to this repo’s hd/bd)
gw-linux/gw/gwd -hd GeneWeb/gw -bd GeneWeb/bases -p 2317 -lang en
```

Then open `http://localhost:2317/test/?m=NG` (or `http://localhost:2317/base/?m=NG`)

Common flags (may vary by version):

- -bd DIR : bases directory
- -p PORT : HTTP port
- -lang CODE : language
- -base NAME : default base to serve
- -log FILE/DIR : logging destination

## Export GEDCOM (example)

Use the appropriate tool from the repo to export, for example:

```bash
GeneWeb/gw/gwb2ged GeneWeb/bases/basename -o export.ged
```

## Reverse Proxy (optional)
- Put nginx or Apache in front of gwd.
- Enforce HTTPS, set X-Forwarded-* headers, and optionally require auth.
- Bind gwd to localhost and let the proxy expose the public port.

## Backups

Stop edits or quiesce gwd, then back up the base directory

```bash
tar -czf backup-$(date +%F).tgz bases/BASENAME
```

## Exit Codes and Troubleshooting
- Port in use -> change -p or stop the conflicting service.
- Permission errors -> ensure the service user can read/write bases/.
- Encoding/import issues -> set LC_ALL=C.UTF-8 and validate GEDCOM before import.
- Template/skin problems -> confirm expected template paths; clear caches if any.
- **"Failed - unbound var sosa_ref.key"**: Certain templates (tree view, search with Sosa) require a Sosa reference person configured in the database.
  - **Impact**: Tree and search pages return HTTP 400 without Sosa configuration.
  - **Solutions**: Configure a Sosa root via `gwsetup` (production), or skip these routes in CI/testing.
  - **Note**: CI smoke tests check only home and person pages; tree/search require manual setup.
  - **Documentation**: See `docs/Issues/ISSUE_50_SKIPPED.md` and `docs/Issues/ISSUE_51_SKIPPED.md` for detailed analysis.
- **Golden test failures (whitespace differences)**: GeneWeb HTML uses UTF-8 non-breaking spaces (`\xC2\xA0`) which vary between environments.
  - **Solution**: Golden script converts NBSP to regular spaces before comparison.
  - **Regenerate**: Run `./scripts/golden/run_golden.sh create` if intentional changes are made.

## Deterministic Settings and CI Smoke Test

**Deterministic Environment**  
Always set these before running tests or exports for reproducibility:
```bash
export LC_ALL=C.UTF-8 TZ=UTC
```

**Golden Tests**  
Golden tests validate that OCaml behavior remains stable:

```bash
# From repo root
./scripts/golden/run_golden.sh validate
```

This will:
- Export GEDCOM from `test.gwb`
- Start `gwd` and fetch home pages (EN + FR), person page (Charles Windsor), family page, calendar page, first name list, surname list, statistics page, descendant list (Elizabeth Windsor), and ancestor list (Charles Windsor)
- Verify person page contains required fields (name, person, id markers)
- Verify first name and surname lists are alphabetically sorted with counts
- Verify statistics page contains base stats (person count, family count, distribution)
- Verify descendant and ancestor lists contain hierarchical structures
- Normalize volatile data (random IDs, ages, timestamps, NBSP)
- Compare normalized outputs against stored references in `tests/golden/goldens/v1/`

If tests fail, review `tests/golden/reports/diff.txt` to confirm changes are intentional.

**Manual Smoke Test**
For ad-hoc testing:
- Build binaries
- Spin up gwd on a test port
- Import a tiny GEDCOM, fetch key pages, assert HTTP 200 and known markers

## Install from a Release (alternative to building)
1) Download `geneweb-vX.Y.Z.tgz` from GitHub Releases and verify with the `.sha256`
2) `tar -xzf geneweb-vX.Y.Z.tgz`
3) Run: `./bin/gwd -bd bases -p 2317 -lang en`

## Example

```bash
mkdir -p GeneWeb/bases
GeneWeb/gw/ged2gwb input.ged -o GeneWeb/bases/demo
GeneWeb/gw/gwd -bd GeneWeb/bases -p 2317 -lang en -base demo
```

---

### Finalization (Oct 2025)
- Status: Finalized for production handoff (OCaml backend + Python proxy).
- Admin access via proxy: `/admin` (see [[06-Governance-ADR-010-Admin-Access-Policy]]).
- Golden tests stabilized; see [[06-Governance-ADR-011-Golden-Tests-Determinism]].
- CI quality gates (Black/Ruff/Pylint/Mypy/Bandit); see [[06-Governance-ADR-007-CI-Quality-Gates]].
