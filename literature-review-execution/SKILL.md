---
name: literature-review-execution
description: Execute an iterative applied-research literature review using a Coordinator → Deep Search (in series) → Synthesis multi-agent workflow. Use whenever the user has completed scoping (via the paired skill literature-review-scoping) and is ready to do the heavy work — phrases include "let's run the review", "dispatch the search", "start the literature review now", "execute the scoping spec", or any follow-up to a scoping session. Also use when the user wants to extend an in-progress review with another round of searching, or pick up a previously paused review. This skill expects a scoping-spec markdown file as its controlling input and produces a structured evidence base plus a narrative synthesis report. It dispatches subagents in series to mitigate session-limit risk; do not skip this skill in favour of one-shot searches when the user has signalled they want a real applied review.
metadata:
  type: skill
  status: draft
  paired_skill: literature-review-scoping
attribution:
  author: Neil Cockburn
  orcid: 0000-0001-9284-6991
  affiliation: University of Birmingham / Birmingham Women's and Children's NHS Foundation Trust
  version: "1.0"
  date: "2026-06-16"
  license: CC-BY-4.0
  cite_as: >
    Cockburn N (2026). literature-review-execution: a Claude skill for executing
    applied-research literature reviews (v1.0). Zenodo. https://doi.org/PENDING
---

# literature-review-execution

**Status: draft.** This skill is under active development. On every real use, record reflective notes (see §9). The user is collecting these to refine the skill.

## Purpose

Execute the literature review whose scope was established by `literature-review-scoping`. The execution stage uses three agent roles to keep the work tractable across what may be many subagent dispatches and possibly multiple sessions:

- **Coordinator** — reads the scoping spec and (if available) the prior-rounds summary, finds candidate units, classifies them against inclusion criteria, and writes each candidate to disk with a ready-to-use Deep Search prompt.
- **Deep Search agents** — one per non-trivial unit (with discretionary batching), tasked at the unit level but reporting at the study level. They appraise each cited study individually.
- **Synthesis agent** — reads the assembled evidence base(s) and the prior-rounds summary (if one exists), aggregates study-level findings to unit level, writes the narrative review, and produces a new prior-rounds summary for use in future rounds.

The architecture is sequential by default. Deep Search agents work **in series, not in parallel** — see §3 for why this matters.

**Multi-round reviews are the normal case, not an extension.** This skill assumes there may be prior rounds of search whose evidence needs integrating into any new Coordinator pass or Synthesis. The prior-rounds summary (see §6a) is the mechanism for doing this efficiently — a dense, short document that future Coordinators and Synthesis agents read instead of re-reading prior evidence bases in full.

## Model guidance

Use the most capable available model (Opus where available) for the **Coordinator** and **Synthesis** agents. These agents make high-stakes structural decisions — criterion application, boundary calls, cross-unit pattern recognition — where errors propagate through the entire review. Downgrade the Coordinator to a mid-tier model (Sonnet) only when the candidate search is highly routine, not on the basis of candidate count alone.

Use a mid-tier model (Sonnet) for **Deep Search agents**. They perform a well-defined, structured task that does not require the same depth of judgment.

## What this skill needs from the user

A path to a scoping spec markdown file produced by `literature-review-scoping`. If the user has not done scoping first, **stop and tell them**. Do not attempt to scope and execute in one go.

Confirm the user's checkpoints (recorded in §9 of the scoping spec) are still the agreed gates.

If this is a subsequent round, confirm the path to the prior-rounds summary produced by the previous round's Synthesis agent.

## The workflow at a glance

```
   Scoping spec (input)
   Prior-rounds summary (input, if round > 1)
         │
         ▼
   1. Read spec, set up workspace
         │
         ▼
   2. Coordinator: reads spec + prior-rounds summary (not full prior evidence bases)
        + finds candidate units
        + classifies each against inclusion criteria
        + writes each candidate to disk WITH a ready-to-use Deep Search prompt
         │
         ▼
   [USER CHECKPOINT: review candidate list]
         │
         ▼
   3. Deep Search: one agent per non-trivial unit, IN SERIES
        + each agent reads its pre-written prompt from candidates.md
        + appraises studies individually, appends to evidence base on disk
         │
         ▼
   [USER CHECKPOINT (optional): review batches as they accrue]
         │
         ▼
   4. Synthesis: reads evidence base(s) + prior-rounds summary + scoping spec
        + if evidence base > ~500 lines: use multi-pass pattern (see §4)
        + writes narrative report progressively to disk
        + produces new prior-rounds summary
         │
         ▼
   [USER CHECKPOINT: review synthesis draft]
         │
         ▼
   5. Final deliverable (Word document by default — confirm format first)
```

## 1. Set up the workspace

When invoked, do these things in order.

- Read the scoping spec at the path the user provides.
- If this is a subsequent round, read the prior-rounds summary. Do not read the full prior evidence base — the summary is sufficient.
- Create a workspace directory adjacent to the spec: `<spec-folder>/<review-name>/`. Confirm the path with the user.
- Within the workspace, create:
  - `evidence-base.md` — master file where Deep Search outputs accumulate. See `references/file-formats.md` for the template.
  - `candidates.md` — Coordinator output: every candidate unit, verdict, reasoning, and a ready-to-use Deep Search prompt. See same reference.
  - `rejected.md` — units excluded upfront, with reasoning.
  - `session-log.md` — running log of all agent activity, including a "Rounds completed" table (see §6a).
- Read the user's memory if available for relevant context — prior reviews, user preferences, controlled vocabulary.

## 2. Coordinator stage

The Coordinator is **one agent**. Brief it with **file paths only** — not inline content. The agent reads the files itself. This keeps the dispatch prompt short and avoids paraphrasing errors on the inclusion criteria.

Pass to the Coordinator:
1. The path to the scoping spec.
2. The path to the prior-rounds summary (if one exists). If none, say so explicitly.
3. The workspace paths (candidates.md, rejected.md).
4. A target candidate count (typically 15–40 for a substantive review).
5. Any source-access notes.

See `agents/coordinator-brief.md` for the full template. Read it before dispatching. The template with paths substituted should be nearly the entire dispatch prompt.

The Coordinator's job is **breadth, not depth**. For each candidate it writes a structured entry to `candidates.md` immediately — including a pre-written Deep Search prompt — then moves on. It does not need to hold all prior candidates in working memory simultaneously. See `agents/coordinator-brief.md` for the Deep Search prompt template to embed in each entry.

Boundary cases go on the candidates list, not in rejected. The user decides at the checkpoint whether to promote them to Deep Search.

**Do not proceed to Deep Search until the user has reviewed the candidates file.** Hard gate.

## 3. Deep Search stage — series only

After the user signs off on candidates, dispatch Deep Search agents **one at a time, in series.**

Running in series means each agent's work lands on disk before the next starts. If a session limit hits, only the in-flight agent's work is at risk.

### Coordinator-discretion batching

Batch related or small units into a single agent when they share substantial context or have a clear verdict with limited literature. Document batching choices in `session-log.md`. Batched units still report at study level.

### Briefing each Deep Search agent

**Read the pre-written prompt from the candidate's entry in `candidates.md`** — the Coordinator wrote it there. Do not reconstruct the prompt from scratch.

Pass to the agent:
1. The path to `candidates.md` and the unit name (so the agent reads its own pre-written prompt), or paste the prompt directly.
2. The path to the evidence base (for appending).
3. Any source-access notes.

See `agents/deep-search-brief.md` for the full template.

The agent **writes to disk continuously** — each study appraised and appended before the next is investigated. Task at unit level, report at study level. No cross-study synthesis. See `references/file-formats.md` for the per-study schema.

### After each Deep Search

Update `session-log.md` with: agent ID, unit covered, studies appraised, any verdict change, any flagged issues.

## 4. Synthesis stage

Read `agents/synthesis-brief.md` before dispatching. The template with file paths substituted should be nearly the entire dispatch prompt — **do not add inline content reproduced from the evidence base, prior-rounds summary, or scoping spec**. The agent reads those files itself.

Pass to the Synthesis agent (file paths only):
1. The scoping spec.
2. The current round's evidence base.
3. The prior-rounds summary (if one exists). Do not pass prior evidence bases in full.
4. The candidates file and rejected file.
5. The output path for the narrative report.
6. The output path for the new prior-rounds summary.

### Multi-pass synthesis for large evidence bases

When the evidence base is large (roughly >500 lines) or a prior-rounds evidence base also needs integrating, use two sequential agents rather than one:

**Pass 1 (orientation):** Reads the scoping spec and prior-rounds summary. Reads the evidence base progressively and writes a structured outline to disk — key findings per unit, structural patterns, conflicts. Produces `synthesis-outline.md`. Stops and writes before context is exhausted.

**Pass 2 (narrative):** Reads the outline plus the scoping spec. Writes the full narrative section by section, appending each section to the output file before moving to the next. Does not re-read the full evidence base — works from the outline.

Dispatch these as two sequential agents. Document the split in `session-log.md`.

### Progressive write — mandatory

The Synthesis agent **creates the output file immediately on starting**, even if only with a header. It writes each major section to disk before starting the next. If the session is interrupted, the file exists and the next session can see how far it got.

### What the Synthesis agent produces

Two files:
1. The narrative report.
2. A **prior-rounds summary** at `<workspace>/prior-rounds-summary.md`. See `references/prior-rounds-summary-format.md`.

## 5. Iteration

For a further round: do not discard the evidence base. Bump the scoping spec version. Brief a fresh Coordinator with the prior-rounds summary only. Append new units to the evidence base. Re-run synthesis with both the new evidence base and the prior-rounds summary as inputs. Update `session-log.md`.

## 6. User checkpoints

Default hard gates:
- After Coordinator: user reviews `candidates.md` and `rejected.md`.
- (Optional) After each Deep Search batch.
- After Synthesis: user reviews the narrative.

Never skip a checkpoint silently.

## 6a. Prior-rounds summary

The prior-rounds summary replaces full prior evidence bases as input to future Coordinators and Synthesis agents. It keeps context consumption manageable across rounds and makes multi-round integration automatic rather than something the user has to prompt for.

The Synthesis agent produces one at the end of every round. See `references/prior-rounds-summary-format.md` for the template.

The `session-log.md` maintains a "Rounds completed" table:

```markdown
## Rounds completed

| Round | Date | Units searched | Units included | Prior-rounds summary path |
|-------|------|---------------|----------------|--------------------------|
| 1     | YYYY-MM-DD | N | N | <path> |
| 2     | YYYY-MM-DD | N | N | <path> |
```

When a new session picks up from the session log, it reads this table first to understand what has been done and where the prior-rounds summary lives.

## 7. Behavioural guidance

**Pass file paths, not inline content.** When briefing subagents, pass paths to files and let agents read them. Do not reproduce the spec's criteria, evidence summaries, or prior-round findings verbatim in dispatch prompts. Paraphrasing causes criterion drift.

**Write to disk continuously.** Every agent at every stage writes incrementally. No batching output until the end.

**Maintain the session log.** Every dispatch, completion, verdict change, and batching choice is logged. When starting a fresh session from a compacted summary, the first action is updating `session-log.md` with what the summary confirms happened.

**Multi-round integration is the default.** If a user says "incorporate the previous round" — check whether a prior-rounds summary exists before doing anything else. If it does, the Synthesis agent receives its path and handles integration. If it doesn't (e.g. prior round predates this skill version), fall back to passing the prior evidence base directly.

**Confirm Word output before building.** Ask the user when about to build the final document, even when the spec specifies a format.

**Use the user's colour and style preferences.** Pull from memory if available.

**Avoid "honestly".** Stylistic preference of some users.

## 8. Reference files

Read these when you reach the relevant step — not all upfront:

- `agents/coordinator-brief.md` — template for briefing the Coordinator
- `agents/deep-search-brief.md` — template for briefing each Deep Search agent
- `agents/synthesis-brief.md` — template for briefing the Synthesis agent
- `references/file-formats.md` — file templates and per-study/per-unit schemas
- `references/prior-rounds-summary-format.md` — template and content spec for the prior-rounds summary
- `references/session-resumption.md` — how a follow-up session picks up from session-log.md

## 9. Draft-status discipline

On every real use, append to `<workspace>/literature-review-execution-feedback.md`:

```markdown
## Session YYYY-MM-DD — <review name>

**Stage(s) executed:** Coordinator / Deep Search (N units) / Synthesis / iteration round N

**What worked:** <1-3 bullets>
**What didn't:** <1-3 bullets>
**Session limits hit?** <yes/no; if yes, what was lost>
**Proposed change to the skill:** <1-2 bullets or "none">
```
