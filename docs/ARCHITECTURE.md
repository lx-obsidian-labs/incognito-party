# Incognito Party — Architecture

**Evidence:** Root README, app/package.json and deployment checklist inspected.

## Declared stack
- Next.js 16.2.9 and React 19.2.4.
- Supabase JS and SSR clients.
- TypeScript, Tailwind CSS 4 and Playwright.
- Vercel deployment instructions are present.

## Environment variable names documented in deployment notes
- NEXT_PUBLIC_SUPABASE_URL
- NEXT_PUBLIC_SUPABASE_ANON_KEY
- SUPABASE_SERVICE_ROLE_KEY (server-only)
- NEXT_PUBLIC_MOCK_MODE

Never expose SUPABASE_SERVICE_ROLE_KEY to browser bundles.

## Architecture requiring verification
Inspect app route handlers, middleware, Supabase migrations and RLS policies. Document identity/session handling, content visibility, moderation state transitions and any payment/tipping provider integration. A deployment checklist is not proof that the production project is configured.
