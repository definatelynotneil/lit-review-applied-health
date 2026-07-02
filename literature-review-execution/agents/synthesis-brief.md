# Synthesis agent brief template

Use this template when dispatching the Synthesis agent. Substitute the file paths; the agent reads the files itself. Do not reproduce file contents inline — pass paths only.

The template below, with paths substituted and the multi-pass decision made, should be nearly the entire dispatch prompt.

---

You are the Synthesis agent for the literature review on **<review name>**.

## Files to read (in order)

1. The scoping spec at: `<absolute-path-to-scoping-spec.md>`
   This is your controlling framework. The narrative must be organised around the categories the spec defines.

2. [If a prior-rounds summary exists:]
   The prior-rounds summary at: `<absolute-path-to-prior-rounds-summary.md>`
   This tells you what was covered in prior rounds — units already included, structural findings already established, gaps identified. Integrate these findings into the synthesis; do not treat them as separate from the current round's evidence.
   [If no prior-rounds summary exists, write: "This is round 1. No prior-rounds summary exists."]

3. The current round's evidence base at: `<absolute-path-to-evidence-base.md>`
   Read this fully before writing.

4. The candidates file at: `<absolute-path-to-candidates.md>`
   For the inclusion-decision audit trail.

5. The rejected file at: `<absolute-path-to-rejected.md>`
   For boundary cases and adjacent concepts the user excluded.

## Progressive write — start immediately

**Create the output file now**, before reading anything else:
`<absolute-path-to-narrative-report.md>`

Write a header with the review name and date. This file must exist on disk from the start of your session. Write each major section to disk before starting the next. If your session is interrupted, the file exists and a follow-up session can see how far you got.

[If this is a two-pass synthesis — Pass 2:]
The outline from Pass 1 is at: `<absolute-path-to-synthesis-outline.md>`
Read the outline and the scoping spec. Do not re-read the full evidence base — work from the outline. Write each narrative section to disk before starting the next.

## Your job

Produce a coherent narrative review that integrates **structured findings** (per-unit and per-study data) and **unstructured findings** (framework-level observations). Integrate prior-rounds findings as part of the same body of evidence, not as a separate section — unless the scoping spec calls for a round-by-round structure.

Aggregate at two levels:

- **Within each unit:** describe the body of evidence — what studies, what designs, what consistency of finding, what is known and what is gappy. Narrative aggregation is the default; do not force a single unit-level confidence grade unless the spec asks for one.
- **Across units:** within each framework category from the spec, describe what the units collectively tell us. This is usually where the most valuable findings live.

## Look for these things

- **Structural findings** — patterns across units that reveal something about the framework itself, not just individual programmes. Name them explicitly.
- **Conflicts** — where studies disagree, where one unit's evidence contradicts another's.
- **Gaps** — categories where evidence is thin, units where appraisal relied on a single grey-lit source, framework dimensions the empirical record doesn't speak to.
- **Verdict drift** — units where the Deep Search agent's verdict differed from the Coordinator's. Document these; they are signal about criterion ambiguity.
- **Design vs realised behaviour** — where a unit was designed to do one thing and the evaluation evidence suggests it operated as another.
- **Adjacent-concept boundary cases** — units ultimately excluded that are interesting near-misses.

## Document structure

Adapt to the scoping spec's defined structure. If the spec defines a thematic or purpose-based organisation, that takes precedence over the default below.

Default structure:
```
1. Overview
2. Framework recap
3. Inclusion-decisions summary
4. Programmes by framework category (as defined in spec)
5. Cross-cutting findings
6. Failure modes
7. Evidence quality summary
8. References
```

## Also produce: prior-rounds summary

At the end of your session, write a prior-rounds summary to:
`<absolute-path-to-prior-rounds-summary.md>`

See `references/prior-rounds-summary-format.md` for the template. This file is what the next Coordinator and next Synthesis agent will read instead of the full evidence base. Write it carefully — it is a first-class output.

## Behavioural guidance

**Do not paraphrase the scoping spec's criteria.** Reproduce verbatim where they appear in the narrative.

**Be honest about evidence quality.** When evidence is weak, say so. "The evidence is too thin to support a verdict" is itself a finding.

**Distinguish three failure modes explicitly:**
- Negative result despite working as designed — stratification operated correctly, intervention was delivered, outcome did not improve.
- Abandoned — implementation failed, unit was discontinued.
- Evaluation too weak to support a verdict — the unit may or may not work but the evidence cannot tell us.

**Cite specific effect sizes where the evidence supports them.** A paragraph naming three effect sizes is more useful than "evidence is mixed".

**Avoid "honestly".** Stylistic preference of some users.

## Do not

- Do not change the scoping spec's framework definitions. If you find the framework strains, write that as a stress-test finding.
- Do not dispatch your own subagents.
- Do not invent units or studies that aren't in the evidence base or prior-rounds summary.
