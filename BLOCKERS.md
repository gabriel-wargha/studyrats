# Blockers (night shift 2027-01-01)

Every agent task in PLAN.md (B1-B17, F1-F11) is done. The only unticked item is the **Human** task, which the night shift cannot do:

1. Run `neon deploy` (applies `neon.ts`, including the private `photos` bucket).
2. Set the env vars in Vercel and add `NEON_AUTH_COOKIE_SECRET` by hand.
3. Run the migration: `npm run db:migrate` with `DATABASE_URL_UNPOOLED` (try it on a Neon branch first).
4. Add trusted domains in Neon Auth, set bucket CORS for PUT, and do the phone QA (see README).

Also waiting for an answer: the open questions in PLAN.md section 13 (they keep their defaults).
No code was changed in this run. This pull request stays a draft.
