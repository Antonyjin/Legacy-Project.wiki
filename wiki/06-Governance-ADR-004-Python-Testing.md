# ADR-004: Python Testing Strategy

## Status
**Accepted** - October 21, 2024

## Context

We need a comprehensive testing strategy to:
1. **Validate OCaml behavior** before and during migration
2. **Enable safe migration** to Python by detecting any behavior changes
3. **Serve as specifications** for Python implementations
4. **Maintain quality** throughout the 3-week sprint (Oct 8-29, 2024)

### Challenges
- OCaml source code is complex and lacks documentation
- No existing unit tests for OCaml codebase
- Limited time (3 weeks) to implement comprehensive testing
- Need to ensure zero regression during migration
- Tests must be language-agnostic to validate both OCaml and Python

### Goals
- **30 Python tests** implemented (10 UT + 10 IT + 10 FT)
- **10 functions** migrated from OCaml to Python
- **Zero regression** validated via Golden Master tests
- **>80% coverage** for critical paths
- **Defense-ready** by October 29, 2024

## Decision

We will implement a **Python-based black-box testing strategy** with three test types:

### 1. Python Unit Tests (UT-PY-001 to 010)
**Approach**: Black-box testing of individual OCaml functions via HTTP/CLI

**Rationale**:
- OCaml internals are difficult to test directly without extensive setup
- HTTP/CLI interfaces expose function behavior without requiring OCaml knowledge
- Tests serve as behavioral specifications for Python migration
- Same tests can validate both OCaml and Python implementations

**Implementation**:
```python
# Example: Test name normalization via HTTP
def test_name_case_insensitive():
    r1 = requests.get(f"{BASE_URL}?p=Charles&n=Windsor")
    r2 = requests.get(f"{BASE_URL}?p=charles&n=windsor")
    assert r1.status_code == r2.status_code == 200
    # Both should find the same person
```

**Coverage**: 10 tests targeting:
- HTTP parameter parsing
- Name normalization
- Date validation/conversion
- Number formatting
- String manipulation
- GEDCOM parsing
- Encoding/decoding
- File utilities

### 2. Python Integration Tests (IT-PY-001 to 010)
**Approach**: Test component integration (server + DB + templates + HTTP)

**Rationale**:
- Validate that components work together correctly
- Catch integration issues early
- Test runtime behavior (server lifecycle, logging, performance)

**Implementation**:
```python
# Example: Test server lifecycle
def test_server_starts_and_responds():
    server = start_gwd(port=23179)
    response = requests.get("http://localhost:23179/test")
    assert response.status_code == 200
    server.shutdown()
```

**Coverage**: 10 tests targeting:
- Server lifecycle
- API routes
- Database access
- HTML generation
- Localization (i18n)
- GEDCOM export/import
- Logging
- Authentication
- Performance

### 3. Python Functional Tests (FT-PY-001 to 010)
**Approach**: End-to-end user workflows, language-agnostic

**Rationale**:
- Validate complete user scenarios
- Ensure user-facing features work correctly
- Language-agnostic tests can validate both OCaml and Python
- Serve as acceptance tests for migration

**Implementation**:
```python
# Example: Test complete navigation workflow
def test_tree_navigation_workflow():
    # 1. Load home page
    response = requests.get(f"{BASE_URL}/test")
    assert "GeneWeb" in response.text
    
    # 2. Click person link (simulate)
    response = requests.get(f"{BASE_URL}/test?p=Charles&n=Windsor")
    assert "Charles" in response.text
    
    # 3. Navigate to parent
    # ... validate family relationships
```

**Coverage**: 10 tests targeting:
- Tree navigation
- Person search
- Person page display
- Relationship calculation
- Birthday calendar
- Statistics
- GEDCOM roundtrip
- Data modification
- Privacy rules
- Multi-language

### 4. Golden Master Tests (Already Implemented)
**Role in Migration**: Serve as the **ultimate validation** that Python behaves identically to OCaml

**Process**:
1. Run Golden Master tests against OCaml → capture baseline
2. Implement function in Python
3. Run Golden Master tests against Python → compare to baseline
4. If diff == 0, migration is successful

## Migration Strategy (Golden Master Driven)

### Phase 1: OCaml Baseline (✅ COMPLETE)
- 12 Golden Master tests implemented
- OCaml behavior locked down
- Normalization strategy defined (ADR-003)

### Phase 2: Python Testing (🔄 IN PROGRESS - Week 1-2)
1. **Week 1**: Implement all UT (10 tests) + half IT (5 tests)
2. **Week 1-2**: Complete IT (5 tests) + start FT (5 tests)
3. **Week 2-3**: Complete FT (5 tests)

### Phase 3: Migration (🔄 Week 2-3)
For each function migration:
1. **Select function** (start with simple: `name_strip`)
2. **Ensure UT exists** for that function
3. **Run OCaml UT** → capture expected behavior
4. **Implement in Python**
5. **Run Python UT** → must match OCaml behavior
6. **Run Golden Master** → must produce identical outputs
7. **If all pass** → migration validated ✅

### Example Migration Flow:
```
MIG-002: Migrate name_strip
├─ UT-PY-003 exists ✅
├─ Run UT-PY-003 against OCaml → pass ✅
├─ Implement name_strip() in Python
├─ Run UT-PY-003 against Python → pass ✅
├─ Run Golden Master (person search) → diff == 0 ✅
└─ Migration complete ✅
```

## Consequences

### Positive
✅ **Language-agnostic tests** validate both OCaml and Python  
✅ **Golden Master** provides zero-regression guarantee  
✅ **Black-box approach** avoids OCaml testing complexity  
✅ **Reusable tests** for future migrations  
✅ **Clear acceptance criteria** for each migration  
✅ **Realistic timeline** (3 weeks with clear milestones)

### Negative
⚠️ **Not true unit tests** - testing via HTTP/CLI adds overhead  
⚠️ **Limited internal coverage** - can't test private OCaml functions  
⚠️ **Setup complexity** - need to orchestrate server for each test

### Mitigations
- Accept black-box approach as pragmatic given constraints
- Focus on critical user-facing paths (good enough for defense)
- Use pytest fixtures to simplify server orchestration
- Document limitations clearly

## Implementation Plan

### Week 1 (Oct 8-15): Foundation
- [ ] Setup pytest infrastructure (UT-PY-001)
- [ ] Implement 10 unit tests (UT-PY-002 to 010)
- [ ] Implement 5 integration tests (IT-PY-001 to 005)
- [ ] Achieve >80% coverage

### Week 2 (Oct 16-22): CI + Migration Start
- [ ] Complete 5 remaining IT (IT-PY-006 to 010)
- [ ] Implement 5 functional tests (FT-PY-001 to 005)
- [ ] Setup CI/CD for Python tests
- [ ] Migrate 5 functions (MIG-001 to 005)
- [ ] Validate migrations with Golden Master

### Week 3 (Oct 23-29): Complete + Defense
- [ ] Complete 5 remaining FT (FT-PY-006 to 010)
- [ ] Migrate 5 remaining functions (MIG-006 to 010)
- [ ] Validate all migrations
- [ ] Prepare defense presentation
- [ ] **Defense: October 29, 2024**

## Metrics for Success

| Metric | Target | Status |
|--------|--------|--------|
| Unit Tests | 10 | 0/10 (Issues created) |
| Integration Tests | 10 | 0/10 (Issues created) |
| Functional Tests | 10 | 0/10 (Issues created) |
| Functions Migrated | 10 | 0/10 (Issues created) |
| Golden Master Pass | 100% | TBD |
| Coverage | >80% | TBD |
| Defense Ready | Oct 29 | On track |

## Related

- **ADR-003**: Golden Normalization Strategy
- **Issues**: #97-148 (52 issues created for 3-week sprint)
- **Milestones**: Week 1-3 (Oct 8-29, 2024)
- **Wiki**: 03-Quality-Test-Policy.md, 03-Quality-Test-Protocols.md

## References

- [Golden Master Testing Pattern](https://martinfowler.com/bliki/CharacterizationTest.html)
- [Black-Box Testing](https://en.wikipedia.org/wiki/Black-box_testing)
- [Pytest Documentation](https://docs.pytest.org/)
- GitHub Issues: https://github.com/Antonyjin/Legacy-Project/issues
- GitHub Milestones: https://github.com/Antonyjin/Legacy-Project/milestones

---

**Decision Date**: October 21, 2024  
**Decided By**: Project Team  
**Defense Date**: October 29, 2024

