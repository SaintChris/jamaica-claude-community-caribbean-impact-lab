# Resilience Path: project brief

Read this before writing code in this repo. It is the brief for Claude Code and for any person joining the build.

## What this is

Resilience Path is a guarantee triage tool for the Development Bank of Jamaica (DBJ). It follows one application record from a borrower's first question to a guaranteed-loan decision and the support after it. The repo is public and the code is donated to DBJ.

The README explains the product. `docs/spec/README.md` is the build spec. The PRD and technical spec go in `docs/` when the team exports them; where they differ from the day-of spec, the PRD wins.

## Rules that never bend

- **Made-up data only.** No real person, business, ID number or document goes into this repo, its tests, its screenshots or its seed data.
- **Keys live in `.env`.** It is ignored by git. Only `.env.example` is committed, with empty values.
- **Identify people by a made-up file number.** TRN and NIDS numbers stay out, even invented ones. The team's documents disagree on this; until the team settles it, the stricter rule holds.
- **A person decides.** The system recommends a tier. It never approves or declines on its own, and every override is logged with who, when and why.
- **Every score shows its reasons.** The same inputs always give the same score.
- **Rules live in settings.** Weights, thresholds, product terms and eligibility gates are data, not code, so DBJ can change them without a rebuild.
- **Plain language.** Borrower-facing text is short, respectful and free of banking jargon.

## Stack

Proposed in the team's write-up, not yet confirmed by the team:

- Next.js (App Router) and React
- HeroUI components on Tailwind, themed with the tokens in `design/`
- Supabase for Postgres, sign-in, file storage and row-level security, from `supabase/schema.sql`
- The Claude API for reading documents, writing outcome letters and drafting coaching plans

Do not pick a different stack, add a framework or add a paid service without asking.

## Where things go

Each top-level folder has a README that says what belongs in it. The app goes at the repo root when it is scaffolded.

## Roles and screens

Five roles: borrower, helper, bank officer, DBJ analyst, coach. Five screens in the prototype: Apply, Queue, File and what-if, Outcome, Funder. Match the prototype unless a document in `docs/` says otherwise.

## How to work

- One issue per change, one branch, one pull request that says `Closes #<n>`. Never push to `main`.
- Mobile first. Check each screen at phone width before calling it done.
- Write the scoring engine as pure functions with tests. The three sample businesses are the first test cases.
- Stop and ask before anything that cannot be undone: deleting data, changing access rules, or changing a published link.

## Checks

None exist yet. When the app is scaffolded, list the commands here (install, lint, test, build) and run them before every pull request.
