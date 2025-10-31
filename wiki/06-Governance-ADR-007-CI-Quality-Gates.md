# ADR-007: CI Quality Gates Strategy

**Date**: 2025-10-23
**Status**: Accepted  
**Owner**: Project Team  
**Supersedes**: None

## Context

We need a clear strategy for which tests **block CI** (prevent merge) versus which tests **allow failures** (warnings only). This prevents premature blocking while ensuring quality gates are maintained.

### Requirements
- **Clear quality gates**: Developers must know what blocks merge
- **Incremental enforcement**: Enable gates as tests mature
- **Prevent broken builds**: Don't allow regression in critical paths
- **Development flexibility**: Allow work-in-progress without blocking team

### Constraints
- 3-week sprint timeline (limited time to fix all tests)
- Tests implemented incrementally (can't enforce until complete)
- Some tests have known issues (gwd daemonization, process management)
- Need balance between quality and development velocity

## Decision

We will use a **tiered enforcement strategy**:

### Tier 1: **BLOCKING** (Must Pass for Merge)
**Enforced immediately** - prevents regression in stable functionality

1. **Python Infrastructure Tests** (Issue #97)
   - Verifies pytest setup, fixtures, test discovery
   - **Rationale**: If infrastructure is broken, nothing else can run
   - **Status**: ✅ Enforced from day 1

2. **Python Unit Tests (UT)** (Issues #98-106)
   - **Black-box HTTP tests** of OCaml functions
   - **Rationale**: Core functionality validation, essential for migration baseline
   - **Count**: 191 tests
   - **Status**: ✅ Enforced (removed `continue-on-error: true` in Week 1)
   - **Gates**: All must pass, zero failures allowed

3. **Python Integration Tests (IT)** - Passing Tests Only (Issues #107-116)
   - **Component integration** (server + DB + HTTP)
   - **Rationale**: Validates critical system integration
   - **Count**: 21 passing tests (IT-PY-001, IT-PY-002, IT-PY-003 complete)
   - **Status**: ✅ **Enforced for passing test suites only**
   - **Gates**: IT-PY-001, IT-PY-002, IT-PY-003 must pass
   - **Known Issues**: Some IT tests have process management issues (documented, not blocking if fixed)

### Tier 2: **WARNINGS** (Tracked but Not Blocking)
**Documented failures** - tracked for visibility but don't block merge

1. **Python Functional Tests (FT)** (Issues #122-136)
   - **End-to-end user workflows**
   - **Status**: ⚠️ `continue-on-error: true` - failures allowed during development
   - **Count**: 14 tests implemented (FT-PY-001, FT-PY-002)
   - **Future**: Will be enforced when implementation is stable (Week 3 target)
   - **Rationale**: Still in active development, failures expected

2. **Coverage Threshold**
   - **Target**: >80% coverage
   - **Status**: 📊 Tracked in reports, not enforced
   - **Future**: Will be enforced when baseline stabilized
   - **Rationale**: Don't block on coverage while actively adding features

### Tier 3: **DISABLED** (Not Yet Active)
**Future work** - planned but not yet implemented

1. **Golden Tests** (ADR-003)
   - **Status**: 🚫 **Disabled in CI** (commented out)
   - **Rationale**: Will be re-enabled during migration to validate Python matches OCaml
   - **Plan**: Re-enable in Week 2-3 when Python migration starts (ADR-008)
   - **Rationale**: Golden tests require stable OCaml baseline before Python comparison

2. **Performance Benchmarks**
   - **Status**: ⏳ Not yet implemented
   - **Future**: Track page load times, import performance
   - **Rationale**: Performance baseline needed before enforcement

## Implementation

### CI Workflow (`.github/workflows/ci.yml`)

```yaml
# TIER 1: BLOCKING (no continue-on-error)
- name: Python unit tests
  run: pytest -m unit -v
  # ✅ Fails CI if tests fail

- name: Python integration tests
  run: pytest -m integration -v
  # ✅ Fails CI if tests fail (for passing suites)

# TIER 2: WARNINGS (continue-on-error: true)
- name: Python functional tests
  run: pytest -m functional -v
  continue-on-error: true  # ⚠️ Warnings only
  # Does NOT fail CI

# TIER 3: DISABLED
# - name: Golden validate (HTML pages)
#   run: ./scripts/golden/run_golden.sh validate
#   # 🚫 Commented out until migration phase
```

### Branch Protection Rules (GitHub)

**Current Rules**:
- ✅ Require status checks: `test-macos`
- ✅ Require branches to be up to date
- ✅ Require Unit Tests to pass
- ✅ Require Integration Tests to pass (for passing suites)
- ⚠️ Functional Tests: Not required (in development)

**Future Rules** (when complete):
- ⏳ Require Functional Tests to pass
- ⏳ Require Coverage >80%
- ⏳ Require Golden Tests to pass

## Consequences

### Positive ✅
- **Clear expectations**: Developers know what blocks merge
- **Incremental enforcement**: Quality gates added as tests mature
- **Prevents regression**: Critical paths protected from day 1
- **Development velocity**: Work-in-progress doesn't block team
- **Measured approach**: Track warnings without premature blocking

### Trade-offs ⚠️
- **Partial enforcement**: Some tests not yet blocking (functional tests)
- **Known issues**: Some IT tests have documented process issues
- **Coverage not enforced**: Target tracked but not blocking
- **Golden tests disabled**: Re-enablement deferred to migration phase

### Follow-ups 📝
- ✅ Document in `docs/CI_WORKFLOW_GUIDE.md` (complete)
- ✅ Update Test Policy wiki with gate status (complete)
- ✅ Configure branch protection rules (complete)
- 🔄 Enable Functional Tests when stable (Week 3 target)
- 🔄 Re-enable Golden Tests during migration (ADR-008)
- 🔄 Enforce coverage threshold when baseline stabilized

## Safeguards / Acceptance Criteria

### CI Gates
- ✅ **Unit Tests**: 100% must pass (191 tests)
- ✅ **Integration Tests**: 100% of passing suites must pass (21 tests)
- ⚠️ **Functional Tests**: Tracked, failures documented (14 tests)
- 📊 **Coverage**: Tracked, threshold not enforced (>80% target)

### Release Criteria
A release is eligible only if:
1. ✅ All blocking tests pass (UT + IT)
2. ✅ No critical defects (S1/S2)
3. ✅ Security scans clean
4. ✅ Documentation updated
5. ⏳ Functional tests pass (when enforced)
6. ⏳ Coverage threshold met (when enforced)
7. ⏳ Golden tests pass (when re-enabled)

### Monitoring
- **CI Dashboard**: Track pass/fail rates per test suite
- **Weekly Reports**: Test stability metrics, failure trends
- **Failure Analysis**: Root cause investigation for blocking failures
- **Warning Tracking**: Monitor functional test failures for patterns

## Alternatives Considered

1. **Block on all tests from day 1**
   - ❌ Rejected: Would block development, tests not complete yet

2. **Never enforce functional tests**
   - ❌ Rejected: Need quality gates for production readiness

3. **Block on coverage immediately**
   - ❌ Rejected: Coverage increases over time, premature blocking

4. **Enable golden tests immediately**
   - ❌ Rejected: Need stable OCaml baseline before Python comparison (ADR-008)

5. **Selected approach: Tiered enforcement** ✅
   - ✅ **Selected**: Best balance of quality and development velocity

## Migration Timeline

### Week 1 (Oct 8-15): Foundation
- ✅ Enable Unit Tests blocking
- ✅ Enable Integration Tests blocking (for passing suites)
- ⚠️ Functional Tests: Warnings only

### Week 2 (Oct 16-22): Stabilization
- ✅ Maintain UT + IT blocking
- 🔄 Fix functional test issues
- 🔄 Prepare for functional test enforcement

### Week 3 (Oct 23-29): Complete
- ✅ Enforce Functional Tests (if stable)
- ⏳ Re-enable Golden Tests (if ready)
- ⏳ Enforce coverage threshold (if >80%)

## Links

- **ADR Index**: [[06-Governance-ADR-Index]]
- **Related ADRs**:
  - [[06-Governance-ADR-004-Python-Testing]] - Testing strategy
  - [[06-Governance-ADR-008-Golden-Test-Re-enablement]] - Golden test plan
- **CI Workflow**: `.github/workflows/ci.yml`
- **CI Documentation**: `docs/CI_WORKFLOW_GUIDE.md`
- **Test Policy**: [[03-Quality-Test-Policy]]
- **Test Protocols**: [[03-Quality-Test-Protocols]]

---

**Decision Date**: October 20, 2024  
**Implementation Status**: ✅ Active (UT + IT blocking, FT warnings)  
**Future**: Functional tests enforcement (Week 3 target)

