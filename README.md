# Applied Research Literature Review Skills for Claude

**Author:** Neil Cockburn  
**ORCID:** [0000-0001-9284-6991](https://orcid.org/0000-0001-9284-6991)  
**Affiliation:** University of Birmingham / Birmingham Women's and Children's NHS Foundation Trust  
**License:** [CC-BY 4.0](LICENSE)  
**Version:** 1.0 (2026-06-16)  
**Cite as:** See [CITATION.cff](CITATION.cff) or the Zenodo record (DOI: PENDING)

---

## What these skills are

These are two paired **Claude skills** for conducting applied-research literature reviews. They were developed to support applied researchers, public health academics, and evidence-synthesis practitioners who need more than a one-shot web search but less than a full registered systematic review.

A Claude skill is a markdown file (packaged as a `.skill` archive) that instructs Claude how to carry out a structured workflow. Skills are installed into Claude Cowork or Claude Desktop and are automatically used when you describe the right task.

The two skills form a single paired workflow:

| Skill | Role |
|---|---|
| `literature-review-scoping` | **First.** Frames the question, defines the unit of review, drafts inclusion/exclusion criteria, runs a pilot pass, and produces a controlling scoping spec. |
| `literature-review-execution` | **Second.** Reads the scoping spec and runs a multi-agent Coordinator → Deep Search → Synthesis pipeline to execute the review. |

---

## Status

Both skills are in **active development (draft)**. They work well, but the workflows are being refined based on real use. See the feedback notes in each skill for the current known limitations.

---

## Installation

1. Download the `.skill` files from this repository (or the Zenodo deposit).
2. In Claude Cowork or Claude Desktop, go to **Skills** → **Install skill**.
3. Install `literature-review-scoping.skill` and `literature-review-execution.skill`.
4. The skills will appear in your skill list and activate automatically when you describe a literature review task.

---

## How to use

**Start with scoping:**
> "I want to review the evidence on [topic]. Let's scope this properly."

Claude will run the scoping workflow with you, producing a scoping spec file. Review and confirm that spec before proceeding.

**Then execute:**
> "Let's run the review now." *(with the scoping spec file available in your workspace)*

Claude will coordinate a multi-agent search and synthesis pipeline.

---

## Attribution

These skills are published under [Creative Commons Attribution 4.0 (CC-BY 4.0)](LICENSE). You are free to use, adapt, and redistribute them — including in your own research — provided you credit the original author.

If you use these skills in published work, please cite them using the reference in [CITATION.cff](CITATION.cff).

---

## Contact

Neil Cockburn  
ORCID: [0000-0001-9284-6991](https://orcid.org/0000-0001-9284-6991)  
University of Birmingham profile: https://research.birmingham.ac.uk/en/persons/neil-cockburn-2/
