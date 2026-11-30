# Next.js 16 + Vercel stack — verified notes

Topical reference for architecture work targeting Next.js 16 on Vercel. Facts
verified via official documentation and community sources (2026-10/11). Re-verify
before relying on version-specific claims; anything not re-checked is marked
"This needs verification."

## Next.js 16 platform facts

- `middleware.ts` is deprecated in favour of `proxy.ts`, running on the Node.js
  runtime. Synchronous request APIs are removed; `cookies()`/`headers()` are async.
- `proxy.ts` is an *optimistic* guard only. It is NOT a security boundary
  (CVE-2025-29927). Every protected page, route handler, and server action must
  call `auth()`/`getSession()` itself.
- Matcher that skips a path skips its server actions too (server actions are POSTs
  to the page that uses them). Keep auth checks in the handlers, not only in proxy.
- Cache model: `cacheComponents` / `partialPrefetching` (opt-in).

## Auth library landscape (2026-10)

| Library | Status | Next.js 16 | Notes |
|---|---|---|---|
| Better Auth | stable (1.x) | compatible (proxy.ts) | MIT, self-hosted, Drizzle/Prisma adapter, `nextCookies()` for server actions. Maintainers' recommended choice for new projects. |
| Auth.js v5 (next-auth@beta) | beta (5.0.0-beta.32) | compatible (proxy.ts) | App Router-first; `AUTH_*` env vars; `authjs` cookie prefix. Its own team recommends Better Auth for new projects; no urgency to migrate existing. |
| Clerk | commercial SaaS | compatible (proxy.ts) | Prebuilt UI, hosted users; no self-hosting. |
| Supabase Auth | stable | compatible | Ties to Supabase stack. |
| Lucia | deprecated/maintenance | — | Not recommended. |

Recommendation for new greenfield Next.js 16 apps: Better Auth (self-hosted) when
data ownership and open source matter; Clerk when speed and prebuilt UI matter.
Always confirm current versions/support status with `web_search` before committing.

## Data store on Vercel (serverless)

- Use HTTP/WebSocket-based drivers, not TCP clients: `@neondatabase/serverless`
  (`drizzle-orm/neon-http` or `neon-serverless`). TCP connections do not survive
  serverless cold starts reliably.
- Neon integrates with Vercel Marketplace and injects `DATABASE_URL`.
- Neon branching gives per-preview-environment databases.
- Run migrations via drizzle-kit (`generate` then `migrate`) in CI before deploy;
  do not auto-migrate at cold start.

## Drizzle + Neon + Vercel (verified pattern)

```
import { drizzle } from 'drizzle-orm/neon-http';
import { neon } from '@neondatabase/serverless';
const sql = neon(process.env.DATABASE_URL!);
export const db = drizzle({ client: sql });
```

`drizzle.config.ts` points at the same `DATABASE_URL`; `npx drizzle-kit generate`
then `npx drizzle-kit migrate`.

## Better Auth + Drizzle + Next.js 16 (verified pattern)

- Server: `betterAuth({ database: drizzleAdapter(db, { provider: 'pg', schema }), emailAndPassword: { enabled: true }, plugins: [nextCookies()] })`.
- Route handler: `src/app/api/auth/[...all]/route.ts` exports `toNextJsHandler(auth)` GET/POST.
- Client: `createAuthClient()` from `better-auth/react`.
- Session read: `auth.api.getSession({ headers: await headers() })`.
- Schema generated via `npx auth generate` / `npx @better-auth/cli generate`, then
  migrated with drizzle-kit. Auth tables are library-owned; do not hand-edit.

## Pitfalls specific to this stack

- `nextCookies()` plugin is required so server actions can set auth cookies.
- Password reset email delivery needs a transactional email provider (e.g., Resend);
  verify deliverability in a preview environment before launch.
- Better Auth is evolving (v1.x); isolate behind `src/lib/auth` and
  `src/lib/auth-client` to limit blast radius.
- Do not rely on `proxy.ts` alone for authorization.
