# Session resumption — picking up an interrupted review

A review may span multiple sessions because the user pauses, hits a session limit, or returns to it weeks later. This file explains how a follow-up Claude session picks up cleanly.

## What to read on resume

When the user says "let's continue the review on X" or similar:

1. Locate the workspace directory (named in `<spec-folder>/<review-name>/`).
2. Read in this order:
   - `session-log.md` — what's been done, what's in progress, where the previous session stopped.
   - The scoping spec at the path the spec points to.
   - `candidates.md` — current candidate list and Coordinator status.
   - `evidence-base.md` — the per-unit status table at the top tells you which units are DONE, IN PROGRESS, and TODO.
3. Read `literature-review-execution-feedback.md` if present — there may be skill-improvement notes from prior sessions that change how you brief subagents.

Do not re-read every per-study entry on resume. The index at the top of each file is the source of truth for status.

## Determine the resume point

The session log's most recent entry tells you what the previous session was doing. The common cases:

- **Coordinator was in progress and stopped at candidate N.** Resume by briefing a Coordinator with a "continue from candidate N+1" instruction, pointing at the candidates file's "sources still to search" list.
- **Deep Search was in progress on a unit.** Read that unit's section in `evidence-base.md`. If "Studies appraised so far" and "Studies to investigate" indicate partial work, brief a new Deep Search agent for the same unit with a "continue from the studies-to-investigate list" instruction.
- **All Deep Searches complete, Synthesis pending.** Brief the Synthesis agent directly using `agents/synthesis-brief.md`.
- **Synthesis complete, user wants iteration.** Read the synthesis output and the user's request, bump the scoping spec to a new version (with the user), brief a fresh Coordinator on the diff.

## Critical rule on resume

**Do not redo work that's already on disk.** If a unit is listed DONE in `evidence-base.md`, do not re-investigate it unless the user explicitly asks for a refresh.

If you find inconsistency between the session log and the actual files on disk, trust the files. The log records intent; the files record reality.

## Telling the user what state things are in

When you've read the resume artifacts, give the user a short status report before doing anything:

- What stage the review is in (Coordinator / Deep Search / Synthesis / Iteration).
- What's complete (counts).
- What's in progress (which agent stopped where).
- What you propose to do next.

Ask the user to confirm before dispatching the next agent. Resume is a high-stakes moment; getting the next dispatch wrong costs real tokens.

## When session-log.md is missing or sparse

If the workspace exists but the session log is missing (an earlier session didn't follow the file format), reconstruct status from the data files:

- Count candidates in `candidates.md`.
- Count units and study entries in `evidence-base.md`.
- Look at the "Last updated" headers.

Then ask the user to confirm what they remember, write a fresh session-log.md entry to bring the log up to date, and proceed.
