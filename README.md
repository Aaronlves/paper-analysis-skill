# Paper Analysis Skill

`paper-analysis` is a general Codex skill for analyzing academic sources as arguments, debate-framing moves, and topic maps. It is especially useful for philosophy papers, but it also works for argumentative articles, book chapters, canonical textbooks, introductions, handbooks, and survey chapters.

The repository is project-neutral. It does not contain private research context, personal file paths, project structure, unpublished arguments, or project-specific claims.

## What This Skill Is For

Use `paper-analysis` when you want Codex to:

- check source access before analysis;
- distinguish full-source analysis from abstract-only or excerpt-only analysis;
- triage a source's relevance to a research question;
- identify the central question, thesis, and dialectical target;
- reconstruct arguments in premise-conclusion form when helpful;
- assess logical, conceptual, textual, historical, or empirical support;
- identify how an author frames a debate and rival views;
- map objections and replies;
- produce a topic map for textbooks, introductions, handbooks, or survey chapters;
- place a source in a literature review;
- screen bibliography leads;
- propose use candidates without editing project files.

## Companion Skills

This public skill only names three optional companion skills:

- `pdf` for PDF extraction, OCR, page rendering, pagination checks, figures, tables, appendices, and visual verification.
- `zotero` for citation records, library metadata, bibliography export, and library lookup.
- `philosophy-writing` when analysis turns into drafting, revising, or evaluating philosophical prose.

Project-specific extensions, local file policies, and private research memory should live outside this repository.

## Installation

Clone the repository into your Codex skills folder:

```bash
git clone https://github.com/Aaronlves/paper-analysis-skill.git ~/.codex/skills/paper-analysis
```

If you already have a local copy, update it with:

```bash
cd ~/.codex/skills/paper-analysis
git pull
```

The public skill folder contains:

```text
paper-analysis/
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

## Basic Usage

Ask Codex to use `paper-analysis` and provide a PDF, citation, abstract, excerpt, note, or pasted text.

Examples:

```text
Use paper-analysis to read this paper, reconstruct its argument, and assess the evidence.
```

```text
Use paper-analysis to triage this article for my project. I only need the relevance score, central thesis, and whether it is worth a full read.
```

```text
Use paper-analysis on this abstract only. Be explicit about what cannot yet be claimed without the full text.
```

```text
Use paper-analysis to map the topics in this handbook chapter before recommending which sections deserve closer reading.
```

```text
Use paper-analysis to screen this paper's bibliography and identify the strongest sources to follow up.
```

## Workflow Overview

```mermaid
flowchart TD
    A["Input<br/>PDF, citation, abstract, excerpt, notes, source text"] --> B["Source access check"]
    B --> C["Coarse survey"]
    C --> D{"Source type"}
    D -->|"article or argument chapter"| E["Relevance rating and depth decision"]
    D -->|"textbook, introduction, handbook, survey"| F["Canonical topic map"]
    E --> G{"Report type"}
    G -->|"high relevance or user requests full read"| H["Thorough analysis"]
    G -->|"low relevance or quick triage"| I["Concise triage"]
    G -->|"limited access"| J["Provisional analysis"]
    F --> K["Topic architecture and debate map"]
    H --> L["Bibliography screening"]
    I --> L
    J --> L
    K --> L
    L --> M["Use candidates<br/>no file updates unless authorized"]
```

## Step 1: Establish Source Access

Before analysis, Codex should state what it can inspect:

- full text available and readable;
- full text available but extraction unreliable;
- full text available but pagination unreliable;
- abstract or excerpt only;
- citation or metadata only;
- user notes only;
- unavailable, incomplete, or corrupted source.

This matters because the report should not claim full-source analysis when only partial material was available. Page-specific claims require verified pagination. Quotations require checking against the source text.

## Step 2: Identify the Source

When available, the report should record:

- one complete citation in the requested style, or APA 7 by default;
- version status: published, accepted manuscript, preprint, draft, or unknown;
- source file, citation, or supplied source location;
- source access status;
- selectable-text reliability;
- pagination reliability;
- relevant non-body materials, such as notes, tables, figures, appendices, or bibliography;
- reading status: coarse survey, thorough reading, topic map, or limited-access analysis.

The analyzed source's bibliographic record belongs in one `Reference` field under `Metadata`. The report should not repeat the same bibliographic details in several fields or add a duplicate final `References` section.

## Step 3: Survey Before Rating

The first pass should survey the whole source:

1. read the abstract, introduction, conclusion, headings, and explicit thesis statements;
2. skim every section;
3. inspect passages containing principal arguments, objections, evidence, conceptual machinery, and historical framing;
4. inspect relevant notes, figures, tables, appendices, or formal apparatus;
5. record the central question, thesis, dialectical target, debate framing, argument route, and likely project use.

This prevents Codex from overrating a source because of keywords in the title, abstract, or table of contents.

## Step 4: Choose the Reading Mode

| Mode | Use when |
| --- | --- |
| `analysis-only` | The user wants a report without project-use suggestions or file updates. |
| `analysis-plus-use-candidates` | The user may want later project integration, but has not authorized file updates. |
| `analysis-plus-authorized-updates` | The user explicitly authorizes updates to exact files or file classes. |
| `canonical-topic-map` | The source is a textbook, introduction, handbook, survey chapter, or broad orientation source. |

Default to `analysis-plus-use-candidates` unless the user says otherwise.

## Step 5: Rate Project Relevance

When the user supplies project context, use this 0-5 relevance scale:

| Score | Meaning |
| --- | --- |
| 0 | No identifiable use. |
| 1 | Remote topical overlap. |
| 2 | Limited background or bibliographic use. |
| 2.5 | Borderline; no clear argumentative role yet. |
| 3 | Clear use for a concept, premise, objection, case, or debate narrative. |
| 4 | Direct and substantial use in a live argument, section, or literature review. |
| 5 | Central source that materially shapes a thesis, core premise, or major objection and reply. |

The score measures usefulness for the user's project, not the source's philosophical quality. A rating above 2.5 requires a specific prospective role.

If no project context exists, omit numerical relevance scoring unless the user asks for it.

## Step 6: Choose the Report Type

### Thorough analysis

Use this when the full text is available and the source is substantially relevant or the user requests a full reading.

Include:

- metadata and source access;
- relevance rating when project context exists;
- debate-framing profile;
- central concepts and distinctions;
- question, thesis, and dialectical target;
- argument reconstruction;
- premise support;
- logical, content, and evidence checks;
- strongest objection and reply;
- historical or literature placement;
- bibliography screening;
- use candidates.

### Concise triage

Use this when relevance is low, the user asks for quick triage, or the source does not yet warrant close reading.

Include:

- metadata;
- relevance rating and rationale;
- central question and thesis;
- compact debate-framing note;
- main argumentative route;
- limited possible relevance;
- strongest references worth following;
- open questions.

### Provisional analysis

Use this when only an abstract, excerpt, citation, notes, or incomplete text is available.

Clearly separate:

- what can responsibly be said;
- what cannot yet be claimed;
- likely question, thesis, or topic;
- possible relevance;
- verification needed before stronger claims.

### Canonical topic map

Use this for textbooks, introductions, handbooks, survey chapters, or broad orientation sources.

Map:

- table-of-contents structure;
- chapter or section sequence;
- recurring distinctions;
- major topics and subtopics;
- debates or rival views introduced;
- examples and cases used to organize the field;
- sources repeatedly treated as central;
- topics that are genuinely distinct rather than variant terminology.

Do not treat a textbook's narrative as settled field history unless independently verified.

## Step 7: Reconstruct Arguments

The analysis should distinguish:

- conclusion;
- explicit premises;
- suppressed premises;
- intermediate conclusions;
- inferential links;
- evidence for each major premise;
- objections and replies;
- remaining pressure points.

Premise-conclusion reconstruction is useful when it clarifies the argument. It should not be forced onto historical, interpretive, empirical, survey, or methodological sources when another structure better captures the source.

## Step 8: Build a Debate-Framing Profile

A strong report explains how the author makes the debate intelligible.

Identify:

- problem setup;
- live question;
- rival philosophers, views, or camps;
- whether each rival is a target, ally, partial ally, foil, precursor, competitor, or source of machinery;
- standards used to evaluate rivals;
- claimed gap, neglected distinction, unresolved pressure, or mistaken framing;
- contribution type: solution, correction, synthesis, reframing, extension, restriction, deflation, methodological shift, or other;
- which parts are the author's historical narrative rather than independently verified history.

This prevents the report from becoming a neutral author list.

## Step 9: Check Concepts and Evidence

For central concepts, ask:

- What does the term mean in this source?
- Why does the author introduce it?
- What argumentative or organizing work does it perform?
- Is it exhaustive, exclusive, stable, or contested?
- What nearby concept should it not be confused with?
- Does the author's usage differ from standard or neighboring uses?

For evidence, separate:

- logical support;
- conceptual support;
- empirical support;
- textual or historical support;
- methodological support;
- unsupported assertion;
- second-hand report requiring verification.

## Step 10: Screen the Bibliography

Bibliography screening should prioritize references that:

- define or clarify a central concept;
- support or attack a premise;
- provide an important objection;
- supply a vivid case;
- represent a major position;
- mark a historical turning point;
- provide recent or foundational intervention;
- clarify the source's dialectical target or debate-framing profile.

Separate verified sources from follow-up leads. Never use an unread bibliography item as independent support.

## Step 11: Handle Use Candidates Safely

Use candidates are proposals, not file updates.

When project context exists, the report may propose:

- possible source role;
- priority;
- where the source might be used;
- how to use it;
- how not to use it;
- verification tasks before citation or file updates.

Codex should not edit argument maps, notes, bibliographies, reading lists, literature review files, or project memory unless the user explicitly authorizes those edits or provides a local workflow that authorizes them.

## Report Templates

### Thorough report

```markdown
# Author (Year): Short Title

## 1. Metadata
- Reference:
- Source file or citation:
- Version status:
- Source access status:
- Selectable-text reliability:
- Pagination reliability:
- Relevant non-body materials:
- Reading status:
- Additional references used:

## 2. Relevance Rating
- Rating:
- Rationale:
- Recommended role:

## 3. Debate-Framing Profile
- Problem setup:
- Live question:
- Rival philosophers, views, or camps and their roles:
- Standards used to evaluate rivals:
- Claimed gap or unresolved pressure:
- Contribution type:
- Author's historical narrative:
- Independently verified or still-unverified history:

## 4. Concepts, Question, Thesis, and Dialectical Target
## 5. Arguments and Checks
## 6. Evidence and Evidence Check
## 7. Strongest Objection and Reply
## 8. Contribution and Historical Placement
## 9. Bibliography Screening
### Verified Sources Worth Using
### Follow-Up Leads Requiring Verification
## 10. Problems and Open Questions
## 11. Use Candidates
```

### Concise triage

```markdown
# Author (Year): Short Title

## Metadata
- Reference:
- Source access status:
- Reading status:

## Relevance Rating
## Gist
## Compact Debate-Framing Note
## Limited Project Relevance
## References Worth Following
## Open Questions
## Use Candidates
```

### Provisional analysis

```markdown
# Provisional Analysis: Author (Year): Short Title

## Metadata
- Reference:
- Available material:
- Missing material:
- Source-access limitation:

## What Can Responsibly Be Said
## What Cannot Yet Be Claimed
## Likely Question, Thesis, or Topic
## Possible Relevance
## Verification Needed
## Use Candidates
```

### Canonical topic map

```markdown
# Topic Map: Author (Year): Short Title

## Metadata
- Reference:
- Source access status:
- Reading status:

## Topic Architecture
## Major Distinctions
## Rival Views or Debate Camps
## Topic-by-Topic Notes
## Bibliography Leads
## Missing or Follow-Up Topics
## Use Candidates
```

## Quality Checklist

Before finishing, verify:

- source access status is accurate;
- reading status is coarse, provisional, thorough, or topic-map;
- relevance rating has a concrete project-based rationale when project context exists;
- thesis and dialectical target are precise and charitable;
- debate framing is distinguished from independently verified history;
- major arguments are reconstructed rather than merely summarized;
- every major premise is connected to its support;
- logical, content, and evidence checks remain distinct;
- page citations and metadata are accurate where available;
- bibliographic information appears once in the Metadata citation;
- no separate final `References` section duplicates the analyzed source's citation;
- author's claims, other sources' claims, analyst assessment, and project commitments remain separate;
- bibliography recommendations are screened and unread leads are labeled;
- use candidates do not pretend to be completed file updates;
- no unauthorized file updates were performed.

## Building a Private Project Extension

For a full research workflow, keep this public skill general and create a separate private extension. The extension should supply project context, relevance criteria, file paths, templates, and write permissions.

Recommended layout:

```text
project-paper-analysis/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── project-context.md
    ├── report-templates.md
    └── workspace-policy.md
```

Use this prompt to create one:

```text
Build a private project-specific extension for the installed `paper-analysis`
skill. Do not copy or rewrite the general paper analysis method. The extension
must use `paper-analysis` for general reading, argument reconstruction,
evidence checking, relevance triage, debate-framing analysis, canonical topic
mapping, and bibliography screening, then add only my local project context and
workflow rules.

Create the extension as a separate skill named `[project-name]-paper-analysis`
in `[private skill directory]`. Keep it outside any public repository.

Include:

- the project question, thesis, and stable commitments;
- tentative hypotheses and open questions, clearly separated from stable claims;
- project-specific relevance criteria;
- preferred report templates;
- citation style and evidence rules;
- paths and naming conventions for private files;
- rules for when Codex may read, create, or update project files;
- privacy boundaries and material that must not be exported, searched, or published.

Design requirements:

1. Keep general paper-reading, argument-reconstruction, evidence-checking,
   debate-framing, topic-mapping, and bibliography-screening rules in
   `paper-analysis`; do not duplicate them.
2. Make the extension trigger only when a source is being assessed for this
   specific project.
3. Tell the agent to use both skills together: the extension supplies local
   project context, and `paper-analysis` supplies the general method.
4. Treat project notes as context, not as independent scholarly evidence.
5. Require verification before promoting claims from unread or second-hand
   sources into the project argument or literature review.
6. Preserve existing project files and conventions.
7. Do not create or update shared files unless the write policy authorizes it.
8. Put long project context in clearly named reference files and keep `SKILL.md`
   concise, with explicit instructions about when each reference must be read.
9. Include `agents/openai.yaml`, validate the finished skill, and report its
   private installation path and file structure.
10. Review the completed extension for personal or sensitive information before
    any publication. Default to keeping the entire extension private.

After creating it, show me a brief boundary audit: what remains in the general
skill, what lives in the private extension, and whether project-specific or
personal information appears outside the private directory.
```

## Repository Contents

```text
SKILL.md
agents/openai.yaml
README.md
```

## Repository

GitHub: <https://github.com/Aaronlves/paper-analysis-skill>
