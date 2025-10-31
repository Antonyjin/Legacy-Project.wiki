# GDPR Compliance

Treat genealogical data as personal data. Prefer anonymized or synthetic datasets.

## Data Nature
- Personal data: names, birth/death dates, relationships, notes.
- Risk: living persons' details and sensitive notes.

## Minimal Principles (Student Edition)
- Data minimization: use anonymized or synthetic data whenever possible.
- Storage limitation: keep only what you need for tests/demos.
- Access control: do not publish private bases publicly.

## Privacy Controls
- Enable and test "hide living persons" where applicable.
- Do not expose staging or demo bases without protection.
- Add a robots disallow or keep the service private during the project.

## Rights Handling (basic)
- Export: provide GEDCOM export on request (if using real data).
- Rectification/Deletion: document who can edit and how to remove records.

## Logs
- Avoid logging sensitive data.
- Keep logs local; do not upload to public places.

## Backups
- Encrypt or at least restrict access to backup archives.
- Define a simple retention (for example keep last 2 backups) and delete older ones.

## Network and Transport
- For local demos, HTTP is fine.
- For remote demos, prefer SSH tunnel; if you must expose it, keep data anonymized.

## Testing Privacy
- Add a smoke test that checks no living person birth dates appear in key pages.
- For exports, verify that living persons are redacted when the setting is enabled.
