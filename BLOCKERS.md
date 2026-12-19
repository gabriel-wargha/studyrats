# Blockers (night shift 2026-12-19)

Every build task (B1-B17, F1-F11) in PLAN.md is ticked. The only unticked item is the **Human** task, which the night shift cannot do:

1. Run `neon deploy` (declares Postgres, Auth and the private `photos` bucket from `neon.ts`).
2. Add `NEON_AUTH_COOKIE_SECRET` by hand and set the env vars in Vercel.
3. Run the migration (`npm run db:migrate` with `DATABASE_URL_UNPOOLED`), ideally on a Neon branch first.
4. Do the phone QA from section 11 of PLAN.md.

The open questions in PLAN.md section 13 keep their defaults. No code changes were made on this run, so there was nothing to review.
