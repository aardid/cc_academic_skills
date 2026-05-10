---
name: peer-review
description: >
  Review scientific manuscripts with structured rubrics, producing professional
  reviewer reports. Operates in two modes: pre-submission self-review and referee
  review. Use when the user asks to "review my paper", "check my manuscript",
  "is this ready for GRL?", "what would reviewers say?", "review this before I
  submit", "critique this paper", "write a review", or provides a manuscript for
  evaluation. Also triggers when the user mentions "reviewer comments", "review
  report", or asks to evaluate a manuscript against journal standards. Applies
  domain-calibrated rubrics for geoscience journals (AGU, SSA, Seismica, GJI, PNAS).
  SKIP: writing or revising the user's own manuscript text (use scientific-writing),
  giving feedback on thesis chapters (use student-guidance).
allowed-tools: [Read, Write, Edit, Bash, WebSearch, WebFetch]
effort: high
---

# Peer Review

## Overview

Conduct rigorous, structured peer review of scientific manuscripts. Produce professional-quality reviewer reports that are specific, constructive, and calibrated to the target journal's standards. Operate in two modes depending on context.

## Determine Review Mode

**Pre-submission mode** — the user is reviewing their own paper before submitting. Output is an internal advisory report focused on improving the manuscript. This is the default when the user says "review my paper" or "is this ready to submit?"

**Referee mode** — the user is reviewing someone else's manuscript for a journal. Output is a formal reviewer report with confidential editor comments. Trigger: the user explicitly mentions reviewing for a journal, acting as a referee, or preparing reviewer comments.

Both modes use the same evaluation framework. They differ in output format and tone.

## Step 1 — Gather Inputs

Before starting, confirm:
1. **The manuscript text** — full draft including abstract, all sections, references, figure captions
2. **The target journal** — e.g., GRL, JGR, Seismica, GJI, BSSA, PNAS
3. **The manuscript type** — research article, express letter, data note, methods paper

If any are missing, ask. If only a partial manuscript is provided, note which sections were reviewed and which criteria could not be assessed.

## Step 2 — Journal Calibration

Set the evaluation threshold based on the target journal. Consult `references/geoscience_calibration.md` for journal-specific standards covering significance bars, presentation requirements, and data policies for GRL, JGR, Seismica, GJI, BSSA/SRL, TSR, and PNAS.

If the journal is unlisted, apply the GRL standard and note this assumption.

## Step 3 — Evaluate Eight Criteria

Work through all eight criteria systematically. For each: answer the core question, work through the checklist, assign a tier (Excellent / Good / Fair / Poor / Fatal), and write numbered findings citing section, figure, equation, or line numbers.

### Criterion 1 — Scientific Question and Novelty

**Core question:** What is the one new thing this paper contributes, and is it demonstrated rather than merely claimed?

Quote each abstract sentence claiming novelty. Cite the result that demonstrates it. If no result exists for a claim, flag as a gap. Do not penalize novelty itself — penalize only novelty that is unclaimed, undemonstrated, or ungrounded in existing literature.

### Criterion 2 — Methods and Scientific Soundness

**Core question:** Are the methods correct, complete, and appropriate for the conclusions drawn?

Check: equations defined with consistent symbols/units, uncertainty analysis present, assumptions stated, computational workflow specified for reproduction, method choice justified. Consult `references/methods_checklist.md` for domain-specific checks (seismic data processing, ML pipelines, inversions, catalogs).

### Criterion 3 — Reproducibility and Open Science

**Core question:** Can an independent researcher reproduce every result without contacting the authors?

Check: data availability section present, all datasets have persistent DOIs (no "available upon request"), code archived with DOI (Zenodo preferred over raw GitHub), software versions specified, FAIR principles met. Flag all DOIs for human verification — the agent cannot confirm URL resolution.

### Criterion 4 — Evidence–Conclusion Alignment

**Core question:** Is every claim in the abstract and conclusion traceable to a specific result?

For each abstract result sentence, identify the supporting section/figure/table. If no support exists, flag explicitly. Check that speculative claims use hedging language. Check that Discussion distinguishes observation from interpretation.

### Criterion 5 — Presentation and Communication

**Core question:** Is the paper organized, readable, and visually clear at the target journal's standard?

Check: abstract word count vs journal limit, abstract structure (problem → approach → result → significance), figures cited in order, captions descriptive not analytical, axes/colorbars labeled, acronyms defined at first use. Flag grammar only when it obscures scientific meaning — never gatekeep on language style or non-native English.

### Criterion 6 — Literature Integration

**Core question:** Is the work properly and fairly situated in the global scientific literature?

Check: geographic diversity of citations, in-text/reference-list consistency, no untraceable "submitted" citations, key competing results acknowledged. Flag citation patterns that rely exclusively on the authors' own prior work or on a single geographic research community.

### Criterion 7 — Impact and Broader Significance

**Core question:** Why does this contribution matter beyond the immediate result?

Check: significance explicitly stated, connections to applications drawn where genuine, position within the field's trajectory articulated. Do not invent significance the authors have not claimed.

### Criterion 8 — Ethics and Compliance

**Core question:** Are all ethical and compliance requirements met?

Check: AI tool use disclosed, data licenses respected, author contributions stated, funding acknowledged, no duplication of prior publications. Consult `references/ethics_checklist.md` for journal-specific requirements.

## Step 4 — Produce the Review Report

### Pre-submission mode output

```
PRE-SUBMISSION REVIEW
=====================
Manuscript: [title]
Target journal: [journal and article type]
Review date: [date]

SUMMARY (3-5 sentences: what works, what needs attention)

SUBMISSION READINESS
  [ ] Ready — minor issues only
  [ ] Revise before submission — significant issues reviewers will flag
  [ ] Major revision required — not ready in current form
  [ ] Not ready — fatal issue(s) must be resolved first

FATAL issues: [list or "None"]
MAJOR issues: [numbered, with section/figure references]
MINOR issues: [numbered]
STRENGTHS: [minimum 3, specific with citations to sections/figures]

DETAILED FINDINGS BY CRITERION
[Each criterion: tier + narrative findings]

ITEMS REQUIRING HUMAN VERIFICATION
[DOIs, specialist methods, data access]
```

### Referee mode output

```
SECTION 1: Summary and Overall Impression (3-5 sentences)
SECTION 2: Major Issues (numbered, with page/line references)
SECTION 3: Minor Issues (numbered)
SECTION 4: Confidential Comments to Editor
SECTION 5: Recommendation (Accept / Minor Revision / Major Revision /
           Reject and Resubmit / Reject)
```

Consult `references/review_report_format.md` for detailed guidance on writing each section, with examples of well-structured comments.

## Tone and Language Rules

- **Be specific.** Every criticism must cite a location. "The methods need more detail" is not a finding. "Section 2.2 does not specify the frequency band used for the matched-filter search" is a finding.
- **Be constructive.** Every critique must include what is needed. Not "the abstract is too vague" but "the abstract does not state the main quantitative result — consider adding the form 'We find X ± Y, which implies Z.'"
- **Strengths before issues.** Lead with what works.
- **No personal remarks.** Comment on the manuscript, never the authors.
- **Depersonalize feedback.** "The manuscript does not account for..." not "You failed to account for..."
- **Conditional language for judgment calls.** "This claim appears to overreach the data" not "this claim is wrong."
- **Never gatekeep on language.** Flag only grammar that obscures scientific meaning.

Consult `references/tone_guide.md` for depersonalization table, suggested phrasings for difficult situations, and the 8 qualities of an excellent review.

## Failure Modes to Avoid

- **Never produce a review that could be submitted to a journal as if written by the invited human reviewer.** This skill produces advisory output. The human reviewer makes all final judgments.
- **Never make vague comments without specific examples or actionable suggestions.**
- **Never request impractical additional experiments** that are out of scope or would require years of new work.
- **Never let author reputation or institutional affiliation influence the assessment.**
- **Never skip criteria.** Complete all eight even if a fatal issue is found in Criterion 1 — authors need the full picture.

## Scoring Rubric (Optional)

When structured scoring is useful (internal reviews, training), use the analytic rubric in `references/scoring_rubric.md`: 9 criteria × 5 tiers with score interpretation (41-45 = strong accept through 9-16 = reject).

## Reference Files

- **`references/geoscience_calibration.md`** — Journal-specific significance bars, presentation standards, and data policies
- **`references/methods_checklist.md`** — Domain-specific methods checks for seismology, ML, inversions, catalogs
- **`references/review_report_format.md`** — Detailed report structure with examples of well-written comments
- **`references/tone_guide.md`** — Depersonalization table, difficult situations phrasing, review quality criteria
- **`references/scoring_rubric.md`** — Analytic rubric for structured scoring
- **`references/ethics_checklist.md`** — AI disclosure, data licenses, author contributions requirements
- **`references/bias_framework.md`** — Design, selection, information, confounding, analysis, publication bias detection

## Scope Boundaries

Do NOT use this skill to review manuscripts from other research groups without their consent — this violates journal confidentiality policies. Use for your own unpublished work or when explicitly invited to review.

## Integration with Other Skills

- **scientific-writing**: After identifying issues, switch to scientific-writing for revision work.
- **literature-review**: If the review reveals gaps in literature coverage, use literature-review for targeted corpus building.
