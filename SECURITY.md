# Security policy

## Report a vulnerability

Do not open a public issue for a vulnerability.

Use the private report form: <https://github.com/Stadt-Geschichte-Basel/frag-mich-was/security/advisories/new>.
Describe the problem, the steps to reproduce it, and the effect.

## Supported version

The project ends on 31 December 2026. After that date, no one commits to fix a vulnerability. Report it privately. Only the latest commit on `main` can get a fix.

## Scope

The site is static. It has no server, no account, and no stored visitor data.
The query stays in the browser of the visitor.

These parts are in scope: the page code in `app.py`, the index build in `scripts/`, and the workflow in `.github/workflows/`.
