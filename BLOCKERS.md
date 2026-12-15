# Blockers (night shift 2026-12-15)

All build tasks (B1-B17, F1-F11) in PLAN.md are ticked. The only unticked item is the **Human** task:

- Run `neon deploy`.
- Set env vars in Vercel (including the hand-made `NEON_AUTH_COOKIE_SECRET`).
- Run the migration with `npm run db:migrate` (try it on a Neon branch first).
- Do the phone QA from PLAN.md section 11.

The night shift has no secrets and cannot do these steps, so there is no code left to build.
The open questions in PLAN.md section 13 keep their defaults. No changes were made to the application code.
