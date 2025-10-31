# ADR-008: Golden Test Re-enablement Strategy

**Date**: 2025-10-23
**Status**: Accepted  
**Owner**: Project Team  
**Supersedes**: None

## Context

Golden Master tests were **disabled in CI** during the initial testing phase. They need to be **re-enabled strategically** during the Python migration to validate that Python implementations produce identical outputs to OCaml.

### Current Status
- **Golden Tests**: ✅ Implemented (12 tests for HTML pages + GEDCOM)
- **CI Status**: 🚫 **Disabled** (commented out in `.github/workflows/ci.yml`)
- **Golden References**: ✅ Locked (OCaml baseline captured in `tests/golden/goldens/v1/`)
- **Normalization**: ✅ Complete (handles timestamps, ages, whitespace, non-breaking spaces)

### Why Disabled
Golden tests are currently disabled because:
1. **Stable baseline needed**: Must lock OCaml behavior before Python comparison
2. **Migration phase**: Will be used to validate Python parity (not needed yet)
3. **CI stability**: Avoid flaky failures during active development

### Requirements
- **Zero regression**: Python must produce identical outputs to OCaml
- **Selective re-enablement**: Only re-enable when ready to validate Python
- **Clear process**: Defined steps for re-enabling and validation
- **Rollback plan**: Can disable again if issues arise

## Decision

We will use a **phased re-enablement strategy** aligned with migration progress:

### Phase 1: OCaml Baseline Lock (✅ COMPLETE)
**When**: Initial testing phase (Week 1)  
**Status**: ✅ Done

- ✅ **12 Golden Master tests** implemented
- ✅ **OCaml baseline captured** (`tests/golden/goldens/v1/`)
- ✅ **Normalization strategy** defined (ADR-003)
- ✅ **Golden tests disabled in CI** (to avoid flaky failures)

**Validation**: Golden references represent stable OCaml behavior

### Phase 2: Migration Validation (🔄 IN PROGRESS)
**When**: During Python function migration (Week 2-3)  
**Status**: 🔄 Planned

**Re-enablement Criteria**:
1. ✅ At least 3 utility functions migrated to Python
2. ✅ Python functions integrated into server (feature flags)
3. ✅ Python server can serve same routes as OCaml
4. ✅ Normalization strategy verified (no flaky differences)

**Process**:
```
1. Migrate utility function (e.g., name_lower, HTML escaping)
2. Integrate into Python server (behind feature flag, default: OFF)
3. Run golden tests with Python server (flag ON)
4. Compare outputs to OCaml baseline (goldens/v1/)
5. If diff == 0 → migration validated ✅
6. If diff > 0 → investigate differences, fix or document
```

**Selective Re-enablement**:
- Start with **HTML page tests only** (home, person, family)
- Add **GEDCOM export/import** tests after HTML validation
- Enable **all 12 tests** when 50%+ functions migrated

### Phase 3: Full Validation (⏳ FUTURE)
**When**: After all 10 functions migrated (Post Week 3)  
**Status**: ⏳ Planned

**Full Re-enablement**:
- ✅ All 12 golden tests active
- ✅ Python server default (OCaml fallback via feature flags)
- ✅ Continuous validation (every CI run)
- ✅ Zero tolerance for differences (unless ADR-approved)

## Re-enablement Process

### Step 1: Prepare Python Server
```python
# Python server must handle same routes as OCaml
# Example: Flask server with migrated functions

@app.route('/test')
def home():
    # Use migrated name_lower() for search
    # Use migrated escape_html() for rendering
    # Compare output to OCaml baseline
```

### Step 2: Run Golden Tests with Python
```bash
# Enable Python server via feature flag
export GENEWEB_PYTHON_ENABLED=true

# Run golden tests
./scripts/golden/run_golden.sh validate

# Expected: diff == 0 (identical outputs)
```

### Step 3: Validate and Document
- ✅ **All diffs zero**: Migration validated, enable CI blocking
- ⚠️ **Minor diffs**: Investigate, normalize if acceptable
- ❌ **Major diffs**: Rollback Python, fix issues, re-test

### Step 4: CI Integration
```yaml
# .github/workflows/ci.yml
- name: Golden validate (HTML pages)
  run: ./scripts/golden/run_golden.sh validate
  # ✅ Re-enabled, blocks CI on failure
```

## Normalization Strategy (ADR-003)

**To handle volatile data**, golden tests normalize outputs before comparison:

1. **Timestamps**: Remove `q_time` (query processing time)
2. **Ages**: Mask age computations (change daily)
3. **Whitespace**: Normalize multiple spaces, non-breaking spaces
4. **Random IDs**: Mask `i=RANDOM` in URLs
5. **Dates**: Normalize date formats (consistent formatting)

**Expected Behavior**:
- OCaml → Python: Same normalized output
- If differences appear: Investigate normalization or implementation

## Consequences

### Positive ✅
- **Zero regression guarantee**: Golden tests ensure Python = OCaml
- **Incremental validation**: Test each function as it's migrated
- **Clear process**: Defined steps for re-enablement
- **Selective approach**: Enable tests as ready, not all at once
- **Rollback ready**: Can disable again if issues arise

### Trade-offs ⚠️
- **Delayed enforcement**: Golden tests not blocking until migration phase
- **Manual process**: Re-enablement requires explicit step (not automatic)
- **Normalization complexity**: Must handle volatile data correctly
- **Feature flag dependency**: Requires Python server integration

### Follow-ups 📝
- ✅ Golden tests implemented and baseline locked (complete)
- ✅ Normalization strategy defined (ADR-003, complete)
- ✅ Golden tests disabled in CI (complete)
- 🔄 Re-enable during migration (Week 2-3, when ready)
- 🔄 Validate Python parity with golden tests
- 🔄 Enable CI blocking after validation

## Safeguards / Acceptance Criteria

### Re-enablement Criteria
- ✅ At least 3 utility functions migrated and integrated
- ✅ Python server can serve all golden test routes
- ✅ Normalization verified (no flaky differences)
- ✅ Feature flags working (can toggle OCaml/Python)

### Validation Criteria
- ✅ **Zero differences**: All golden tests pass (diff == 0)
- ✅ **Performance**: No significant degradation (<5% overhead)
- ✅ **All 12 tests**: Home, person, family, calendar, lists, stats, trees, GEDCOM
- ✅ **Stability**: No flaky failures over 10+ CI runs

### Rollback Plan
- ✅ **Feature flag OFF**: Instant fallback to OCaml
- ✅ **CI disable**: Can comment out golden tests again if needed
- ✅ **Legacy preserved**: OCaml code remains untouched
- ✅ **Documentation**: Differences documented if accepted

## Alternatives Considered

1. **Keep golden tests enabled throughout**
   - ❌ Rejected: Would cause flaky failures during active development

2. **Re-enable all tests at once after migration**
   - ❌ Rejected: Too risky, harder to debug issues

3. **Never re-enable golden tests**
   - ❌ Rejected: Need validation that Python = OCaml

4. **Re-enable immediately**
   - ❌ Rejected: Python server not ready, no functions migrated yet

5. **Selected approach: Phased re-enablement during migration** ✅
   - ✅ **Selected**: Best balance of validation and risk management

## Timeline

### Week 1 (Oct 8-15): Baseline ✅
- ✅ Golden tests implemented
- ✅ OCaml baseline locked
- ✅ Golden tests disabled in CI

### Week 2 (Oct 16-22): Migration Start
- 🔄 Migrate first 3-5 utility functions
- 🔄 Integrate into Python server (feature flags)
- 🔄 Test golden tests locally with Python
- 🔄 Fix any normalization or implementation issues

### Week 3 (Oct 23-29): Validation
- 🔄 Re-enable golden tests in CI (selective)
- 🔄 Validate all migrated functions
- 🔄 Enable CI blocking for golden tests
- 🔄 Document any accepted differences (if any)

### Post Week 3: Full Enforcement
- ⏳ All golden tests active and blocking
- ⏳ Continuous validation in every CI run
- ⏳ Zero tolerance for differences

## Links

- **ADR Index**: [[06-Governance-ADR-Index]]
- **Related ADRs**:
  - [[06-Governance-ADR-003-Golden-Normalization]] - Normalization strategy
  - [[06-Governance-ADR-004-Python-Testing]] - Testing strategy
  - [[06-Governance-ADR-006-Utility-Function-Migration-Approach]] - Migration approach
  - [[06-Governance-ADR-007-CI-Quality-Gates]] - CI blocking strategy
- **Golden Test Script**: `scripts/golden/run_golden.sh`
- **Golden References**: `tests/golden/goldens/v1/`
- **CI Workflow**: `.github/workflows/ci.yml`
- **Test Protocols**: [[03-Quality-Test-Protocols]]

---

**Decision Date**: October 20, 2024  
**Current Status**: ✅ Baseline locked, golden tests disabled  
**Re-enablement Target**: Week 2-3 (during migration)  
**Final Status**: ⏳ Full enforcement (post migration)

