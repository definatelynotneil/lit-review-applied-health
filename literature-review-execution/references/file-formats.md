# File format templates

The execution skill builds and reads several files. These templates define their structure so every agent reads and writes them consistently.

## Candidates file (`candidates.md`)

```markdown
# Candidates — <review name>

**Status:** Coordinator pass <N>. **Last updated:** YYYY-MM-DD.
**Coverage so far:** X candidates identified, Y rejected (see rejected.md).
**Sources searched:** <list>.
**Sources still to search:** <list — empty when Coordinator is done>.

## Index

| # | Unit | Setting | Verdict | Decisive criterion |
|---|---|---|---|---|
| 1 | ... | ... | IN | n/a |
| 2 | ... | ... | BOUNDARY | criterion 3 |
| 3 | ... | ... | IN | n/a |
…

## Candidates

### 1. <Unit name> (<setting>)

- **Criterion 1 (<verbatim short name>):** YES / NO / BOUNDARY — <reasoning>
- **Criterion 2:** ...
- **Criterion N:** ...
- **Verdict:** IN / OUT / BOUNDARY
- **Decisive criterion:** <name, if OUT or BOUNDARY>
- **One-paragraph reasoning:** ...
- **Sources consulted:** <citations with URLs>
- **Notes for Deep Search:** ...

### 2. ...
```

## Rejected file (`rejected.md`)

```markdown
# Rejected candidates — <review name>

**Coverage so far:** N rejected. **Last updated:** YYYY-MM-DD.

## Rejections

### <Unit name> (<setting>)

- **Reason for rejection:** <which inclusion criterion failed, OR named as adjacent concept>
- **One-paragraph reasoning:** ...
- **Sources consulted:** ...

…
```

## Evidence base (`evidence-base.md`)

```markdown
# Evidence base — <review name>

**Status:** in progress. **Last updated:** YYYY-MM-DD.
**Units completed:** N. **Units in progress:** M.

## Index

| # | Unit | Verdict | Studies appraised | Status |
|---|---|---|---|---|
| 1 | ... | IN | 6 | DONE |
| 2 | ... | IN | 3 | IN PROGRESS |
| 3 | ... | BOUNDARY | 0 | TODO |
…

## Units

## Unit 1: <name> (<setting>)

- **Inclusion verdict (Coordinator):** IN / OUT / BOUNDARY
- **Inclusion verdict (Deep Search):** <may differ — flag below>
- **Country/system:**
- **Dates:**
- **Context:**
- **Design / Aims:**
- **Target population:**
- **Mechanism:**
- **Studies appraised so far:** N
- **Studies to investigate (not yet appraised):** <list>

### Verdict change reasoning (if applicable)

<paragraph>

### Studies

#### Study 1: <First-author Year — short title>

- **Citation (full):** ...
- **URL / DOI:** ...
- **Study type:** ...
- **Population:** ...
- **Intervention / exposure:** ...
- **Comparator:** ...
- **Outcomes reported:** ...
- **Quality appraisal:**
  - **Framework used:** ...
  - **Rating:** ...
  - **Justification:** ...
- **Relevance to the unit:** ...
- **Notes:** ...

#### Study 2: ...

## Unit 2: ...
```

## Session log (`session-log.md`)

```markdown
# Session log — <review name>

## Session YYYY-MM-DD HH:MM (agent role)

- **Stage:** Coordinator / Deep Search / Synthesis
- **Agent ID:** <if known>
- **Brief:** <one-line summary of what the agent was asked to do>
- **Output:** <files written / units covered / studies appraised>
- **Verdict changes:** <list any>
- **Issues flagged:** <e.g. "could not access database X", "no published evidence for unit Y">
- **Session limit hit?** <yes/no; if yes, what was lost>
- **Picked up by:** <next agent ID, when applicable>

## Session YYYY-MM-DD HH:MM ...
```

## Feedback file (`literature-review-execution-feedback.md`)

```markdown
# Execution skill feedback

This file collects reflective notes from each real use of the literature-review-execution skill. The skill is in draft; these notes refine it.

## Session YYYY-MM-DD — <review name>

**Stage(s) executed:** Coordinator / Deep Search (N units) / Synthesis / iteration round N

**What worked:**
- ...

**What didn't:**
- ...

**Session limits hit?** <yes/no; if yes, what was lost>

**Proposed change to the skill:**
- ...

## Session ...
```
