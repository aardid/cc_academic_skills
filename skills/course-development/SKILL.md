---
name: course-development
description: >
  Design university courses, lectures, and assessments aligned with learning
  outcomes using constructive alignment. Use when the user asks to "design a
  lecture", "create an assessment", "write learning outcomes", "build a course
  outline", "create a rubric", "align assessments with outcomes", or mentions
  Bloom's taxonomy, constructive alignment, or course design. Also triggers for
  "plan my ENCN404 lecture", "how should I assess this?", "design an exam question",
  "create a marking rubric", or any request about AI pedagogy in university courses.
  SKIP: writing research papers (use scientific-writing), reviewing manuscripts
  (use peer-review), thesis supervision tasks (use student-guidance).
allowed-tools: [Read, Write, Edit, Bash]
---

# Course Development

## Overview

Design courses, lectures, and assessments grounded in constructive alignment: learning outcomes drive teaching activities, which drive assessment tasks, which verify outcomes. Every assessment item traces back to a specific outcome at the appropriate cognitive level.

## Step 1 — Define Learning Outcomes

Learning outcomes describe what students will be able to do after completing the course/lecture/module. Write outcomes using Bloom's taxonomy verbs that target the appropriate cognitive level — see `references/blooms_taxonomy.md` for the complete verb taxonomy.

**Format:** "On successful completion, students will be able to [verb] [object] [context/conditions]."

**Cognitive levels (ascending):**

| Level | Category | Example verbs | Example outcome |
|---|---|---|---|
| 1 | Remember | define, list, recall | Define the three types of plate boundary |
| 2 | Understand | explain, describe, classify | Explain how subduction zone geometry controls seismicity |
| 3 | Apply | calculate, use, implement | Calculate seismic moment from fault parameters |
| 4 | Analyze | compare, differentiate, examine | Compare P-wave and S-wave propagation in layered media |
| 5 | Evaluate | assess, critique, justify | Evaluate the suitability of different site response methods for a given scenario |
| 6 | Create | design, construct, develop | Design a seismic monitoring network for a volcanic system |

**Common mistakes:**
- Outcomes that are too vague ("understand earthquake hazard" — understand how?)
- Outcomes using unmeasurable verbs ("appreciate", "be aware of", "gain familiarity with")
- Too many outcomes (target 4-8 per course, 2-4 per lecture)
- All outcomes at the same Bloom's level (a course should span at least 3 levels)

## Step 2 — Design the Content Sequence

Organize topics to build knowledge progressively. Foundational concepts first, applied/analytical topics later.

**Lecture design framework:**

1. **Opening (5 min)** — connect to prior knowledge, state the learning objective for this session, motivate with a question or real-world scenario
2. **Core content (30-35 min)** — present material in 10-15 min segments with active learning breaks (think-pair-share, concept questions, worked examples)
3. **Application (10-15 min)** — students apply concepts to a problem, case study, or dataset
4. **Synthesis (5 min)** — summarize key takeaways, preview next lecture, connect back to the opening question

**Course-level sequencing:**
- Map topics to weeks with a progression from lower to higher Bloom's levels
- Identify prerequisite relationships between topics
- Space assessments to provide regular feedback without overloading
- Build in flexibility for topics that consistently need more time

## Step 3 — Design Assessments

### Constructive alignment check

For each assessment item, verify the alignment chain:

```
Learning Outcome → Teaching Activity → Assessment Task → Marking Criteria
```

See `references/constructive_alignment.md` for the full alignment matrix template and worked examples.

### Assessment types and when to use them

| Assessment type | Best for Bloom's levels | Strengths | Limitations |
|---|---|---|---|
| Multiple choice | 1-3 (Remember-Apply) | Efficient grading, broad coverage | Hard to assess higher-order thinking |
| Short answer | 2-4 (Understand-Analyze) | Tests explanation, some depth | Harder to grade consistently |
| Problem sets | 3-5 (Apply-Evaluate) | Tests application, shows working | Time-intensive to mark |
| Essays/reports | 4-6 (Analyze-Create) | Tests synthesis and argument | Subjective, AI-vulnerable |
| Presentations | 4-6 (Analyze-Create) | Tests communication, harder to outsource | Time-intensive, anxiety-inducing |
| Lab/fieldwork | 3-5 (Apply-Evaluate) | Authentic tasks, practical skills | Resource-intensive |
| Portfolios | 4-6 (Analyze-Create) | Shows growth over time | Large marking load |
| Oral exams/viva | 4-6 (Analyze-Create) | Authentic understanding check, AI-proof | Time-intensive, stressful |

### Designing in the age of generative AI

See `references/ai_pedagogy.md` for detailed strategies. Core principles:

**AI-resistant assessment strategies:**
- Oral assessments and viva voce examinations
- In-class assessments with supervised conditions
- Process-based assessment (drafts → revisions → reflection, not just final product)
- Assessments requiring local/personal/proprietary data
- Live problem-solving demonstrations

**AI-integrated assessment strategies:**
- Students use AI as a tool, then critically evaluate and improve the output
- Compare AI-generated solutions with student solutions — assess the student's ability to identify errors
- "AI audit" tasks: give students AI output and ask them to find flaws
- Reflective tasks: document how AI was used and what judgment the student applied

**Assessment integrity principles:**
- Design assessments where the learning happens through the doing, not just in the final product
- If AI can do the task perfectly, the task is assessing the wrong thing
- Assess what matters: judgment, synthesis, application to novel contexts, communication
- Be transparent with students about AI policies

## Step 4 — Create Rubrics

### Rubric structure

For each assessment, create a rubric with:

1. **Criteria** — the dimensions being assessed (each traces to a learning outcome)
2. **Levels** — typically 4-5 performance levels (Excellent / Good / Satisfactory / Developing / Inadequate)
3. **Descriptors** — specific, observable descriptions of what performance looks like at each level
4. **Weights** — how much each criterion contributes to the total grade

See `references/assessment_rubrics.md` for rubric templates.

**Good descriptors are:**
- Observable and measurable (not "good understanding" but "correctly identifies all three mechanisms and explains one in detail")
- Differentiated across levels (each level describes distinct, non-overlapping performance)
- Aligned with the learning outcome's cognitive level

**Bad descriptors:**
- "Excellent work" / "Good work" / "Satisfactory work" (these describe grades, not performance)
- Identical descriptors with different quantity words ("most" → "some" → "few")
- Requirements that don't relate to the learning outcome

## Step 5 — Review and Iterate

After designing a course component, check:

1. **Alignment audit:** Can every assessment item be traced back to a specific learning outcome? Are there outcomes with no corresponding assessment?
2. **Bloom's coverage:** Does the assessment mix span at least 3 cognitive levels? Are higher-level outcomes assessed with appropriate methods?
3. **Workload check:** Is the total student workload realistic? (NZ convention: 10 hours per point = 150 hours for a 15-point paper)
4. **AI vulnerability check:** Would a student using AI without understanding still pass? If yes, redesign.
5. **Equity check:** Are all students equally able to access and complete the assessments? Consider accessibility, technology access, and diverse backgrounds.

## Failure Modes to Avoid

- **Outcome-assessment misalignment:** Testing "remember" when the outcome says "evaluate." The most common course design error.
- **Assessment monoculture:** All assessments are the same type (e.g., all written reports). Mix modalities.
- **Ignoring AI:** Assessments designed before 2022 that are trivially completable by ChatGPT without understanding. Redesign rather than police.
- **Vague rubrics:** "Shows understanding" without specifying what understanding looks like. Leads to inconsistent grading.
- **Overloaded courses:** Too many outcomes, too many assessments, unrealistic workload expectations.

## Reference Files

- **`references/blooms_taxonomy.md`** — Complete verb taxonomy for all 6 cognitive levels with example outcomes for STEM/engineering
- **`references/constructive_alignment.md`** — Alignment matrix template, worked examples, Biggs' framework
- **`references/ai_pedagogy.md`** — Strategies for AI-resistant and AI-integrated assessment, policy templates, case studies
- **`references/assessment_rubrics.md`** — Rubric templates for reports, presentations, problem sets, and lab work

## Integration with Other Skills

- **scientific-writing**: For designing writing-intensive assessments, the scientific-writing skill's principles apply to student writing instruction.
- **student-guidance**: Course design informs thesis supervision — learning outcomes and rubrics transfer to thesis chapter assessment.
