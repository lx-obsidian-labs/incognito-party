# Incognito Party — Security, Privacy and Moderation

Anonymous social products are high-abuse-risk systems. Pseudonymity does not remove the need for accountable moderation and data protection.

## Identity and sessions
- Explain what account identifiers, IP/device metadata and logs are retained.
- Protect session cookies and avoid exposing service-role keys.
- Verify server-side authorization for every mutation and private read.

## Supabase
- Enable and test RLS for all user-generated content and profile tables.
- Test cross-user reads/writes with independent accounts.
- Keep privileged service-role access server-only.

## Abuse controls
- Rate-limit account creation, posting, reactions and reports.
- Add block, report, moderation queues and auditable enforcement.
- Define escalation, appeal, repeat-abuse and emergency response.
- Prevent harassment, doxxing and re-identification through metadata leakage.

## Payments
If tipping or payment features exist, use server-verified provider events, idempotency and clear refund/chargeback handling. Do not trust client-side payment state.

## Privacy
Define retention, deletion, export, legal request handling and privacy notice before public launch.
