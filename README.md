<img src="assets/icon.svg" width="64" height="64" alt="">

# DBJ Guarantee Triage

Built at the Claude Community Caribbean Impact Lab, a one-day civic hackathon at Princess Grand Jamaica, Hanover, on December 2, 2026. The partner is the Development Bank of Jamaica (DBJ), and the code is donated to them.

Guarantee triage sorts guaranteed-loan files for DBJ credit risk after Hurricane Melissa. It scores how resilient a business is, not just how exposed it is, and it comes with a plain-language guide for the borrower and an outcomes feed for funders.

**Status:** in progress. Hard stop at 4:30 PM on December 2, then a 2-minute demo.

The build spec for our DBJ guarantee triage tool is in [docs/spec](docs/spec/README.md).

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

| Stage | Used by | What it does | Today's build |
|---|---|---|---|
| Financing finder | Borrower | A few plain questions, matched to grants, loans and guarantees, and to a partner lender | Short form |
| Document intake | Borrower, bank officer | Photos and PDFs become structured fields; missing documents are flagged | Upload, Claude extracts fields |
| Application tracker | Bank officer, DBJ analyst | One live status as the file moves between the bank and DBJ | Status field and history |
| **Guarantee triage** | Bank officer (new loans), DBJ analyst (claims) | Runs five assessments and sorts the file into low, medium or high risk, with reasons | **The deep build** |
| Support | Borrower | Explains the outcome and conditions; refers a "no" to a grant or technical assistance | |
| Impact reporter | Funders | Businesses reopened, jobs kept, rebuilt to code | One summary panel |

### Five assessments behind every decision

| # | Assessment | What it answers | Data source |
|---|---|---|---|
| 1 | Segmented priorities | Which sectors, communities and zones come first | PIOJ Hurricane Melissa damage and loss assessment |
| 2 | Post-impact assessment | How badly the area was hit and how risky it is to rebuild there | ODPEM, NEPA, municipal corporations |
| 3 | Access to financial information | What the business can show: books and photos | The applicant, at intake |
| 4 | Micro impact | How badly this business was hit | The applicant's damage evidence, checked against step 2 |
| 5 | Business viability | Can it repay and rebuild responsibly | Applicant records, credit report (mocked for the demo) |

Assessments 1 and 2 are set once per area. For the demo they are a preset table for St. Elizabeth and Hanover. Assessments 3 to 5 run live for each sample file.

A few rules hold throughout:

- The system never declines anyone on its own. A person reviews every high-risk file, and overrides are logged.
- Every score shows its reasons.
- Losing paperwork in a storm never disqualifies anyone. Photos count as evidence.
- Scoring rules live in a settings file, so DBJ can change them without a rebuild.
- Only made-up data goes in this repo.

The full build spec, with open decisions, is in [PR #8](https://github.com/caribbean-impact-lab-dbj/jamaica-claude-community-caribbean-impact-lab/pull/8). Background research on problems Jamaican NGOs share is in [docs/research](docs/research/README.md).

## Team

| Name | Role | GitHub |
|---|---|---|
| T. Valerie Onu | Systems architect and builder | [tevalerie](https://github.com/tevalerie) |
| Alex Bogle | IoT and AI technician, repo owner | [SaintChris](https://github.com/SaintChris) |
| Jeff Fidelin | Film producer and drone pilot | |
| Nalisa Marieatte | Project officer | |
| Vialey Richards | Hydrologist and data manager | |
| Sybil Welsh | Senior project specialist | |
| Jean Marc Marcelus | Data governance and taxonomy | |

## Run it

```sh
git clone https://github.com/caribbean-impact-lab-dbj/jamaica-claude-community-caribbean-impact-lab.git
cd jamaica-claude-community-caribbean-impact-lab
cp .env.example .env   # add your API key; .env is never committed
```

_Install and start commands go here once the stack is picked._

## Demo

_Screenshots, a short video, or a link to the live version._

## How we built it

_The stack, how Claude is used, and what we'd do next with more time._

## License

_To be agreed with the team and DBJ. Until a license is added, nobody else has the right to reuse the code._
