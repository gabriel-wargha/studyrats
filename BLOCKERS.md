# Blockers (night shift 2026-12-24)

Every build task (B1-B17, F1-F11) in PLAN.md is ticked. The only unticked item is the **Human** task, which the night shift can't do:

- Run `neon deploy` (applies `neon.ts`, including the `photos` bucket).
- Add `NEON_AUTH_COOKIE_SECRET` and the other env vars in Vercel.
- Run `npm run db:migrate` (with `DATABASE_URL_UNPOOLED`), ideally on a Neon branch first.
- Add trusted domains and do the phone QA from PLAN.md section 11.

No code was changed. The open questions in PLAN.md section 13 keep their defaults.
