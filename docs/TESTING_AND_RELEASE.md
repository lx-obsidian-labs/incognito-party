# Incognito Party — Testing and Release

## Declared commands
```bash
cd app
npm ci
npm run lint
npm run build
npm run test:e2e
```

These commands are declared in app/package.json; no results are claimed here.

## Required E2E coverage
- Sign-in/session persistence and expiry.
- Anonymous or pseudonymous posting and visibility.
- Separate-account RLS and cross-user isolation.
- Reporting, blocking, moderation and appeal.
- Rate limits and spam/abuse scenarios.
- Content deletion and privacy controls.
- Mock mode disabled in production.
- Payment/tipping flows only if present and fully server-verified.

## Release gate
Record exact commit SHA, Playwright report, browser matrix, Supabase project/environment, RLS test outcomes and production smoke test. Include rollback and incident response.
