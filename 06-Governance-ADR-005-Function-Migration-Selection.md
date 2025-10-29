# ADR-005: Function Migration Selection Strategy

**Date**: 2025-10-20
**Status**: Accepted
**Owner**: Project Team
**Supersedes**: None

## Context

We need to migrate OCaml functions to Python as part of the Strangler Fig pattern. With limited time (3-week sprint) and the requirement to achieve >80% test coverage, we must prioritize which functions to migrate first.

### Constraints
- **Time**: 3-week sprint (October 8-29, 2024)
- **Scope**: 10 functions to migrate (per sprint plan)
- **Risk**: Legacy system must remain fully functional
- **Testing**: All migrations must be validated via Golden Master tests
- **Defense**: Must justify selections for academic evaluation

### Challenges
- GeneWeb codebase is large and complex
- Not all functions are equally important or testable
- Some functions have high dependencies (harder to migrate)
- Need to demonstrate strategic thinking in selection

## Decision

We will use a **data-driven, risk-based selection strategy** prioritizing:

1. **High-frequency, user-facing functions** (maximum impact)
2. **Independent, pure functions** (low risk, easy to validate)
3. **Core utilities** (foundational, used throughout the system)
4. **Manageable complexity** (can be migrated and tested in 3 weeks)
5. **Strong test coverage potential** (can validate via HTTP/CLI)

### Selected Functions (10 total)

| Function | OCaml Module | Rationale | Issue |
|----------|--------------|-----------|-------|
| `Name.lower` | `name.ml` | Core search functionality, high frequency | MIG-001 |
| `Name.strip` | `name.ml` | Search normalization, simple pure function | MIG-002 |
| `string_of_int_sep` | `mutil.ml` | Locale-specific formatting, user-facing | MIG-003 |
| `decode` / `extract_assoc` | `mutil.ml` | HTTP parsing, critical for all requests | MIG-004 |
| `leap_year` / `nb_days_in_month` | `date.ml` | Date validation, foundational | MIG-005 |
| `compare_dmy` / `compare_date` | `date.ml` | Date comparison, complex but critical | MIG-006 |
| `strip_c` / `purge` / `contains_forbidden_char` | `name.ml` | String sanitization, security-critical | MIG-007 |
| `roman_of_arabian` | `mutil.ml` | Display formatting, user-facing | MIG-008 |
| `encode` (URL encoding) | `mutil.ml` | HTTP safety, security-critical | MIG-009 |
| HTML escaping (scattered) | Various | XSS prevention, security-critical | MIG-010 |

### Selection Criteria Applied

✅ **Usage Frequency**: Functions used in 80%+ of requests (names, dates, HTTP parsing)  
✅ **User Impact**: Direct impact on user experience (display, search, safety)  
✅ **Independence**: Pure functions with minimal dependencies  
✅ **Testability**: Can be validated via HTTP black-box tests  
✅ **Complexity**: Manageable (no deep database access, no complex state)  
✅ **Security**: XSS prevention and input sanitization prioritized  

## Consequences

### Positive ✅
- **Strategic selection** demonstrates thoughtful planning
- **High-impact functions** maximize visible value
- **Low-risk migration** (pure functions, good test coverage)
- **Defense-ready** with clear justification for each selection
- **Incremental approach** allows validation at each step
- **Testable** via existing black-box testing strategy

### Trade-offs ⚠️
- **Not exhaustive**: Only 10 functions migrated (many more remain)
- **Utility-focused**: Database operations and complex algorithms deferred
- **Time-constrained**: Some potentially valuable migrations not included

### Follow-ups 📝
- Document selection rationale in `docs/MIGRATION_FUNCTION_SELECTION.md`
- Document individual justifications in `docs/WHY_MIGRATE_EACH_FUNCTION.md`
- Track migration progress in `docs/MIGRATION_STATUS.md`
- Update ADR index with completed migrations

## Safeguards / Acceptance Criteria

### Tests Required
- ✅ **Unit Tests**: Python UT validate each migrated function (322 total)
- ✅ **Golden Master**: Must produce identical outputs (OCaml vs Python)
- ✅ **Integration Tests**: Validate HTTP integration (28+ tests)
- ✅ **Functional Tests**: Validate user workflows (14+ tests)

### Validation
- ✅ **OCaml baseline**: Golden Master locked with OCaml outputs
- ✅ **Python parity**: All tests pass with Python implementation
- ✅ **Zero regression**: Golden Master diff == 0
- ✅ **Performance**: No significant degradation (<5% overhead acceptable)

### Rollback Plan
- ✅ **Feature flags**: Python implementations behind flags (default: OCaml)
- ✅ **Dual-run**: Both paths executable simultaneously
- ✅ **Instant rollback**: Flag OFF → immediate OCaml fallback
- ✅ **Legacy preserved**: OCaml code remains untouched

### Security/Privacy Impact
- ✅ **No new vulnerabilities**: Migrated functions maintain security properties
- ✅ **XSS prevention**: HTML escaping functions preserve XSS protection
- ✅ **Input validation**: String sanitization functions maintain validation
- ✅ **Privacy**: No change to data handling or access controls

## Alternatives Considered

1. **Migrate all utility functions** (50+ functions)
   - ❌ Rejected: Too many for 3-week sprint, risk of incomplete work

2. **Migrate complex algorithms first** (search, relationship calculation)
   - ❌ Rejected: High risk, difficult to test, dependencies on other components

3. **Random selection** (arbitrary functions)
   - ❌ Rejected: Not strategic, poor defense justification

4. **Migrate only simple functions** (low complexity only)
   - ❌ Rejected: Too limiting, misses high-impact functions

5. **Migrate database operations first**
   - ❌ Rejected: Too risky, requires extensive testing, high complexity

6. **Selected approach: Data-driven, risk-based** ✅
   - ✅ **Selected**: Balances impact, risk, testability, and timeline

## Links

- **ADR Index**: [[06-Governance-ADR-Index]]
- **Related ADRs**: 
  - [[06-Governance-ADR-004-Python-Testing]] - Testing strategy
  - [[06-Governance-ADR-Intro-Python]] - Python introduction
- **Migration Strategy**: [[06-Governance-Migration-Strategy]]
- **Selection Rationale**: `docs/MIGRATION_FUNCTION_SELECTION.md`
- **Individual Justifications**: `docs/WHY_MIGRATE_EACH_FUNCTION.md`
- **Migration Status**: `docs/MIGRATION_STATUS.md`

---

**Decision Date**: January 2025  
**Defense Date**: October 29, 2024 (past, documented for reference)

