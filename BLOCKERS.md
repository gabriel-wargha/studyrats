# Blockers (night shift 2026-12-16)

Every build task in PLAN.md (B1-B17, F1-F11) is already ticked and merged to main. The only unticked task is the **Human** one, which an agent can't do:

- Run `neon deploy` (applies `neon.ts`: Postgres, Auth, private `photos` bucket with PUT CORS).
- Set the env vars in Vercel (including `NEON_AUTH_COOKIE_SECRET`).
- Run the migration with `DATABASE_URL_UNPOOLED` (`drizzle-kit migrate`).
- Do the phone QA from PLAN.md section 11.

No code was changed, so there is nothing for the reviewer to review. The pull request stays a draft.
