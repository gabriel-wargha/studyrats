# Blockers (2026-12-05 night shift)

No build work is left. Every [backend] and [frontend] task in PLAN.md (B1-B17, F1-F11) is ticked.
The only open item is "Human: neon deploy, Vercel env vars, run the migration, phone QA".

Checks on this branch: lint, tsc, `npm test` (188 tests) and `npm run build` all pass with no env vars.
`next build` printed a security notice for Next.js 16.4.4 and failed once, then passed on retry.
Upgrading Next.js is outside the v1 plan, so a human should decide on it.

Next step: a human does the "Human" task in PLAN.md section 12. The PR is left as a draft.
