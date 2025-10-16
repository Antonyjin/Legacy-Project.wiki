# ADR-003 — Golden Test Normalization Strategy
Date: 2025-10-16  
Status: Accepted  
Owner: CoinLegacy QA Team  

## Context

Golden master testing captures legacy GeneWeb outputs (HTML, GEDCOM) as reference snapshots to detect unintended behavior changes. However, direct byte-for-byte comparison fails due to:

1. **Non-deterministic data**: Random IDs, timestamps, query execution times, dice icons
2. **Time-dependent data**: Person ages calculated from current date
3. **Environment-dependent whitespace**: GeneWeb uses UTF-8 non-breaking spaces (`\xC2\xA0`) whose rendering varies between:
   - macOS vs Linux environments
   - Local development vs CI runners
   - Different locale settings

Initial golden tests failed repeatedly in CI despite identical functional behavior, causing false positives and blocking legitimate PRs.

**Root Cause**: HTML contains UTF-8 NBSP characters that are:
- Not matched by POSIX `[:space:]` character class
- Not collapsed by standard whitespace normalization
- Variable in count between environments (1 vs 3 spaces)

## Decision

Implement **multi-stage normalization pipeline** in `scripts/golden/run_golden.sh`:

1. **Convert UTF-8 NBSP to regular spaces** (`\xC2\xA0` → ASCII space)
2. **Collapse multiple consecutive spaces** to single space
3. **Trim trailing whitespace**
4. **Normalize HTML entity whitespace** (`&#010;` newlines)
5. **Mask volatile data**:
   - Random IDs: `?i=123` → `?i=RANDOM`
   - Query times: `q_time = 0.007` → `q_time = TIME`
   - Dice icons: `fa-dice-one` → `fa-dice-RANDOM`
   - Ages: `28,092 days old` → `AGE_DAYS old`, `76 years, 10 months` → `AGE_YMD old`
   - Timestamps: `<h3>Thursday - 08:55:59</h3>` → `<h3>Thursday - HH:MM:SS</h3>` (calendar page only, not HTML comments)

**Implementation**:
```bash
sed 's/\xC2\xA0/ /g' "$RAW" | \
  sed -E 's/[[:space:]]+$//g; s/[[:space:]]{2,}/ /g' | \
  sed -E 's/&#010; +/\&#010; /g' | \
  # ... other normalizations
```

**Order is critical**: NBSP conversion must happen first, or subsequent regex patterns fail to match.

## Consequences

**Benefits**:
+ Golden tests now stable across environments (macOS CI, Linux CI, local dev)
+ False positives eliminated (CI success rate: 0% → 100%)
+ Captures actual functional changes while ignoring irrelevant variations
+ Versioned goldens (`goldens/v1/`) allow future behavioral snapshots

**Trade-offs**:
- Normalization could mask real bugs if applied incorrectly
- Must regenerate goldens when normalization rules change
- Adds complexity to test harness (6-stage pipeline)

**Follow-ups**:
= Document NBSP handling in `tests/golden/README.md` ✅
= Add troubleshooting guide to `wiki/02-Product-Runbook.md` ✅
= Update test protocols in `wiki/03-Quality-Test-Protocols.md` ✅

## Safeguards / Acceptance Criteria

- ✅ Local validation passes: `./scripts/golden/run_golden.sh validate`
- ✅ CI validation passes on macOS runner
- ✅ Golden references stored in version-controlled directory
- ✅ Normalization documented in code comments
- ✅ Regeneration instructions in README
- **Rollback plan**: Revert to previous goldens from git history
- **Security/Privacy impact**: None (test data only)

## Alternatives Considered

1. **Exact byte comparison** (original approach)
   - ❌ Rejected: Too brittle, fails on legitimate environment differences

2. **Semantic HTML parsing** (compare DOM structure)
   - ❌ Rejected: Complex, loses ability to detect subtle rendering changes
   - Would miss whitespace-sensitive layout bugs

3. **Ignore all whitespace** (collapse everything)
   - ❌ Rejected: Too aggressive, would hide real formatting bugs
   - Layout-sensitive features depend on spacing

4. **Multiple golden sets per environment** (macOS golden, Linux golden)
   - ❌ Rejected: Maintenance burden, doesn't address root cause
   - Would require separate goldens for every environment combination

5. **Normalize only NBSP** (minimal change)
   - ✅ **Chosen approach**: Addresses root cause while preserving meaningful differences
   - Extends to other volatile data (ages, IDs) discovered during debugging

## Links
- [ADR Index](06-Governance-ADR-Index)
- [Test Policy](03-Quality-Test-Policy)
- [Test Protocols](03-Quality-Test-Protocols)
- [Product Runbook](02-Product-Runbook)
- Related issues: #86 (GEDCOM import roundtrip), #91 (family page golden), #84 (calendar page golden), #5 (first name list golden), #6 (surname list golden), #7 (statistics page golden), #93 (descendant list golden), #9 (ancestor list golden)

