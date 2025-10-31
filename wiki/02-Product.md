# OCaml Program Overview

**Purpose**  
A legacy OCaml program intended to “reveal the origins of individuals” from input artifacts (format TBD). We preserve functionality; our work ensures it is buildable, testable, and deployable to modern environments.

**Inputs/Outputs (initial hypothesis)**  
- Inputs: legacy data files (CSV/TSV/Custom), config files  
- Outputs: computed lineage results (JSON/CSV) + logs/artifacts

**Compatibility**  
- Target OCaml version: <fill after investigation>  
- Required libraries: <list or opam file>  
- Encoding: default UTF-8; fallback handling for ISO-8859-1

**Non-Negotiables**  
- No core algorithm rewrite  
- Any behavior change requires an ADR + test updates

**TODOs**  
- [ ] Confirm exact I/O formats and schemas  
- [ ] Produce a minimal dataset for functional tests  
- [ ] Document error codes and exit statuses
