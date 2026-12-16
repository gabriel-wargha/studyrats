# Blockers (night shift 2026-12-16)

Every task in PLAN.md is ticked except the human one, so there is nothing left to build.

Waiting on a human:
- Run `neon deploy`.
- Set the env vars in Vercel (including `NEON_AUTH_COOKIE_SECRET`).
- Apply the migration (`npm run db:migrate` with `DATABASE_URL_UNPOOLED`).
- Do the phone QA from PLAN.md section 11.

The open questions in PLAN.md section 13 keep their defaults.
