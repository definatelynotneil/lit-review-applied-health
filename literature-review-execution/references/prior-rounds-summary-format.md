# Prior-rounds summary — format and content specification

The prior-rounds summary is a dense, short document produced by the Synthesis agent at the end of every round. It is the primary input for future Coordinators and Synthesis agents in place of full prior evidence bases. Its job is to let future agents orient themselves quickly without re-reading hundreds of lines of evidence.

**Target length:** 300–600 words. Short enough to be read in full without significant context cost; dense enough to be genuinely useful.

---

## Template

```markdown
# Prior-rounds summary — <review name>
**Last updated:** YYYY-MM-DD (Round N)

## 1. Searches completed

Brief narrative of what was searched and when. Note sources covered (databases, grey-lit repositories, specific programme websites). Note any sources attempted but inaccessible.

Example: "Round 1 searched PubMed, Google Scholar, government and grey literature for risk stratification programmes in health systems. Round 2 searched ten candidate programmes from the Round 1 candidates list that had been recorded as 'no published evidence found'."

## 2. Units included (carry forward)

A compact table of every included unit across all rounds. Future Coordinators use this to avoid duplicating searches on already-included units.

| Unit | Country/setting | Verdict | Decisive criterion | Round |
|------|----------------|---------|-------------------|-------|
| <name> | <setting> | IN | — | 1 |
| <name> | <setting> | IN (BOUNDARY on criterion N) | Criterion N | 2 |

## 3. Units excluded (carry forward)

A compact table of every OUT unit. Future Coordinators use this to avoid re-searching units already confirmed as out of scope.

| Unit | Country/setting | Verdict | Decisive criterion / adjacent concept | Round |
|------|----------------|---------|--------------------------------------|-------|
| <name> | <setting> | OUT | Criterion 1 | 1 |
| <name> | <setting> | OUT | Adjacent concept: retrospective ABF payment | 2 |

## 4. Controlled vocabulary settled

Terms and definitions that were clarified or resolved during the review, beyond what the scoping spec originally stated. Future agents should apply these consistently.

Example: "Financial catastrophe risk accepted as meeting criterion 2 (defined event) for the Rwanda mutuelles — see Round 2 BOUNDARY note. This is the only programme in scope where the stratified risk is financial rather than clinical."

## 5. Structural findings established

Key cross-cutting findings from prior rounds that future Synthesis agents should carry forward, build on, or interrogate further. State these as findings, not as bullet summaries.

Example: "The consistent null signal for 'risk list plus proactive care' programmes is established across five jurisdictions with high-quality evidence (PRISMATIC stepped-wedge RCT; Ontario Health Links propensity-matched evaluation; Salford CLASSIC NIHR evaluation; Australian HCH trial; TARGET-READ RCT). The limiting factor is not stratification accuracy but intervention intensity and structural completeness downstream of identification."

## 6. Gaps and open questions

Areas where the evidence base is thin, where verdicts remain uncertain, or where further searching would be productive. Future Coordinators should prioritise these areas.

Example: "No peer-reviewed evaluation of the NSW ICPCC programme beyond formative qualitative studies. The Devon Predictive Model's post-2015 status is unclear. No LMIC stepped-care mental health comparators identified."

## 7. Bibliographic notes

Any corrections, errors discovered, or disambiguation required for citations in the evidence base. Future agents should not repeat confirmed bibliographic errors.

Example: "'Donfouet HPP 2021' cited by the Coordinator does not appear to exist on PubMed. The URL resolves to Chirwa et al. 2021. The confirmed Rwanda mutuelles inequality paper is Donfouet et al. 2021 (Health Policy and Planning), a separate publication confirmed via direct retrieval."
```

---

## Notes for the Synthesis agent writing this file

- Be precise about which findings are established (strong evidence) vs. tentative (thin evidence).
- The excluded-units table is particularly important — Coordinators in future rounds waste significant effort re-investigating units that are already confirmed out of scope.
- The structural findings section is the most valuable part for future Synthesis agents. Invest time in it.
- This file will be read cold by agents with no context from prior conversations. Write it accordingly — it should be self-contained.
