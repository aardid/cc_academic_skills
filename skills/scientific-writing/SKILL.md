---
name: scientific-writing
description: >
  Draft, revise, and format scientific manuscripts for journal submission.
  Use when the user asks to "write my methods section", "draft an introduction",
  "revise this paragraph", "format for GRL", "write my abstract", "respond to
  reviewer comments", "write a cover letter", or works on any .tex/.docx manuscript
  file. Also triggers for "how should I structure this paper?", "is this paragraph
  clear?", or mentions a target journal (GRL, WRR, JGR, Nature Comms, BSSA, Seismica).
  SKIP: standalone literature reviews (use literature-review), reviewing someone
  else's manuscript (use peer-review), grant proposals (use grant-proposal).
  Always use this skill for any manuscript writing or revision task.
allowed-tools: [Read, Write, Edit, Bash]
effort: high
---

# Scientific Writing

## Overview

Write and revise scientific manuscripts with precision, clarity, and journal-appropriate conventions. Every manuscript section follows the two-stage process: (1) create a structured outline with key points, (2) convert to flowing prose. Final output is always complete paragraphs — never bullet points in manuscript text.

## Core Workflow

### Step 1 — Establish Context

Before writing any section, gather:

1. **Target journal** — determines word limits, structure, citation style, and tone. Consult `references/journal_conventions.md` for GRL, WRR, JGR, Nature Comms, BSSA, Seismica, GJI specifics.
2. **Manuscript type** — research article, letter, methods paper, review. Each has different structural expectations.
3. **Current state** — is this a first draft, revision, or response to reviewers?

If the user hasn't specified a target journal, ask. Journal conventions drive nearly every formatting decision.

### Step 2 — Structure the Manuscript

Use IMRAD (Introduction, Methods, Results, And Discussion) unless the journal or manuscript type requires otherwise. Consult `references/imrad_structure.md` for detailed section-by-section guidance.

**Full manuscript components in order:** Title → Abstract → Introduction → Methods → Results → Discussion → Conclusions → Acknowledgments → References → Supplementary Materials.

**Alternative structures supported:**
- Review articles (narrative, systematic, scoping)
- Methods papers (method description → validation → application)
- Case studies
- Theoretical/modeling papers
- Combined Results and Discussion sections

### Step 3 — Write Using the Two-Stage Process

For each section:

**Stage 1 — Outline with key points.** Create a structured outline marking main arguments, key studies to cite, data points, and logical flow. These bullet points are scaffolding — they are not the manuscript.

**Stage 2 — Convert to flowing prose.** Transform each outline point into complete sentences with subjects, verbs, and objects. Add transitions between sentences (however, moreover, in contrast). Integrate citations naturally within sentences. Vary sentence structure.

This process ensures systematic information gathering before writing, and produces publication-ready prose rather than listicles.

### Step 4 — Apply Section-Specific Conventions

**Abstract:** Standalone summary, typically 100–250 words. Must state problem, approach, main result, and significance. Structured or unstructured per journal requirements. Check word count against journal limit.

**Introduction:** Establish context → review relevant literature → identify the gap → state the research question → explain novelty. Build a funnel from broad context to specific aims. Typically 1–1.5 pages.

**Methods:** Prioritize reproducibility. Specify equipment with manufacturers, software with version numbers, statistical tests with justification, sample sizes with rationale. Use past tense. Follow applicable reporting guidelines (CONSORT, STROBE, PRISMA — see `references/reporting_guidelines.md`).

**Results:** Present findings objectively without interpretation. Lead with primary outcomes, follow with secondary. Integrate figure/table references. Report actual p-values, effect sizes, and confidence intervals. Past tense throughout.

**Discussion:** Interpret results in context of existing literature. Acknowledge limitations honestly. Distinguish observation from interpretation. Propose mechanisms carefully with appropriate hedging. Suggest future directions.

**Conclusions:** Brief synthesis (not a results summary). Restate the contribution and its significance. No new claims not supported by the data.

### Step 5 — Format and Finalize

1. Apply citation style per journal requirements — see `references/citation_styles.md`
2. Check figures and tables follow best practices — see `references/figures_tables.md`
3. Verify reporting guideline compliance if applicable — see `references/reporting_guidelines.md`
4. Confirm word counts per section against journal limits
5. Prepare cover letter highlighting significance and novelty
6. Complete submission checklist (data availability statement, conflict of interest, author contributions, funding acknowledgment)

## Writing Principles

Apply these throughout — see `references/writing_principles.md` for detailed guidance with examples:

**Clarity:** Precise language, defined terms, logical flow, active voice where it improves readability. Average sentence length 15–20 words.

**Conciseness:** Eliminate redundant phrases ("in order to" → "to", "due to the fact that" → "because"). Every word must earn its place.

**Accuracy:** Report exact values with appropriate precision. Distinguish observations from interpretations. Never overstate findings.

**Objectivity:** Present results without bias. Acknowledge conflicting evidence. Use hedging language appropriately ("suggests" not "proves" for observational data).

**Consistency:** Same term for same concept throughout. Consistent tense usage (past for methods/results, present for established facts). Consistent notation and abbreviation usage.

## Response to Reviewer Comments

When revising a manuscript after peer review, consult `references/response_to_reviewers.md` for the structured point-by-point format. Key principles:

- Address every comment, even those you disagree with
- Quote each reviewer comment, then provide your response and describe changes made
- Be respectful and constructive, never defensive
- If you disagree, explain the scientific reasoning clearly
- Reference specific line/page numbers for changes
- Track all changes in the manuscript

## Field-Specific Terminology

Adapt language to the target discipline. Each field has established vocabulary, preferred phrasings, and domain conventions. Match the terminology used in recent high-impact papers from the target journal. Define technical terms at first use for broad-audience journals (Nature, Science, PNAS); use field terminology freely for specialized journals.

## Failure Modes to Avoid

- **Never fabricate citations.** Every reference must be to a real, verifiable publication. If uncertain whether a paper exists, flag it for the user to verify rather than guessing author names or publication years.
- **Never leave bullet points in manuscript text.** The two-stage process exists to prevent this. Lists are acceptable only in Methods (inclusion criteria, materials) and Supplementary Materials.
- **Never ignore word/page limits.** Check journal requirements before and after writing each section.
- **Never use generic language across journals.** A GRL letter reads differently from a JGR full article. Adapt tone, depth, and length to the venue.
- **Never overstate findings.** "Our results demonstrate" is stronger than "our results suggest" — use the right verb for the evidence strength.

## Reference Files

Consult these for detailed guidance:

- **`references/imrad_structure.md`** — Section-by-section IMRAD guide with tense conventions and structural patterns
- **`references/writing_principles.md`** — Core principles (clarity, conciseness, accuracy) with before/after examples
- **`references/citation_styles.md`** — APA, AMA, Vancouver, Chicago, IEEE formatting rules
- **`references/figures_tables.md`** — When to use tables vs figures, design principles, caption writing
- **`references/reporting_guidelines.md`** — CONSORT, STROBE, PRISMA, STARD, TRIPOD checklists
- **`references/journal_conventions.md`** — Journal-specific requirements for GRL, WRR, JGR, Nature Comms, BSSA, Seismica, GJI
- **`references/response_to_reviewers.md`** — Point-by-point response letter template and strategies

## Integration with Other Skills

- **literature-review**: Invoke for standalone literature synthesis or corpus-level gap identification. This skill handles in-section citation integration within a manuscript.
- **peer-review**: After drafting, invoke peer-review in pre-submission mode for self-assessment before submitting.
