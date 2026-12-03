# DBJ Guarantee Triage: spec sheet

> **Status:** written during the event, before the team's PRD was finished. Where the two differ, the PRD wins until this spec is updated. Known differences:
>
> - **Guarantee caps.** Section 7 takes its coverage values from the roadmap. The PRD gives DBJ's caps as the amount guaranteed, not the loan size: 80% up to J$30M for general loans, 90% up to J$10M for small loans, 80% up to J$5M for start-ups.
> - **Scoring.** The PRD adds a viability metric: five measures, each green, amber or red, for a score out of 10. Section 5 here predates it.
> - **Roles.** The prototype added a helper and a coach to the roles in section 2.

Built from the team's build roadmap (revision 109, December 2, 2026). Untagged items come straight from the roadmap. Tags mark everything else:

- **[Proposed]**: an addition not in the roadmap.
- **[Gap]**: something the roadmap needs but doesn't have.
- **[Decision]**: the roadmap contradicts itself, contradicts this repo's rules, or is silent.
- **[VERIFY]**: needs confirming with the Development Bank of Jamaica (DBJ).

## 1. Overview

| | |
|---|---|
| Purpose | Triage guaranteed-loan files for DBJ credit risk after Hurricane Melissa, scoring resilience rather than exposure |
| Outputs | Ranked queue with reasons and missing documents; plain-language borrower guide; outcomes feed for funders |
| Event | Claude Community Caribbean Impact Lab, Princess Grand Jamaica |
| Deadline | 4:30 pm, December 2, 2026, hard stop |
| Deliverables | This public open-source repo and a 2-minute demo |
| Judging | Day-one impact (counts double), product, idea, demo clarity |

## 2. Users

| Role | Stages used | Main job |
|---|---|---|
| Borrower | Finder, Intake, Support | Apply once and understand the outcome |
| Bank officer (approved lender or microfinance institution) | Intake, Tracker, Triage | Screen a guaranteed loan before booking it |
| DBJ analyst | Tracker, Triage (claim mode) | Check a default claim against the rules |
| Funder | Impact reporter | See programme outcomes |

## 3. Scope for today

| Component | Build depth |
|---|---|
| Finder | Thin: short form that shows matched products |
| Intake | Thin: upload, Claude extracts fields, missing documents flagged |
| Tracker | Thin: status field and history |
| **Triage** | **Deep: five assessments, routing, scores, tiers, ranked queue** |
| Support | Not specified **[Decision D6]** |
| Impact reporter | One summary panel |
| Claim mode | Stretch goal: second screen if time allows |
| Assessments 1–2 | Preset table for affected parishes (St. Elizabeth, Hanover) |

## 4. Functional requirements

**Finder**

- FR-1: Ask what happened, sector, size, parish and need.
- FR-2: Match to products:
  - FASST Biz grant
  - Tools of Trade grant
  - M5 tracks: R1 Refinance, R2 Reboot, R3 Rebuild
  - ORBIT loan
  - Credit Enhancement Facility (CEF) guarantee
- FR-3: Match to a partner lender. Approved lenders and microfinance institutions only.

**Intake**

- FR-4: Accept photos and PDFs. Photos count as evidence.
- FR-5: Claude extracts structured fields into the shared record.
- FR-6: Build a document checklist for each product and mark each item received, verified or missing.
- FR-7: Accept other evidence when formal records were lost.
- FR-8: One upload serves every institution.

**Tracker**

- FR-9: One live status per application.
- FR-10: Append-only history recording who made each change and when.

**Triage**

- FR-11: Load assessments 1–2 from the parish preset; run assessments 3–5 for each applicant.
- FR-12: Route to a grant, a loan, a guaranteed loan, or several.
- FR-13: Compute the need score, keeping separate queues per programme.
- FR-14: Compute the risk and resilience rating for loans and guarantees.
- FR-15: Check CEF and M5 eligibility against the rules file.
- FR-16: Assign a tier with reasons, and output a ranked queue that lists missing documents.
- FR-17: Support two modes on one rule set: origination (bank officer) and claim (DBJ analyst).

**Support**

- FR-18: Explain the outcome and its conditions in plain language.
- FR-19: Always refer a "does not qualify" result to a grant, technical assistance or the guide.

**Impact reporter**

- FR-20: Report businesses reopened, jobs kept, businesses rebuilt to code, repayment rates, and women-led and sole-earner businesses reached.

## 5. Scoring

| Score | Inputs | Applies to |
|---|---|---|
| Need (priority) | Loss as a share of assets; insured or not; days without income; sole earner or head of household; dependants; priority sector **[Decision D1]**; exposure (hazard zone, sector, storm history) | Grants. Priority for loans and guarantees is undefined **[Decision D2]** |
| Resilience (risk) | Rebuilding to code, insurance, more than one client or income stream, backup suppliers, continuity plan, savings | Loans, guarantees |
| Repayment capacity | Cash flow, debt-service ratio, existing debt | Loans, guarantees |
| Governance | Records kept, business registered, planning approval checked with the planning authority | Loans, guarantees |

| Tier | Action |
|---|---|
| Low risk | Fast-track, one check |
| Medium | Standard review |
| High | Full human review |
| Does not qualify | Referral, never a bare "no" |

All weights and thresholds are placeholders **[VERIFY]**.

## 6. Data model

The shared record has these sections: Applicant, Business, Impact, Finances, Rebuild plan, Products, Documents, Status, Assessments and Decision.

The roadmap puts "ID and TRN" in the Applicant section. This repo's rules say never to collect TRN or NIDS numbers **[Decision D7]**.

**[Gap] Fields the scoring or reporting needs but the record lacks:**

- Dependants (need score)
- Number of clients or income streams, backup suppliers, continuity plan, savings (resilience)
- Insurance payout amount and claim status: pending, paid or denied
- Requested loan amount and term (coverage rules depend on loan size; the debt-service ratio needs the repayment)
- Business age or a start-up flag (start-up coverage rule)
- Women-led flag (impact metric)
- Outcomes after the decision: reopened date, jobs before and after, repayment status
- Override record: who overrode, and why

## 7. Rules file [Proposed structure]

Coverage values come from the roadmap's assumption A2. Weights stay empty until DBJ confirms them.

```yaml
coverage:
  small_loans:   { max_jmd: 10000000, pct: 90 }
  general_loans: { max_jmd: 50000000, pct: 80 }
  startups:      { max_jmd: 5000000,  pct: 80 }
  max_tenor_years: 10
  destroyed_collateral_cash_support_pct: 80
eligibility:
  channels: [AFI, MFI]
  requires: [melissa_loss, recovery_plan]
need_weights:      # VERIFY
  loss_share: null
  uninsured: null
  days_without_income: null
  sole_earner_or_head: null
  priority_sector: null
tier_cutoffs:      # VERIFY
  low: null
  medium: null
parish_presets: parishes.csv
```

## 8. Non-functional requirements

| Area | Requirement |
|---|---|
| Determinism | Same inputs, same score |
| Explainability | Every score shows its reasons |
| Human control | The system never declines on its own; overrides are logged |
| Auditability | Full status history with who and when |
| Privacy | Personal data stays with the bank **[Decision D4]** |
| Access | Phone-first, works on a weak signal, in English, French, Kreyòl and Spanish |
| Inclusion | Losing paperwork in a storm never disqualifies anyone |
| Configurability | Rules live in a settings file, so changes need no rebuild |
| Duplicates | Flag duplicate applications across institutions |
| Repo hygiene | Made-up data only; no API keys or real personal data in this public repo (see `.env.example`) |

## 9. External data and systems

| Source | Used for | Demo status |
|---|---|---|
| Planning Institute of Jamaica (Melissa damage and loss assessment) | Assessment 1 | Preset table **[Proposed]** |
| ODPEM, NEPA, municipal corporations | Assessment 2 and the planning check | Mocked **[Proposed]** |
| EveryData, CRIF | Credit report | Mocked **[Proposed]** |
| DBJ's automated CEF system | Guarantee approvals and claims | Not integrated |
| MIIC grant programme (paid through WiPay) | Grant referral | Referral only |
| Claude | Extracting document fields | Live |

The tech stack isn't specified in the roadmap beyond Claude for extraction **[Decision]**.

## 10. Demo acceptance

| Sample file | Expected result |
|---|---|
| St. Elizabeth baker (food manufacturing, micro) | FASST Biz grant, plus an M5 Reboot or Rebuild loan with a CEF guarantee |
| Hanover sole trader | Not specified **[Decision]** |
| Small hotel | Insurance, commercial lending or large-enterprise lines **[Decision D5]** |

The demo passes when:

- the ranked queue shows reasons and missing documents,
- one panel summarises outcomes,
- origination is shown first,
- and it runs in 2 minutes or less.

## 11. Open items

**Decisions:**

- **D1:** Sections 3–4 of the roadmap use priority sector for grants, but assumption A3 says grants ignore sector.
- **D2:** The priority score for loan and guarantee queues is undefined.
- **D3:** Insurance handling: is a payout subtracted from the loss? How are pending claims treated?
- **D4:** "Personal data stays with the bank," yet the tracker shares the file with DBJ. What does DBJ actually see?
- **D5:** A "small" hotel is routed to large-enterprise lines.
- **D6:** How deep to build the Support stage today.
- **D7:** The roadmap collects ID and TRN; this repo's rules say never collect TRN or NIDS numbers.

**Confirm with DBJ [VERIFY]:**

- Is the triage for origination, claims or both?
- Current M5 coverage levels, fees and required documents.
- The criteria for M5 grant support.
