---
name: paper-analysis
description: Analyze academic papers, PDFs, citations, abstracts, excerpts, notes, canonical textbooks, introductions, handbooks, or survey chapters as arguments, debate-framing moves, and topic maps. Use for source-access checks, relevance triage, thesis and argument reconstruction, debate placement, rival-view mapping, evidence assessment, bibliography screening, provisional analysis, or project-use candidates. Do not update project files unless explicitly authorized.
---

# Paper Analysis

Analyze academic sources as argumentative contributions, not as neutral summaries.

Preserve these distinctions:

- what the author argues;
- how the author frames the debate and rival views;
- what the author assumes;
- what the evidence supports;
- what other sources report;
- what the analyst assesses;
- what a user or project may responsibly use the source for.

This skill analyzes the source itself. It may propose downstream project uses, but it must not silently perform project-file updates.

## Related Skills

Use related skills when available:

- use `pdf` for PDF extraction, OCR, page rendering, pagination checks, figures, tables, appendices, and visual checks;
- use `zotero` for citation records, library metadata, bibliography export, and library lookup;
- use `philosophy-writing` when analysis turns into drafting, revising, or evaluating philosophical prose.

Do not assume that any private project extension exists. If the user supplies local project instructions, follow them without copying private project content into this general skill.

## Core Commitments

- Survey the whole source before rating or reporting on it. Do not infer the argument from the title, abstract, or introduction alone.
- Read closely before giving a full analysis when the full text is available.
- Distinguish author claims, author assumptions, other sources' claims, analyst assessment, and project use.
- Reconstruct the strongest plausible version of an argument before criticizing it.
- Tie major premises to the evidence or argument offered for them.
- Support paper-specific and contested claims with page citations whenever pagination is available.
- Never invent quotations, page numbers, citations, bibliography entries, DOI values, evidence, argumentative steps, or source positions.
- You are allowed to say "I don't know" or "I am not sure" if uncertain.
- Use the user's requested citation style. If none is specified, use APA 7.
- Do not treat project notes, memory, or workflow files as independent scholarly evidence.
- Do not treat unread bibliography items as independent support.

## Source Access Status

Before analysis, classify access as one of:

- full text available and readable;
- full text available but extraction unreliable;
- full text available but pagination unreliable;
- abstract/excerpt only;
- citation/metadata only;
- notes supplied by user only;
- unavailable or corrupted source.

Match analysis depth to source access.

Do not claim full-source analysis unless the full text has actually been inspected. Do not claim page-specific support unless pagination has been verified. Do not quote unless the quotation has been checked against the source text.

If the user provides only an abstract, citation, note, or excerpt, state that the analysis is provisional and limited to the supplied material. Do not apply a full-text reading claim.

If source corruption, missing pages, or ambiguity prevents responsible triage, resolve or report that problem before rating.

## Reading Modes

Before acting, choose the narrowest mode that fits the request:

- `analysis-only`: analyze and report without file updates.
- `analysis-plus-use-candidates`: analyze and propose later project uses; do not update files.
- `analysis-plus-authorized-updates`: update only the exact files or file classes explicitly authorized by the user.
- `canonical-topic-map`: for textbooks, introductions, handbooks, or survey chapters, identify major topics, distinctions, debate map, and possible note or reading uses.

If the user does not specify a mode, use `analysis-plus-use-candidates`.

## Default Workflow

1. Identify the source: title, author, year, venue, DOI if available, version, source path, citation, or supplied material.
2. Establish access status: full text, partial text, scan/OCR, corrupted source, missing pages, or extraction unreliable.
3. Check pagination before page-specific claims. Distinguish PDF page numbers from printed page numbers.
4. Do a coarse first pass: question, thesis, dialectical target, debate framing, structure, and relevance rating from 0 to 5 when project context exists.
5. If relevance is above 2.5, do a thorough second pass. If relevance is 2.5 or below, produce a concise report.
6. If the source is a canonical textbook, introduction, handbook, or survey chapter, map its topic architecture before narrowing to thesis reconstruction.
7. Reconstruct arguments by conclusion, premises, inferential link, objections, replies, and evidence for each major premise.
8. For thorough reports, include a debate-framing profile: problem setup, live question, rival philosophers or views and their roles, evaluative standards used against rivals, claimed gap, contribution type, and the boundary between the author's own narrative and independently verified history.
9. Screen the bibliography for sources worth following, but do not promote leads into project state by default.
10. Report use candidates only as candidates unless the user authorizes updates.

## Relevance Scale

When the user has a research project, rate prospective project relevance from 0 to 5 and explain the rating:

- `0`: no identifiable use.
- `1`: remote topical overlap.
- `2`: limited background or bibliographic use.
- `2.5`: borderline; no clear argumentative role yet.
- `3`: clear use for a concept, premise, objection, case, or debate narrative.
- `4`: direct and substantial use in a live argument, section, or literature review.
- `5`: central source that materially shapes a thesis, core premise, or major objection and reply.

The score measures project usefulness, not philosophical quality. Do not inflate the score because a source shares keywords with the project. A rating above 2.5 requires a specific prospective role.

If no project context exists, omit numerical relevance scoring unless the user requests it.

## Canonical Topic-Map Mode

For textbooks, introductions, handbooks, surveys, and other broad orientation sources, first map the source's topic coverage:

- table-of-contents structure;
- chapter or section sequence;
- recurring distinctions;
- major topics and subtopics;
- debates or rival views introduced;
- examples and cases used to organize the field;
- sources repeatedly treated as central;
- topics that are genuinely distinct rather than variant terminology.

Use this mode when the source is being used to orient a field, build a reading plan, compare conceptual taxonomies, or identify candidate notes. Do not treat a textbook's narrative as settled field history unless independently verified.

## Analyze Concepts and Arguments

For each central concept or distinction, explain:

- what it means in the source;
- why the author introduces it;
- what argumentative or organizing work it performs;
- whether it is exhaustive, exclusive, stable, or contested;
- what nearby concept it should not be confused with;
- whether the author's use differs from standard or neighboring uses.

For each major argument, distinguish:

- **Reconstruction:** State the premises and conclusion charitably.
- **Premise support:** Identify what supports each premise.
- **Logical check:** Assess validity, inferential gaps, equivocation, suppressed premises, and scope shifts.
- **Content check:** Assess the clarity, plausibility, and independent support of the premises.
- **Evidence check:** Assess whether the evidence supports the premise and whether checked empirical, textual, historical, or argumentative counterevidence exists.
- **Project pressure:** If project context exists, state whether this argument supports, pressures, complicates, or merely contextualizes the project.

Identify the kinds of support used: thought experiments, cases, conceptual distinctions, textual interpretation, formal models, empirical data, intuitions, linguistic evidence, explanatory virtues, theoretical costs, historical narrative, or burden-shifting.

## Figures, Tables, Notes, and Appendices

If the source's argument depends on a table, figure, diagram, appendix, footnote, endnote, formal notation, textual apparatus, or non-body material, inspect that material directly.

Do not rely only on extracted body text when the relevant support is visual, tabular, formal, mathematical, or note-based.

If relevant non-body material cannot be inspected, mark the analysis as incomplete and identify what remains unchecked.

## Debate-Framing Profile

For thorough reports, identify how the author makes the debate intelligible:

- problem setup;
- live question;
- rival philosophers, views, or camps;
- whether each rival is a target, ally, partial ally, foil, precursor, competitor, or source of machinery;
- standards used to evaluate rivals;
- claimed gap, neglected distinction, unresolved pressure, or mistaken framing;
- contribution type: solution, correction, synthesis, reframing, extension, restriction, deflation, methodological shift, or other;
- what belongs to the author's own historical narrative rather than independently verified history.

Do not replace relational placement with an author list. Do not convert the author's framing into settled field history unless independently checked.

## Screen the Bibliography

Prioritize references that:

- define or clarify a central concept;
- support or attack a premise;
- provide an important objection;
- supply a vivid case;
- represent a major position;
- mark a historical turning point;
- provide recent or foundational intervention;
- clarify the source's dialectical target or debate-framing profile.

Separate verified sources from follow-up leads. Never use an unread bibliography item as independent support.

## Write the Report

Use this full structure for a thorough analysis unless the user supplies a more specific template:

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

Use this structure for a concise triage report:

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

Use this structure for provisional abstract/excerpt/metadata-only analysis:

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

Use this structure for canonical topic maps:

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

Put the analyzed source's bibliographic record in one `Reference` field under Metadata. Put any additional works actually cited in the report under `Additional references used`. Do not add a separate final References section that duplicates the analyzed source's citation.

## Use Candidates and File Updates

Use candidates are proposals, not file updates. When relevant, include:

- proposed source role;
- reason;
- confidence;
- needed citation or quotation checks;
- candidate concept, premise, objection, or section;
- how to use the source;
- how not to use the source.

Default behavior is read-only analysis plus use candidates.

Update argument maps, literature review files, bibliographies, reading lists, historical lineages, notes, or project memory only when the user requests it or supplies a project workflow that authorizes it.

## Quality Check

Before finishing, verify that:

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
- no separate final References section duplicates the analyzed source's citation;
- author's claims, other sources' claims, analyst assessment, and project commitments remain separate;
- bibliography recommendations are screened and unread leads are labeled;
- use candidates do not pretend to be completed file updates;
- no unauthorized file updates were performed.
