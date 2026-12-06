# Blockers (night shift 2026-12-06)

All build tasks (B1–B17, F1–F11) in PLAN.md are done. Nothing is left for the agents.

The only unticked item is **Human**, which needs secrets and a person:
- Run `neon deploy` (neon.ts declares Postgres, Auth and the private `photos` bucket with CORS).
- Set the env vars in Vercel (DATABASE_URL, DATABASE_URL_UNPOOLED, NEON_AUTH_BASE_URL, NEON_AUTH_COOKIE_SECRET, AWS_*).
- Run the migration (`drizzle-kit migrate` with DATABASE_URL_UNPOOLED).
- Do the phone QA from PLAN.md section 11.

The PR stays a draft until then.
