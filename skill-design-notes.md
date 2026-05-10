# Skill Design Notes: Academic Workflow Suite

Research synthesis for designing Claude Code skills across six academic domains. Based on reading 12+ SKILL.md files (Anthropic official, plugin-dev, user-authored), official documentation at code.claude.com, the Agent Skills open standard (agentskills.io), Anthropic engineering blog posts, and the user's existing skills in `.claude/commands/`.

---

## 1. How Skills Work

### Mechanics in one paragraph

A skill is a directory containing a `SKILL.md` file with YAML frontmatter and Markdown instructions, plus optional `scripts/`, `references/`, and `assets/` subdirectories. Claude loads skill **metadata** (name + description, ~100 tokens) into context at session start to decide when to invoke a skill. When triggered — either automatically by Claude matching the description, or manually via `/skill-name` — the full SKILL.md body enters the conversation as a single message and persists for the session. Bundled resources are read on-demand. After compaction, each invoked skill retains its first 5,000 tokens, with a combined budget of 25,000 tokens across all invoked skills (most-recent-first priority).

### Key parameters

| Parameter | Value | Source |
|---|---|---|
| Description + `when_to_use` cap | 1,536 characters | Claude Code docs |
| Total description budget | ~1% of context window, fallback 8,000 chars | Claude Code docs |
| SKILL.md body target | < 500 lines / < 5,000 tokens | Open standard + best practices |
| Post-compaction per-skill budget | 5,000 tokens | Claude Code docs |
| Post-compaction total budget | 25,000 tokens | Claude Code docs |

### Where skills live (priority order)

1. **Enterprise** — managed settings (org-wide override)
2. **Personal** — `~/.claude/skills/<name>/SKILL.md` (all projects)
3. **Project** — `.claude/skills/<name>/SKILL.md` (this repo only)
4. **Plugin** — `<plugin>/skills/<name>/SKILL.md` (namespaced, no conflicts)

Legacy: `.claude/commands/<name>.md` files still work and create `/name` commands. If a skill and command share the same name, the skill takes precedence.

### Progressive disclosure (three levels)

```
Level 1: Metadata (always loaded)     ~100 tokens    name + description
Level 2: SKILL.md body (on trigger)   < 5,000 tokens core instructions
Level 3: Bundled resources (on demand) unlimited      references/, scripts/, assets/
```

The key insight from the skill-creator: "scripts can be executed without loading into context" — a Python script in `scripts/` costs zero tokens until Claude decides to read it, and can run without reading at all if the invocation path is specified.

### Composition with CLAUDE.md

| Goes in CLAUDE.md | Goes in a skill |
|---|---|
| Build commands, test commands | Multi-step procedures |
| Code conventions, style rules | Domain workflows |
| Repo-specific facts (paths, APIs) | Reference material (rubrics, templates) |
| "Always do X" rules | "When doing Y, follow these steps" |
| Things needed every session | Things needed for specific tasks |

CLAUDE.md is loaded every session and survives `/compact`. Skills load on-demand and cost nothing when unused. Rule of thumb from the docs: "Create a skill when you keep pasting the same instructions, checklist, or multi-step procedure into chat, or when a section of CLAUDE.md has grown into a procedure rather than a fact."

Skills with `context: fork` run in a subagent that also receives CLAUDE.md — so project-level facts are available to forked skills.

### Dynamic context injection

The `!`command`` syntax runs shell commands at invocation time and injects the output:

```markdown
## Current git state
!`git diff --stat`
```

Multi-line commands use ` ```! ` fenced blocks. Useful for skills that need current-state context (e.g., injecting a manuscript's word count or a git diff). Disabled by `"disableSkillShellExecution": true` in settings.

### Annotated example: math-olympiad

This skill demonstrates nearly every advanced pattern:

```yaml
---
name: math-olympiad
description:
  "Solve competition math problems (IMO, Putnam, USAMO, AIME) with adversarial
  verification... Activates when asked to 'solve this IMO problem', 'prove this
  olympiad inequality'... Uses pure reasoning (no tools)... Outputs calibrated
  confidence — will say 'no confident solution' rather than bluff."
version: 0.1.0
---
```

**What it does right:**
- Description states what it does AND lists trigger phrases AND specifies anti-patterns ("no tools")
- Body is organized as a numbered workflow (8 steps) with clear decision points
- Heavy reference delegation: 4 files in `references/` for prompts, patterns, model defaults
- Scripts for LaTeX compilation — deterministic tasks extracted to `scripts/`
- Explicit failure mode: calibrated abstention ("no confident solution" rather than bluff)
- Model-tier defaults table: adapts behavior based on which model is running

**What it does that's relevant to academic skills:**
- The adversarial verification pattern (solver → fresh-context verifier) maps directly to pre-submission review → external reviewer simulation
- The presentation pass (correctness established first, then clarity) maps to the scientific writing two-stage process

---

## 2. Description-Writing Checklist

### The triggering problem

Claude has a documented tendency to **undertrigger** — to not use skills when they'd be useful. The skill-creator explicitly instructs: "make the skill descriptions a little bit 'pushy'." Simple one-step queries ("read this PDF") may not trigger even with a perfect description match, because Claude can handle them directly. Multi-step, specialized queries trigger reliably.

### Reverse-engineered patterns from production descriptions

| Skill | Description pattern | Technique |
|---|---|---|
| **claude-api** | "Build, debug, and optimize Claude API / Anthropic SDK apps... TRIGGER when: code imports `anthropic`... SKIP: file imports `openai`..." | Explicit TRIGGER/SKIP conditions with file-extension hooks |
| **frontend-design** | "Create distinctive, production-grade frontend interfaces... Use this skill when the user asks to build web components, pages, or applications." | Broad action verb + specific artifact types |
| **math-olympiad** | "Solve competition math problems (IMO, Putnam, USAMO, AIME)... Activates when asked to 'solve this IMO problem', 'prove this olympiad inequality'..." | Explicit trigger phrases in quotes + keyword list |
| **skill-development** | "This skill should be used when the user wants to 'create a skill', 'add a skill to plugin', 'write a new skill'..." | Third-person + quoted trigger phrases |
| **pre-submission-reviewer** | "Pre-submission peer reviewer for geoscience manuscripts... Also triggers for requests like 'is this ready for GRL?'... Always use this skill when reviewing any geoscience or seismology manuscript, even if the request seems simple." | Pushy closer overriding the "simple query" undertrigger |
| **peer-review** | "Comprehensive peer review skill for evaluating scientific manuscripts. Systematic section-by-section assessment using structured criteria..." | Lead with capability, follow with method summary |

### The false-positive / false-negative problem

**False positives** (skill fires when it shouldn't): Handled via SKIP conditions, `paths` frontmatter (glob patterns limiting activation to specific file types), and narrow trigger phrases. The claude-api skill is the gold standard: `SKIP: file imports openai/other-provider SDK, filename like *-openai.py`.

**False negatives** (skill fails to fire when it should): Handled via pushy descriptions ("Always use this skill when..."), inclusive trigger phrases (listing casual phrasings like "is this ready for GRL?"), and the `when_to_use` field for additional trigger context.

### Checklist for academic skill descriptions

1. **Lead with the action verb + domain** — "Draft scientific manuscripts...", "Review manuscripts before submission...", "Design course assessments..."
2. **List 4-6 trigger phrases in quotes** — Include both formal ("conduct a literature review") and casual ("what papers should I cite?", "find me references on X") phrasings
3. **Include file/context hooks** — "when working with .tex files", "when the user mentions a journal name (GRL, WRR, Nature Comms)"
4. **Add a SKIP/exclusion line** — "Do NOT use for: editing code, fixing bugs, non-academic writing tasks"
5. **End with a pushy closer** — "Always use this skill when the user is working on a scientific manuscript, even if the request seems simple or narrow"
6. **Stay under 1,536 chars total** (description + when_to_use combined)
7. **Write in third person** — "This skill should be used when..." not "Use this skill when..."
8. **Include the output format** — "Produces a structured reviewer report with..." helps Claude match the skill to the user's expected deliverable

### Worked academic examples

**Example 1: Grant proposal skill**
```yaml
description: >
  Draft, structure, and refine grant proposals for NZ funding schemes
  (Marsden Fast-Start, MBIE Endeavour, Rutherford Discovery) and
  international grants. Use when the user asks to "write a grant
  proposal", "draft my Marsden application", "structure my research
  plan", "write an impact narrative", or mentions budget justification,
  theory of change, or Vision Mātauranga. Also triggers for "review my
  grant draft" or "is this competitive for Marsden?". SKIP: journal
  manuscript writing, thesis chapters, course materials.
```
(487 chars — well under the 1,536 cap)

**Example 2: Literature review skill**
```yaml
description: >
  Build structured literature reviews from PDF collections: thematic
  synthesis, evidence tables, gap identification, and citation mapping.
  Use when the user asks to "review the literature on X", "synthesize
  these papers", "build an evidence table", "identify research gaps",
  "what does the literature say about X", or provides a collection of
  PDFs for analysis. Also triggers for systematic review protocols,
  PRISMA flow diagrams, and scoping review frameworks. SKIP: writing
  manuscript sections (use scientific-writing), peer-reviewing a single
  paper (use peer-review).
```
(537 chars)

**Example 3: Course development skill**
```yaml
description: >
  Design university courses, lectures, and assessments aligned with
  learning outcomes. Use when the user asks to "design a lecture on X",
  "create assessment rubrics", "align assessments with learning
  outcomes", "build a course outline", or mentions constructive
  alignment, Bloom's taxonomy, or generative AI pedagogy. Also triggers
  for "plan my ENCN404 lecture" or "how should I assess this learning
  outcome?". SKIP: writing research papers, grant proposals, thesis
  supervision tasks.
```
(479 chars)

---

## 3. Domain Analysis

### 3.1 Scientific Writing

**Recurring sub-tasks:**
- Structuring a paper (IMRaD or alternative)
- Drafting individual sections (abstract, introduction, methods, results, discussion)
- Formatting citations in journal-specific styles
- Creating/captioning figures and tables
- Adapting to target-journal conventions (GRL word limits, WRR format, Nature Comms accessibility style)
- Responding to reviewer comments (point-by-point response letters)
- Writing cover letters for submission

**Where scripts pay off vs prose guidance:**
- **Scripts**: Word count checker against journal limits, citation format validator, figure resolution checker, IMRAD section completeness checker
- **Prose guidance**: Section-specific writing strategies, tense conventions, hedging calibration, journal-specific tone adaptation

**Templates/checklists worth bundling:**
- `references/journal_conventions.md` — GRL (≤12 publication units, ≤150-word abstract), WRR, Nature Comms, JGR formatting specs
- `references/response_to_reviewers_template.md` — point-by-point response format with "We agree/We respectfully disagree" structure
- `references/cover_letter_template.md`
- `references/imrad_structure.md` (already exists)
- `references/writing_principles.md` (already exists — 825 lines, good as reference material)
- `references/citation_styles.md` (already exists)

**Failure modes to guard against:**
- Producing bullet points instead of flowing prose (the user's existing skill already addresses this aggressively)
- Overstating results ("we prove" when the data only "suggest")
- Generic writing that doesn't match target-journal voice (GRL vs Nature vs WRR have different conventions)
- Hallucinating citations — skill should explicitly instruct "never fabricate a reference"
- Ignoring word/page limits for the target journal
- Response-to-reviewers that are defensive rather than constructive

### 3.2 Literature Review

**Recurring sub-tasks:**
- Corpus assembly from PDFs, DOIs, or search queries
- Reading and extracting key findings from individual papers
- Thematic synthesis across a corpus
- Building evidence tables (study, method, sample, key finding, limitations)
- Identifying research gaps
- Creating citation maps / conceptual frameworks
- Writing narrative or systematic review sections
- PRISMA flow diagram for systematic reviews

**Where scripts pay off vs prose guidance:**
- **Scripts**: PDF text extraction, BibTeX/RIS parsing, evidence table generation from structured extractions, PRISMA flow diagram generation
- **Prose guidance**: Thematic synthesis strategy, gap identification heuristics, how to handle contradictory findings, balancing geographic/methodological diversity in citations

**Templates/checklists worth bundling:**
- `references/evidence_table_template.md` — columns: Author/Year, Study Design, Sample, Key Finding, Limitations, Relevance
- `references/systematic_review_protocol.md` — PRISMA checklist, search strategy documentation, inclusion/exclusion criteria framework
- `references/gap_identification_framework.md` — methodological gaps, geographic gaps, temporal gaps, population gaps

**Failure modes to guard against:**
- Hallucinating papers that don't exist — most critical failure mode; skill must instruct "verify every citation exists before including it"
- Over-reliance on a single database or geographic region (the pre-submission-reviewer already flags this)
- Confusing a narrative review with a systematic review (different rigor standards)
- Evidence tables that extract selectively (cherry-picking supportive findings)
- Missing seminal/foundational papers in favor of only recent work

### 3.3 Peer Review

**Recurring sub-tasks:**
- Pre-review assessment (expertise match, conflict of interest)
- First-read overall impression
- Section-by-section critical analysis
- Bias detection (selection, confounding, analysis bias)
- Structured report writing (summary, major issues, minor issues, recommendation)
- Reviewer tone calibration (constructive, specific, depersonalized)

**Where scripts pay off vs prose guidance:**
- **Scripts**: Reference cross-check (in-text vs reference list consistency), word count verification, figure citation order checker
- **Prose guidance**: The bulk of this domain is judgment — rubrics, tone calibration, how to distinguish major from minor issues, how to phrase difficult feedback constructively

**Templates/checklists worth bundling:**
- Already well-served by the existing `peer-review.md` (670 lines) and `pre-paper-submission-reviewer.md` (396 lines)
- The scoring rubric (9 criteria × 5 tiers) from the existing peer-review skill
- The 8-criterion geoscience rubric from the pre-submission-reviewer

**Failure modes to guard against:**
- Reviews that are too harsh or personal (the existing skill handles tone well)
- Missing internal data inconsistencies (numbers in text vs tables)
- Requesting impractical additional experiments
- Language gatekeeping (flagging non-native English style rather than meaning-obscuring errors)
- Producing a review that could be submitted to a journal as if written by a human reviewer (ethical boundary — the pre-submission skill explicitly forbids this)

### 3.4 Course Development

**Recurring sub-tasks:**
- Course/paper outline design (learning outcomes, weekly topics, assessment schedule)
- Individual lecture design (learning objectives, content sequencing, activities)
- Assessment design aligned with learning outcomes (constructive alignment, Bloom's taxonomy)
- Rubric creation for assignments and exams
- Generative AI pedagogy — designing assessments that work with/around AI tools (ENCN404 context)
- Lab/tutorial design
- Course evaluation and improvement

**Where scripts pay off vs prose guidance:**
- **Scripts**: Bloom's taxonomy verb checker (verify assessment questions target the right cognitive level), learning outcome alignment matrix generator
- **Prose guidance**: Constructive alignment principles, assessment design strategies, how to design AI-resistant/AI-enhanced assessments, lecture sequencing heuristics

**Templates/checklists worth bundling:**
- `references/blooms_taxonomy.md` — verb lists for each cognitive level, example assessment questions
- `references/constructive_alignment.md` — framework for aligning outcomes → activities → assessments
- `references/ai_pedagogy.md` — strategies for integrating or accounting for generative AI in assessments
- `references/assessment_rubric_template.md` — generic rubric framework with criteria/levels structure
- `references/uc_course_template.md` — University of Canterbury course outline structure

**Failure modes to guard against:**
- Assessments that don't actually test the stated learning outcomes (misalignment)
- Bloom's level mismatch (claiming "analyze" but asking for "remember")
- Over-reliance on traditional assessment formats that AI can trivially complete
- Generic course design that ignores discipline-specific pedagogical norms
- Ignoring NZ-specific requirements (NZQA alignment, UC policies, Treaty of Waitangi/Te Tiriti considerations)

### 3.5 Grant Proposal Development

**Recurring sub-tasks:**
- Section structuring (varies by scheme — Marsden Fast-Start has different sections than MBIE Endeavour)
- Research plan writing (aims, methodology, timeline, budget)
- Impact narrative / pathway to impact / theory of change
- Vision Mātauranga statements (Marsden requirement)
- Budget justification
- Team capability statements / track record summaries
- Significance / innovation framing
- Risk register and mitigation strategies

**Where scripts pay off vs prose guidance:**
- **Scripts**: Budget calculator, timeline/Gantt chart generator, word count checker against scheme limits
- **Prose guidance**: The core of grant writing is persuasive scientific argument — how to frame significance, how to structure a theory of change, how to write impact narratives that are concrete not aspirational, NZ-specific funding landscape constraints

**Templates/checklists worth bundling:**
- `references/marsden_fast_start.md` — section structure, page limits, assessment criteria, panel expectations, Vision Mātauranga guidance
- `references/mbie_endeavour.md` — section structure, excellence/impact/team criteria, pathway to impact framework, budget categories
- `references/grant_writing_principles.md` — theory of change framing, significance escalation, risk-mitigation strategies
- `references/budget_template.md` — NZ grant budget categories (personnel, equipment, travel, subcontracting, overheads)

**Failure modes to guard against:**
- Vague impact narratives ("will benefit society" without specifying how)
- Methodology that's too ambitious for the budget/timeline (especially Marsden Fast-Start 3-year constraint)
- Missing Vision Mātauranga when required, or treating it as a checkbox rather than genuine engagement
- Budget that doesn't match the methodology described
- Failing to differentiate from prior/existing work (the "so what?" problem)
- Overpromising deliverables relative to funding level

### 3.6 MSc/PhD Student Guidance

**Recurring sub-tasks:**
- Thesis structure planning (chapter outline, scope definition)
- Milestone planning and timeline setting (confirmation, mid-review, submission deadlines)
- Supervisor meeting preparation (agenda, progress summary, blockers, next steps)
- Research question refinement
- Reading group facilitation (paper selection, discussion framing)
- Writing feedback and revision guidance
- Progress monitoring and early warning signs
- Career development advice structure

**Where scripts pay off vs prose guidance:**
- **Scripts**: Milestone timeline calculator (from start date to target submission), progress tracker template generator
- **Prose guidance**: Nearly everything in this domain is conversational guidance — how to frame feedback, how to help a student narrow scope, how to identify when a student is stuck vs exploring productively

**Templates/checklists worth bundling:**
- `references/thesis_structure.md` — MSc vs PhD chapter structures, common organizational patterns by discipline
- `references/milestone_timeline.md` — UC-specific milestones (confirmation seminar timing, mid-review, final examination), typical MSc (1-2 year) and PhD (3-4 year) timelines
- `references/meeting_prep_template.md` — agenda format: progress since last meeting, current blockers, questions for supervisor, plan for next period
- `references/writing_feedback_rubric.md` — structured feedback categories for thesis chapters (argument, evidence, writing quality, contribution)

**Failure modes to guard against:**
- Giving definitive advice where supervisor judgment is needed (the skill should frame suggestions as "consider discussing with your supervisor" for consequential decisions)
- Scope that's too broad for an MSc or too narrow for a PhD
- Timeline that doesn't account for ethics approval, data collection delays, or publication cycles
- Generic thesis advice that ignores discipline-specific norms (a geoscience thesis looks different from a humanities thesis)
- Overstepping the supervisor-student relationship boundary

---

## 4. Granularity Recommendation

### Arguments for one fat skill (~6,000+ lines)

- Fewer descriptions competing for the 8,000-char budget
- No wrong-skill-triggering risk on overlapping queries ("review my draft" — peer review or pre-submission check?)
- Simpler mental model: one skill to rule them all
- Shared reference material (writing_principles applies to papers, grants, and thesis chapters)

### Arguments for ~6 narrow skills

- The 500-line SKILL.md limit makes a combined skill physically impossible without extreme delegation to references — and at that point, the SKILL.md becomes a router, not a skill
- Distinct trigger surfaces: "write my methods section" has zero overlap with "plan my ENCN404 lecture"
- Different tool needs: peer review benefits from `WebSearch` to check literature coverage; course development doesn't
- Post-compaction budget: if a user invokes 3 skills in a session, they share 25,000 tokens — 3 focused skills at ~2,000 tokens each survive better than 1 bloated skill at 5,000 tokens that gets truncated
- The math-olympiad and frontend-design skills prove that deep, narrow skills work: they're among the most effective skills in the collection precisely because they commit to one domain
- Evaluation-driven development is easier with narrow skills: you can test "does this trigger on grant-related queries?" independently

### Arguments against a hierarchy with shared sub-skills

- The best-practices docs explicitly warn: "Avoid deeply nested references. Keep references one level deep from SKILL.md." Skills that reference other skills' reference files create fragile dependencies.
- There's no built-in "sub-skill" mechanism. You'd have to use `user-invocable: false` background skills, which still consume the description budget.

### Recommendation: 6 narrow skills + 1 shared reference directory

**Six skills**, each with its own `SKILL.md` and `references/` directory. Shared reference material (writing_principles, citation_styles) lives in a common location and is symlinked or referenced by path from each skill that needs it. Alternatively, use a `user-invocable: false` background skill for writing-principles that auto-triggers whenever any of the writing-adjacent skills are active.

### Proposed skill list

| Skill name | One-line description | Invocation |
|---|---|---|
| `scientific-writing` | Draft and revise scientific manuscripts (IMRaD, journal-specific formatting, response to reviewers) | Auto + `/scientific-writing` |
| `literature-review` | Build structured literature reviews: thematic synthesis, evidence tables, gap identification, PRISMA protocols | Auto + `/literature-review` |
| `peer-review` | Review scientific manuscripts with structured rubrics, bias detection, and calibrated recommendations | Auto + `/peer-review` |
| `course-development` | Design courses, lectures, and assessments with constructive alignment and AI pedagogy | Auto + `/course-development` |
| `grant-proposal` | Draft and refine grant proposals for Marsden, MBIE Endeavour, and international funding schemes | Auto + `/grant-proposal` |
| `student-guidance` | MSc/PhD supervision support: thesis structure, milestone planning, meeting prep, feedback frameworks | Auto + `/student-guidance` |

The existing `pre-paper-submission-reviewer` should merge into `peer-review` as a mode/flag (same rubric structure, different output format and scope constraints). The existing `writing_principles` should become `scientific-writing/references/writing_principles.md`.

### Overlap management

Three skill pairs have potential trigger overlap:

1. **scientific-writing ↔ peer-review**: "review my draft" could fire either. Resolution: the descriptions must distinguish "writing/revising my own paper" from "evaluating someone else's manuscript." The pre-submission-reviewer's "is this ready for GRL?" pattern belongs in peer-review with a mode flag.

2. **scientific-writing ↔ literature-review**: "write my introduction with citations" touches both. Resolution: scientific-writing handles in-section citation integration; literature-review handles standalone corpus synthesis. The description SKIP lines should make this explicit.

3. **peer-review ↔ student-guidance**: "give feedback on this thesis chapter" could fire either. Resolution: peer-review is for journal manuscripts; student-guidance is for thesis drafts. Descriptions should specify the artifact type.

---

## 5. Template SKILL.md for Academic Skills

```yaml
---
name: skill-name-here
description: >
  [1-2 sentences: what it does]. Use when the user asks to "[trigger phrase 1]",
  "[trigger phrase 2]", "[trigger phrase 3]", "[trigger phrase 4]", or mentions
  [domain keywords]. Also triggers for "[casual phrasing 1]" or "[casual phrasing 2]".
  SKIP: [what this skill does NOT handle — name the adjacent skills instead].
  Always use this skill when [pushy closer], even if the request seems narrow.
allowed-tools: [Read, Write, Edit, Bash]
---

# [Skill Title]

## Overview

[2-3 sentences: what this skill enables, who it's for, and the core workflow.
Write in imperative form. No second person.]

## When This Skill Applies

[Restate trigger conditions from the description in more detail. Include
specific artifact types, file types, and workflow stages.]

## Core Workflow

### Step 1 — [Gather Inputs / Assess Context]

[What information to collect before starting. What questions to ask the user
if inputs are missing.]

### Step 2 — [Primary Action]

[The main procedure. Keep instructions lean — explain WHY, not just WHAT.
Reference bundled resources for detailed guidance.]

### Step 3 — [Quality Check / Validation]

[How to verify the output meets standards. Checklists, rubrics, or validation
scripts to run.]

### Step 4 — [Deliver Output]

[Output format, where to save, what to present to the user.]

## Domain-Specific Guidance

[Key knowledge that Claude doesn't have from training — field conventions,
institutional requirements, common pitfalls specific to this domain.]

## Failure Modes to Avoid

- [Explicit anti-pattern 1 with explanation of WHY it's wrong]
- [Explicit anti-pattern 2]
- [Explicit anti-pattern 3]

## Reference Files

Consult these for detailed guidance:

- **`references/[topic].md`** — [what it contains and WHEN to read it]
- **`references/[topic].md`** — [what it contains and WHEN to read it]

## Integration with Other Skills

- **[adjacent-skill-name]**: [how they relate, when to defer to it]
- **[adjacent-skill-name]**: [how they relate]
```

### Template notes

- Target 1,500-2,000 words for the body, or ~200-350 lines
- Move all reference material (rubrics, templates, checklists >20 lines) to `references/`
- Explain WHY behind every instruction — "today's LLMs are smart" (from the skill-creator); they follow reasoned instructions better than rigid MUSTs
- Include at least one explicit failure mode section — the most effective skills (math-olympiad, pre-submission-reviewer) all have these
- The `allowed-tools` frontmatter pre-authorizes tool use without permission prompts — use judiciously

---

## 6. Open Questions

### Questions requiring your input before drafting

1. **Skill location**: Personal (`~/.claude/skills/`) or project-specific (`.claude/skills/` in a repo)? Personal means they work everywhere; project means they're version-controlled and shareable. Your existing skills are in `.claude/commands/` (the legacy location) — migration needed either way.

2. **Pre-submission vs peer review**: Should "review my own paper before I submit" and "review this manuscript as a referee" be the same skill with a mode parameter, or two separate skills? The current setup has two separate files with significant overlap. My recommendation is one skill with a `$1` argument (`/peer-review pre-submission` vs `/peer-review referee`), but this changes the trigger surface.

3. **Geoscience specificity**: The pre-submission-reviewer is heavily calibrated to geoscience (AGU, SSA, Seismica, GJI). Should the merged peer-review skill be geoscience-specific, or should geoscience conventions live in a reference file that's loaded conditionally? The latter is more reusable but loses some of the current skill's precision.

4. **Writing principles**: The existing `writing_principles.md` is 825 lines of reference material. It should clearly be a `references/` file, not a standalone skill. But it's currently listed as a separate skill in your session. Should it remain user-invocable as `/writing-principles` (e.g., for students to call directly), or become a background resource that other skills reference?

5. **Course-specific content**: The ENCN404 reference appears in the spec. How many courses do you want the course-development skill to know about? Should it have per-course reference files, or should course-specific context come from the user at invocation time?

6. **Student guidance scope**: Should this skill include guidance for the student themselves (how to write a thesis chapter, how to plan their week) or only for the supervisor (how to give feedback, what to discuss in meetings, how to spot a struggling student)? The audience changes the tone and content significantly.

7. **Dynamic context injection**: Several skills would benefit from `!`command`` injection — e.g., the scientific-writing skill could inject `!`wc -w manuscript.tex`` to check word count, or the grant-proposal skill could inject the current date for deadline calculations. But this requires the user to be in the right directory with the right files. Worth the fragility?

8. **Effort level**: Skills can set `effort: high` or `effort: max` in frontmatter to force deeper reasoning. Academic writing and peer review probably warrant `effort: high`. Course development and student guidance might be fine at default. Do you have a preference?

9. **Model override**: Skills can set `model: opus` to always use the strongest model. Peer review and grant writing are high-stakes tasks where this might be worth the cost. Preference?

### Unresolved from the sources

- **No cross-skill communication mechanism**: If scientific-writing needs to invoke literature-review mid-flow, there's no built-in way to chain skills. The user would need to manually invoke the second skill, or the first skill's instructions would need to say "if you need literature synthesis, ask the user to invoke `/literature-review`." This is awkward for integrated workflows like "write my introduction with proper citations."

- **Compaction risk with multiple skills**: If a user invokes all 6 skills in one session (unlikely but possible), the 25,000-token compaction budget would give each skill ~4,000 tokens — close to the per-skill 5,000-token cap. The least-recently-invoked skills could be dropped entirely. Mitigation: keep each skill lean enough that 4,000 tokens captures its core.

- **Description budget with many skills**: 6 new skills at ~500 chars each = ~3,000 chars of description budget. If the user has other skills installed (and they do — I found 75 SKILL.md files on the system), the 8,000-char budget could get tight, causing descriptions to be truncated. Mitigation: keep descriptions as short as possible while maintaining trigger precision. Use `when_to_use` only if the description alone can't fit the trigger phrases.

- **Evaluation testing**: The skill-creator recommends building eval queries before writing the skill. For academic skills, the eval queries should be drawn from real user utterances ("write my methods section for the GRL paper", "is this Marsden proposal competitive?", "what papers should I cite on induced seismicity?"). This is worth doing but requires a separate session.
