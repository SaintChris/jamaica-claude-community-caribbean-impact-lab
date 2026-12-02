# Research notes

Background research done on the morning of December 2, 2026, before the partner's challenge was announced. It covers the problems Jamaican civic groups and NGOs share and the kinds of AI tools that could help. None of it is about a specific partner.

- [jamaican-ngo-problems.md](jamaican-ngo-problems.md): the full report, with a source on each claim. Claims are labelled **Confirmed** (a linked source says it) or **Likely** (an inference or a weaker source). Figures marked ⚠ conflict between sources; check them before quoting.

## The short version

Jamaican NGOs aren't short of goodwill or ideas. They're held back by records. Most run on volunteers with 0 to 3 paid staff, using WhatsApp, Excel and paper.

| Problem | What it looks like | What it really needs |
|---|---|---|
| Paper records, no shared tracking | Referrals on paper slips, a child's records in 3 ministries' systems | Getting paper into digital records, and a basic network that holds up |
| Heavy reporting, almost no staff | Volunteers write donor and regulator reports by hand | Reports drafted from the records |
| Matching people to help | About 14,000 trained by HEART, about 3,600 placed in jobs | Searchable records of needs and offers |
| "I registered, now what?" | Half of eligible households still waiting on roof grants; 38% of information requests never answered | A communication loop: a status people can see |
| Trust in money and goods | About J$780M of relief shipments missing from donation records (disputed by ODPEM) | Asset management: received vs. given out |
| Plain language | Fake relief sites, long official reports | Mostly for international donors and visitors; lower priority |

These feed each other: paper records make reporting slow and status updates impossible, and missing status erodes trust.

## Idea we like most: Paper to Records

A phone app that turns photos of paper forms, sign-in sheets and stock logs into clean, searchable records.

1. **Core:** photograph a paper form or stock sheet. Claude reads it and fills in the fields, a person confirms them, and the record is saved. It works offline and syncs when the signal comes back.
2. **Assets:** received vs. given out, with gaps and items near expiry flagged.
3. **Status and reports:** each case shows "received / seen / done", and a donor report is drafted from the records.

It fits most partners (only the sample forms change), it runs on phones staff already have, and it makes a clear live demo: photograph a messy sheet and the record appears.

The full report has seven other one-day patterns, with a demo moment and a handover plan for each: a donor report drafter, a cited benefits navigator, intake triage, a matcher, a plain-language rewriter, a chat-export-to-map tool and a charity compliance calendar.

## Rules for any build

- A person checks the AI's output before it reaches anyone.
- Made-up data only on the day. The Data Protection Act 2020 applies, so never collect TRN or NIDS numbers.
- Phone first, slow or no connection second.
- Don't depend on WhatsApp Business API approval; use a web form, Telegram or chat exports.
- Speech-to-text gets most Patois words wrong, so show a correction screen.
- Every answer cites its source, and every number traces back to an input.
- Low running cost, and the NGO owns the key and the data.

## Questions for the partner at kickoff

- What paper do you fill in most, and who has to read it later?
- Who on your staff would use this next Monday, and on what device?
- Who will keep it running after today?

About 65% of hackathon projects stop after the event. The ones that last have someone at the partner who takes them over.
