# Paper Analysis Skill

`paper-analysis` is a project-neutral Codex skill for source-grounded philosophical research. It analyzes philosophical texts and philosophically relevant interdisciplinary material by reconstructing concepts, distinctions, arguments, objections and replies, interpretations, cases, normative reasoning, and dialectical roles. Empirical findings are one possible kind of support for a philosophical premise or conclusion, not the default model of inquiry.

## Quick Workflow

1. State what source material is actually available.
2. Identify the source's function or genre and the user's question.
3. Survey the whole available source before claiming a full reading.
4. Choose depth from the request, access, complexity, and interpretive risk.
5. Reconstruct the source without merging attribution, charitable repair, and evaluation.
6. Check concepts, support, scope, objections, and debate framing.
7. Screen bibliography leads and propose project uses only at the authorized level.

Project relevance is optional and separate from reading depth. A low-relevance source can still receive a thorough analysis when the user requests one or the source is foundational, complex, or interpretively risky.

## Public Skill vs. Private Extension

This repository contains only the reusable method. Keep private research claims, personal paths, project status, local templates, and file-update policies in a separate project extension.

A private extension can look like:

```text
project-paper-analysis/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── project-context.md
    ├── report-template.md
    └── write-policy.md
```

The extension may set a default report destination or authorize bounded updates. It should not weaken the general skill's source discipline or copy private content back into this public repository.

## Installation

Clone the repository into the Codex skills folder:

```bash
git clone https://github.com/Aaronlves/paper-analysis-skill.git ~/.codex/skills/paper-analysis
```

The operational bundle is:

```text
paper-analysis/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── analysis-checks.md
    ├── bibliography-and-handoff.md
    └── report-templates.md
```

`README.md` is user-facing documentation; Codex follows `SKILL.md` and loads references as needed.

## Use It For

- full-text, excerpt-only, abstract-only, or metadata-limited analysis;
- thesis, purpose, argument, interpretation, concept, objection, and evidence reconstruction;
- debate-framing and rival-view mapping;
- historical or exegetical interpretation;
- phenomenological or descriptive analysis;
- formal or empirical material with philosophical significance;
- genuine overview, textbook, introduction, and survey topic maps;
- bibliography screening and project-use candidates.

Optional companion skills:

- Use `pdf` for PDF access, extraction, pagination, OCR, and visual verification.
- Use `zotero` for Zotero library lookup, citation records, and bibliography export.
- Use `philosophy-writing` when a completed analysis becomes prose drafting or revision.

Do not rely on this skill for generic citation-only checks, publication-readiness review, or project-file updates unless the user separately authorizes those tasks.

## Reading Modes

| Mode | Use |
| --- | --- |
| `analysis-only` | Analyze without project-use proposals or file updates. |
| `analysis-plus-handoff-candidates` | Analyze and propose later uses without writing project files. |
| `analysis-plus-authorized-updates` | Update only exact targets authorized for the current task. |
| `topic-map` | Map a genuine overview, textbook, introduction, or survey source. |
| `hybrid` | Combine topic mapping with close analysis of an authored argument. |

Authored handbook chapters are not automatically surveys. Route by the chapter's function, not its container.

## Evidential Layers

The skill keeps separate:

- what the author explicitly claims;
- what the author reports about other sources;
- what a source-supported reconstruction adds;
- what the analyst supplies as charitable repair, objection, or evaluation;
- what a user or project may responsibly use the source for.

This matters because a stronger charitable argument may be philosophically useful without being textually attributable to the author.

## Example Prompts

```text
Use $paper-analysis to analyze this paper thoroughly. Separate the author's explicit argument, your reconstruction, and your evaluation.
```

```text
Use $paper-analysis on this excerpt only. State what cannot be established without the full text.
```

```text
Use $paper-analysis to assess this authored handbook chapter. Decide from its function whether it needs argument analysis, a topic map, or both.
```

```text
Use $paper-analysis to map this historical interpretation, its textual evidence, rival readings, and philosophical significance.
```

## Validation

After changing the skill, run the current Codex skill validator if one is available.

Also verify that every reference named in `SKILL.md` exists and that `agents/openai.yaml` still matches the trigger and workflow. Basic structural validation does not detect reference drift, duplicated instructions, privacy leakage, or semantic routing conflicts.

## Privacy

Before publishing changes, scan for personal names, absolute local paths, institutional details, unpublished arguments, draft prose, and project-specific terminology. Keep public examples philosophically neutral and clearly generic.
