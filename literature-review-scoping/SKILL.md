---
name: literature-review-scoping
description: Scope an iterative applied-research literature review through structured conversation with the user. Use whenever the user wants to plan, design, refine, or set up a literature review — phrases include "I want to review the evidence on X", "I'm doing a scoping review", "help me design an evidence review", "what does the literature say about X" (when the user wants depth not a one-shot answer), "I'm working on a fellowship review", "let's stress-test this framework against the published evidence", or any framing where the user is preparing for substantive evidence work rather than a quick lookup. Use this even when the user has not used the word "literature" — e.g. "I want to compare X programmes across countries", "let's look at how Y has been deployed in practice". This is the FIRST of two paired skills; it produces a controlled-vocabulary scoping spec that the user can hand off to literature-review-execution.
metadata:
  type: skill
  status: draft
  paired_skill: literature-review-execution
attribution:
  author: Neil Cockburn
  orcid: 0000-0001-9284-6991
  affiliation: University of Birmingham / Birmingham Women's and Children's NHS Foundation Trust
  version: "1.0"
  date: "2026-06-16"
  license: CC-BY-4.0
  cite_as: >
    Cockburn N (2026). literature-review-scoping: a Claude skill for scoping
    applied-research literature reviews (v1.0). Zenodo. https://doi.org/PENDING
---

# literature-review-scoping

**Status: draft.** This skill is under active development. On every real use, record a short reflective note at the end of the session about what worked, what didn't, and what you'd change — the user is collecting these to refine the skill. See §10.

## Purpose

Help the user — typically an applied researcher, public health academic, or evidence-synthesis-oriented user — scope a literature review that will be executed iteratively, with multiple agents, possibly across multiple sessions. This skill handles the *thinking* half of the workflow: framing the question, fixing the unit of review, drafting inclusion/exclusion criteria, defining quality appraisal scope, and running a small pilot to stress-test the criteria before the heavyweight execution stage.

The output is a **scoping spec** — a self-contained markdown file the user can review, edit, and later pass to the paired execution skill (`literature-review-execution`). It is the controlling reference for everything downstream.

## The workflow at a glance

```
User says "let's review the evidence on X"
        │
        ▼
   1. Frame the question (research question, audience, deliverable)
        │
        ▼
   2. Fix the unit of review (programmes / studies / interventions / policies / etc.)
        │
        ▼
   3. Draft inclusion and exclusion criteria
        │
        ▼
   4. Define quality-appraisal scope (study-level only by default)
        │
        ▼
   5. Agree user checkpoints upfront
        │
        ▼
   6. Pilot pass — find 3-5 candidate units, classify against draft criteria,
      surface boundary cases, refine criteria
        │
        ▼
   7. Write the scoping spec to disk
        │
        ▼
   8. Hand off to literature-review-execution (or pause; the spec persists)
```

These steps are mostly conversation. Do not rush through them. The whole point of this skill is that 30 minutes of careful scoping saves multiple agent dispatches downstream.

## 1. Frame the question

Open with a small set of focused questions. Ask in a single turn — do not interrogate the user one question at a time.

Capture:

- **Research question**, in one sentence. Push back if it is too broad ("review the literature on cardiovascular disease") or too narrow ("does atorvastatin work"). Aim for a question with a verb, a subject, and a comparator or qualifier: "Where have risk stratification programmes been deployed in high-income health systems, and have they achieved their stated aims?"
- **Audience and deliverable.** Is this for a fellowship application, a journal article, an internal briefing, a teaching resource, a grant background section? The audience determines depth and tone. Confirm the expected end format — Word document, slides, structured data file, conversational summary.
- **Time horizon and effort budget.** A two-week scoping review and a six-month systematic review are different beasts. Ask the user what kind of effort this is, and write it down.
- **What the user already knows or has read.** Ask for any existing notes, drafts, frameworks, spreadsheets, or canonical references they want you to start from. If they have prior work, read it — but do not over-anchor on it (see §9).

Write the answers into a working draft of the scoping spec immediately. Show the draft to the user before moving on.

## 2. Fix the unit of review

This is the most important decision in the whole workflow, and applied-research questions often live or die by it. **Ask explicitly.**

Common unit types in applied research:

- **Programmes** — bounded interventions delivered by a defined organisation in a defined population (e.g. a deployed risk stratification programme). Boundaries are organisational, not biological.
- **Studies** — individual published research outputs. The unit of analysis is the paper or the trial.
- **Interventions** — a defined clinical or behavioural intervention that may be studied across many populations and settings.
- **Populations / cohorts** — when the question is about who experiences a condition.
- **Policies** — government or system-level decisions and their downstream effects.
- **Frameworks / models** — when the user is reviewing how concepts are operationalised in the literature.
- **Tools / instruments** — clinical prediction tools, screening instruments, measurement scales.

A single review can have **two levels of unit**: the user may want to review programmes (the primary unit) while collecting evidence from individual studies (the secondary unit). This dual-level pattern is common in applied research and is well-supported by the paired execution skill — Deep Search agents are tasked at primary-unit level but report at study level so the synthesis stage can aggregate both ways.

When the unit is ambiguous, present 2–3 reasonable interpretations and ask the user to pick. Once chosen, **write the unit definition into the scoping spec as a discrete section**, with worked examples of what counts and what doesn't.

## 3. Draft inclusion and exclusion criteria

Criteria should be:

- **Crisp and verbatim.** Small wording differences cause boundary disputes. Once a criterion is written, treat the wording as load-bearing.
- **Falsifiable.** Each criterion must be answerable yes/no/boundary for a given unit. "Important programmes" is not a criterion; "deployed in a defined population of ≥5,000 people for ≥12 months" is.
- **Stated as a small set, all required.** Aim for 3–6 inclusion criteria, with each required for inclusion. Mixing required and optional criteria in one list creates confusion.
- **Paired with explicit exclusions where useful.** If a class of unit looks like it should be included but the user wants it out (e.g. clinical prediction tools used as decision aids, in a programme-level review), call that out as a named exclusion with reasoning.

When the user has a strong intuition that something should be in or out but the current criteria don't capture it cleanly, that is a signal to refine the criteria — not to override them case by case. Hold the criteria load-bearing.

If the review has any **structurally adjacent concepts** that are deliberately out of scope (e.g. network-identification rules adjacent to risk stratification but mechanistically different), record them as a separate "adjacent concepts" section in the spec. This is more useful than burying exclusions in prose.

## 4. Define quality-appraisal scope

By default, **appraise at study level, not at unit level.** Each cited study gets a quality judgement with brief justification. The synthesis stage will aggregate study-level quality into a unit-level evidence picture in narrative form, without forcing a single overall confidence grade per unit.

Ask the user:

- Which quality framework fits the unit type? Common defaults: CASP for qualitative studies, ROBINS-I or RoB 2 for trials and non-randomised effectiveness studies, AGREE for guidelines, AMSTAR for systematic reviews. For programme evaluations specifically, GRADE-CERQual or a bespoke "Strong / Moderate / Weak with justification" schema is often more honest than forcing RCT frameworks onto observational evaluation work.
- Should grey literature and non-academic sources be appraised differently from peer-reviewed work? Usually yes — note this in the spec.
- Is the user comfortable with study-level-only appraisal, or do they want a forced unit-level grade as well? Default is no forced unit-level grade.

Write the appraisal framework into the scoping spec by name.

## 5. Sources

Decide and document what sources are in scope.

- **Peer-reviewed:** PubMed, Embase, CINAHL, Cochrane, PsycINFO, etc. Pick the smallest sufficient set; over-broad searching wastes downstream tokens.
- **Grey literature:** government reports, evaluation reports, NICE, NIHR HSDR, AHRQ, WHO, Commonwealth Fund, national audit reports. Often the most important source for applied-research questions, because programme evaluations frequently never make it into peer-reviewed journals.
- **Non-academic publication:** policy think-tank reports, professional-society guidance, blog posts from named researchers if methodologically substantive.

For applied programme reviews specifically, **grey literature is usually as important as peer-reviewed evidence**, and may be the only source for programme design details. Make this explicit in the spec so the execution stage's Coordinator agent does not default to PubMed-only.

If the user has institutional database access (e.g. via their university), note this so the execution agent can use it where relevant.

## 6. User checkpoints

Agree the user checkpoints upfront, do not assume them. Default checkpoints to propose:

- **After scoping** (this skill ends here): user reads the scoping spec and confirms before execution starts.
- **After Coordinator's candidate list:** user reviews the proposed list of units before Deep Search agents are dispatched.
- **After each Deep Search batch** (optional): user reviews structured outputs as they accrue.
- **Before synthesis writing:** user reads the assembled evidence base and confirms framework before narrative synthesis.
- **After synthesis draft:** user reviews and pushes back.

Ask the user which of these they want. Write the agreed checkpoints into the spec as a named section. The execution skill respects them as hard gates.

## 7. Pilot pass

Before signing off the spec, **find 3–5 candidate units** and classify them against the draft criteria. This is a small inline pilot, not a full Coordinator dispatch. The user can do it conversationally with you or hand it to a single subagent — either is fine.

The purpose is to stress-test the criteria. Look for:

- **Boundary cases.** Units that are arguably in or out depending on which criterion you weight. These usually reveal a criterion that needs sharpening.
- **Structural adjacencies.** Units that share surface features with the target unit type but operate by a different mechanism. These often need to be promoted to a named adjacent-concept exclusion (see §3).
- **Vocabulary mismatch.** Cases where the literature uses terms differently from the user, and the criteria as worded would miss the intended scope.

If the pilot surfaces any of these, **refine the criteria first**, then re-run the classification on the pilot units. Iterate until the criteria handle every pilot case without judgement-call overrides. Then write the refined criteria into the spec.

The pilot is also where you decide whether the unit of review is right (§2). If half the pilot cases are awkward, the unit may be wrong.

## 8. Write the scoping spec to disk

Output is a single markdown file. Default path: `<workspace>/<review-name>-scoping-spec.md`. Confirm the path with the user.

Use this exact template (reproduce headings verbatim — the execution skill greps for them):

```markdown
# <Review name> — scoping spec

**Status:** draft / agreed for execution / superseded. **Version:** v1. **Date:** YYYY-MM-DD.

## 1. Research question

<one sentence, plus a short paragraph of context>

## 2. Audience and deliverable

<who, what format, what depth, what effort budget>

## 3. Unit of review

<primary unit name and definition, with worked examples of what counts and what doesn't>

<if dual-level: secondary unit and its relationship to the primary unit>

## 4. Inclusion criteria

1. <criterion 1, verbatim>
2. <criterion 2, verbatim>
…

All required for inclusion.

## 5. Exclusion criteria

1. <named exclusion 1, with reasoning>
…

## 6. Adjacent concepts (deliberately out of scope)

<for each: name, brief description, why it is adjacent rather than included>

## 7. Quality appraisal

- **Level:** study-level (default) / both study- and unit-level
- **Framework:** <named framework, e.g. CASP, RoB 2, bespoke 3-tier>
- **Grey-lit handling:** <how grey literature is appraised>

## 8. Sources

- **Peer-reviewed databases:** <list>
- **Grey literature:** <list>
- **Other:** <list>

## 9. User checkpoints

<list of agreed checkpoints>

## 10. Pilot pass

<3-5 units classified against criteria, with the criterion-refinements that resulted>

## 11. Open questions

<things the user is undecided on; flagged for revisit>

## 12. Handoff to execution

When the user is ready, this spec can be passed to `literature-review-execution` as the controlling reference. The execution skill expects this file path as input.
```

After writing the spec, **show it to the user**. Ask them to read it, edit it, and confirm before they trigger execution. If they have edits, apply them and bump the version. Do not move to execution while the user has not signed off.

## 9. Behavioural guidance

**Do not over-anchor on prior documents.** If the user provides earlier drafts, scoping notes, or spreadsheets, treat them as input not as constraint. The user's thinking evolves, and prior artefacts may reflect superseded framings. When prior work and current discussion conflict, current discussion wins — but flag the conflict.

**Be honest about uncertainty.** This is applied-research work where false confidence is worse than admitting "I don't know". When you are uncertain about a definition, a boundary, or the literature, say so. Do not hedge cosmetically.

**Avoid "honestly".** Stylistic preference of some users; never adds meaning. Just say the thing.

**Ask one question per turn only when the question is load-bearing.** For most scoping conversations, batch related questions into a single turn so the user can answer in one pass. Save single-question turns for genuinely decisive choices (e.g. "what is the unit of review?").

**Write to disk continuously.** Build the scoping spec as you go. Do not hold it in conversation memory and write it at the end — if a session is interrupted, the spec must survive.

## 10. Draft-status discipline

This skill is in draft. On every real use:

1. At the start of the session, briefly tell the user the skill is in draft and you'd value notes on what works and what doesn't.
2. At the end of the session, append a short reflective note to the file `<workspace>/literature-review-scoping-feedback.md` (create the file if missing). Format:

```markdown
## Session YYYY-MM-DD — <review name>

**What worked:** <1-3 bullets>
**What didn't:** <1-3 bullets>
**Proposed change to the skill:** <1-2 bullets or "none">
```

This feedback file is the input for the next iteration of the skill. Treat it as a first-class output, not an optional add-on.

## 11. Handoff to literature-review-execution

When the user is ready to execute:

1. Confirm the scoping spec path is final and the user has signed off.
2. Tell them they can now invoke `literature-review-execution` with the spec file path as input.
3. The execution skill will read this spec as its controlling reference and run a Coordinator → Deep Search (in series) → Synthesis workflow.

If the user wants to pause after scoping and come back later, the spec is fully self-contained — they can return any time and pick up.
