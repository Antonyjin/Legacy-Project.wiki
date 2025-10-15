# What is Legacy Code?

**Definition**  
Legacy code = software inherited from earlier eras whose toolchains, dependencies, or design are outdated. Risk sources: obsolete compilers/libraries, unclear requirements, missing tests, undocumented behavior, historic data formats, and fragile builds.

**Golden Rule**  
> Preserve observable behavior. Encapsulate, adapt around it, add tests, and automate deployment—**but do not rewrite the core**.

**Primary Risks**  
- Behavioral drift during refactoring  
- Incompatible toolchains (OCaml versions/opam packages)  
- Character encodings (ISO-8859-1 ↔ UTF-8), date/time quirks  
- Hidden I/O side-effects, file format assumptions  
- Security pitfalls (unsafe deserialization, shelling out, temp files)

**Strategy**  
- Freeze current behavior with **characterization tests** (golden outputs)  
- Add **adapters/wrappers** instead of invasive changes  
- Introduce CI + reproducible builds (opam switch, lockfiles)  
- Document invariants and constraints (see Scope)
