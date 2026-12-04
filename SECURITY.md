# Security

This repository contains a public portfolio and an Express contact API. No formal
supported-version schedule or security response time is declared.

## Report privately

Email **ayushchhipa7@gmail.com**, the contact already published on the portfolio.
Include the affected commit or URL, a minimal synthetic reproduction and likely
impact. Do not publish credentials, personal inquiries or customer records in issues.
Do not send test messages through the live contact form without permission.

## Operational boundaries

SMTP credentials belong only in the server environment. Public build variables are
not secret storage. Preserve contact validation, origin checks, size limits,
honeypot, request deduplication and rate limits. Rate-limit/deduplication state is
per process; multiple instances need coordinated controls. Configure `TRUST_PROXY`
only for the deployment platform's verified proxy addresses.

If GitHub detects a credential in current files or history, treat it as potentially
exposed until reviewed. Revoke or rotate it through its provider, assess misuse,
update the deployment through an approved process, and then plan any history cleanup.
Deleting the latest copy or closing an alert does not revoke a credential. History
rewrites and production configuration changes require explicit owner approval.
