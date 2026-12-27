# Blockers (night shift 2026-12-27)

No build work is left. Every B and F task in PLAN.md section 12 is ticked, and this branch has no changes compared with `main`.

The only unticked item is the **Human** task:
- Run `neon deploy`.
- Set the env vars in Vercel.
- Run the migration (`npm run db:migrate` with `DATABASE_URL_UNPOOLED`).
- Do the phone QA.

The agents can't do these because the night shift has no secrets.

The open questions in PLAN.md section 13 keep their defaults. New work needs new tasks in PLAN.md, for example the leave-group feature or the `@byui.edu` restriction.
