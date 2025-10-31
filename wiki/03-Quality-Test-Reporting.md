# Test Reporting

## What to Report
- Executive summary: pass/fail by suite, notable changes, key risks
- Detailed results: per suite with counts and failure details
- Defects: severity, priority, owner, ETA
- Attachments: logs, artifacts, diffs (HTML, GEDCOM), performance CSV

## CI Artifacts
- JUnit XML for machine parsing
- HTML summary for human review
- Normalized GEDCOM and HTML diffs (home page EN/FR, person page)
- Golden test reports (tests/golden/reports/diff.txt on failures)
- Run manifest (versions, flags, hashes)
 - Smoke logs: on runtime failures or warnings (e.g., tree route with `sosa_ref`), tail of `GeneWeb/gw/gwd.out` is printed for triage

## Weekly Quality Snapshot (template)

```
Week: YYYY-MM-DD
Summary: overall status
Suites: Unit [ ], Functional [ ], Integration [ ], Performance [ ]
Defects: S1: x, S2: y, S3: z, S4: w
Risks: top 3 with mitigations
Actions next week: ...
```