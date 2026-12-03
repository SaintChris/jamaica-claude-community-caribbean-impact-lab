<img src="assets/icon.svg" width="64" height="64" alt="">

# Resilience Path

DBJ guarantee triage, built by ABT (Across Borders Team) at the Claude Community Caribbean Impact Lab. The lab was a one-day civic hackathon at Princess Grand Jamaica, Hanover, on December 2, 2026. The partner is the Development Bank of Jamaica (DBJ), and the code is donated to them.

Resilience Path sorts guaranteed-loan files for DBJ credit risk after Hurricane Melissa. It scores how resilient a business is, not just how exposed it is. A "no" becomes "not yet, here is what would change it", and support continues after the money lands.

**Status:** the prototype was built and demoed on December 2, 2026. The production build has not started. This repo is set up for it, and the prototype's code is not in it yet.

**Try the demo:** [resilience-path-dbj.netlify.app](https://resilience-path-dbj.netlify.app). It loads three made-up businesses, and your changes stay in your own browser. Claude's document reading, letters and coaching plans run only in the team's copy, so in the public demo you enter figures by hand.

## The problem

Take a baker in St. Elizabeth who lost her roof and her biggest oven to Hurricane Melissa. DBJ's M5 Business Recovery Programme was built for businesses like hers, but:

- she has never heard of it,
- if she finds it, she retells her story on paper to every institution,
- her file moves between her bank and DBJ by hand,
- and with no collateral or credit history she is likely refused, even with healthy cash flow.

The money and the business guidance exist. The path to them doesn't.

In the Caribbean nearly every business is exposed to hurricanes, so exposure alone can't separate good risks from bad. The real question is how resilient the business is, and that is what this tool scores.

## What it does

One record follows the application through six stages, so nothing gets retyped:

**Financing finder → Document intake → Application tracker → Guarantee triage → Support → Impact reporter**

| Stage | Used by | What it does | In the prototype |
|---|---|---|---|
| Financing finder | Borrower, helper | A few plain questions, matched to grants, loans and guarantees, and to a partner lender | Apply screen |
| Document intake | Borrower, bank officer | Photos and PDFs become structured fields; missing documents are flagged | Upload, Claude extracts fields (team copy) |
| Application tracker | Bank officer, DBJ analyst | One live status as the file moves between the bank and DBJ | Status and history on the file |
| **Guarantee triage** | Bank officer (new loans), DBJ analyst (claims) | Checks eligibility, scores five measures, and sorts the file into a risk tier, with reasons | **Queue, and the file with its what-if switches** |
| Support | Borrower, coach | Explains the outcome and conditions; refers a "no" to a grant or technical assistance | Outcome screen, letter and coaching plan (team copy) |
| Impact reporter | Funders | Businesses reopened, jobs kept, rebuilt to code | Funder screen |

The prototype has five roles (borrower, helper, bank officer, DBJ analyst, coach) and five screens (Apply, Queue, File and what-if, Outcome, Funder).

### Five assessments behind every decision

| # | Assessment | What it answers | Data source |
|---|---|---|---|
| 1 | Segmented priorities | Which sectors, communities and zones come first | PIOJ Hurricane Melissa damage and loss assessment |
| 2 | Post-impact assessment | How badly the area was hit and how risky it is to rebuild there | ODPEM, NEPA, municipal corporations |
| 3 | Access to financial information | What the business can show: books and photos | The applicant, at intake |
| 4 | Micro impact | How badly this business was hit | The applicant's damage evidence, checked against step 2 |
| 5 | Business viability | Can it repay and rebuild responsibly | Applicant records, credit report (made up for the demo) |

Assessments 1 and 2 are set once per area. Assessments 3 to 5 run for each file.

A few rules hold throughout:

- The system never declines anyone on its own. A person reviews every high-risk file, and overrides are logged.
- Every score shows its reasons.
- Losing paperwork in a storm never disqualifies anyone. Photos count as evidence.
- Scoring rules live in settings, so DBJ can change them without a rebuild.
- Only made-up data goes in this repo.

## What is in this repo

| Path | What it holds | State |
|---|---|---|
| [docs/spec](docs/spec/README.md) | The build spec written on the day from the team roadmap, with open decisions | Written; older than the PRD in places |
| [docs](docs/README.md) | Where the PRD, technical spec and requirements matrix go | Waiting for exports from the team's pages |
| [design](design/README.md) | Design tokens and brand assets for Resilience Path | Empty |
| [prototype](prototype/README.md) | The single-page prototype shown in the demo | Empty |
| [supabase](supabase/README.md) | Database schema and access rules | Empty |
| [CLAUDE.md](CLAUDE.md) | The project brief Claude Code reads before it writes code | Written |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to make a change | Written |

## Run it

There is nothing to run yet. When the app is added, the install and start commands go here.

To get ready:

```sh
git clone https://github.com/caribbean-impact-lab-dbj/jamaica-claude-community-caribbean-impact-lab.git
cd jamaica-claude-community-caribbean-impact-lab
cp .env.example .env   # add your keys; .env is never committed
```

## How we built it

The team worked in this order on the day:

1. Talked the problem through, recorded each session, and wrote a shared roadmap.
2. Turned the roadmap into a product requirements document (PRD) and a technical spec.
3. Built the prototype from the spec as a single page in Claude, and tested it on three sample files.
4. Recorded the demo and gave a two-minute pitch.

Claude reads uploaded documents into fields, writes the outcome letter in plain language, and drafts the coaching plan. A person makes every decision.

The team's roadmap, PRD, technical spec, requirements matrix and design system are Claude pages shared with the team. Copies go in [docs](docs/README.md) once their authors export them.

## What comes next

1. Bring the prototype, the design tokens and the team's documents into this repo.
2. Agree the stack. The team's write-up proposes Next.js and React with HeroUI on Tailwind, and Supabase for the database, sign-in and file storage.
3. Build the app shell with the five roles.
4. Move the scoring rules to tested server code that reads a settings table.
5. Add Claude for document reading, letters and coaching plans, with a person deciding every outcome.
6. Do the data protection work, then pilot with DBJ and a few lenders.

## Team

ABT (Across Borders Team):

| Name | Role | GitHub |
|---|---|---|
| T. Valerie Onu | Systems architect and builder | [tevalerie](https://github.com/tevalerie) |
| Alex Bogle | IoT and AI technician, repo owner | [SaintChris](https://github.com/SaintChris) |
| Jeff Fidelin | Film producer and drone pilot | |
| Nalisa Marieatte | Project officer | |
| Vialey Richards | Hydrologist and data manager | |
| Sybil Welsh | Senior project specialist | |
| Jean Marc Marcelus | Data governance and taxonomy | |

## License

_To be agreed with the team and DBJ. Until a license is added, nobody else has the right to reuse the code._
