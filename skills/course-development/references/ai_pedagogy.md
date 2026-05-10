# Generative AI Pedagogy

## Overview

Generative AI (ChatGPT, Claude, Gemini, GitHub Copilot) has fundamentally changed what assessments can and cannot measure. This reference provides strategies for designing assessments that remain valid in an AI-augmented world, and for productively integrating AI into learning.

## The Core Principle

**If AI can complete an assessment perfectly without understanding, the assessment is measuring the wrong thing.**

This doesn't mean AI is bad — it means the assessment was already testing a skill (e.g., text generation, formula application) that was never the real learning outcome. AI is a forcing function for better assessment design.

## AI-Resistant Assessment Strategies

These approaches make it difficult or impossible for AI to substitute for genuine student learning:

### 1. Oral Assessments

- **Viva voce** — student presents and defends their work in person
- **Oral exams** — examiner asks follow-up questions requiring real-time reasoning
- **Presentation + Q&A** — student presents, audience (including assessor) asks probing questions

**Why it works:** AI cannot attend an oral exam. The student must demonstrate live understanding.

**Limitations:** Time-intensive, can be anxiety-inducing, may disadvantage some students (anxiety, language barriers). Mitigate with clear expectations, practice opportunities, and a supportive format.

### 2. Process-Based Assessment

- Assess **drafts, revisions, and reflections**, not just the final product
- Require students to document their process (lab notebooks, design journals, version-controlled code)
- Assess the **quality of revision** — can the student improve based on feedback?

**Why it works:** AI can generate a final product but can't fake a genuine revision process informed by feedback. The learning happens in the iteration, not the output.

### 3. Local/Personal Data

- Assessments using data collected by the student in the field or lab
- Problems requiring local knowledge (campus geology, local seismic network, regional datasets)
- Personalized datasets (each student gets different data or parameters)

**Why it works:** AI doesn't have access to the student's specific data. The student must actually do the analysis.

### 4. In-Class Supervised Assessments

- Traditional exams remain AI-resistant when devices are not permitted
- In-class problem-solving with access to notes but not AI
- Live coding exercises on supervised computers

**Why it works:** Controlled environment prevents AI access.

**Limitations:** Tests performance under time pressure, which may not reflect real-world competence. Consider open-book formats that test reasoning rather than recall.

### 5. Authentic Tasks with Physical Components

- Fieldwork reports based on observations made in person
- Lab experiments requiring hands-on work
- Equipment operation and data collection
- Physical model construction

**Why it works:** AI can't collect rock samples, run a seismometer, or operate lab equipment.

## AI-Integrated Assessment Strategies

These approaches make AI a tool that enhances learning rather than bypassing it:

### 1. AI Audit Tasks

Give students AI-generated output and ask them to:
- Identify errors, hallucinations, or unsupported claims
- Improve the output with their domain knowledge
- Compare AI output against a known correct answer and explain discrepancies
- Rate the quality and explain their rating

**Learning outcome tested:** Critical evaluation (Bloom's Level 5)

### 2. AI as First Draft

- Students use AI to generate a first draft, then substantially revise it
- Assessment evaluates the revision: what did the student add, change, correct?
- Requires a reflection component: "What did AI get wrong? What did you add?"

**Learning outcome tested:** Analysis and synthesis (Bloom's Levels 4-6)

### 3. AI Comparison Tasks

- Students solve a problem themselves AND with AI assistance
- They compare the approaches: where does AI do better? Where does the student?
- Assessment evaluates the comparison analysis, not just the answer

**Learning outcome tested:** Evaluation and metacognition (Bloom's Level 5)

### 4. AI as Research Tool

- Students use AI for literature search, brainstorming, or code generation
- They must cite AI use (tool, prompt, date) like any other source
- Assessment evaluates judgment: did they use AI appropriately? Did they verify outputs?

**Learning outcome tested:** Application with judgment (Bloom's Level 3-5)

## Assessment Design Decision Tree

```
Can AI complete this task well?
├── No → Traditional assessment is fine
└── Yes → Is the task testing what really matters?
    ├── No → Redesign the task to test higher-order skills
    └── Yes → Choose a strategy:
        ├── Make it AI-resistant (oral, supervised, local data)
        ├── Make it AI-integrated (AI audit, comparison, first-draft-then-revise)
        └── Add a process component (drafts, revision, reflection)
```

## Policy Template

Include in your course outline:

```
AI Use Policy for [Course Code]

This course [permits / restricts / encourages] the use of generative
AI tools under the following conditions:

[OPTION A — Permitted with disclosure]
You may use AI tools (ChatGPT, Claude, etc.) for [specific tasks:
brainstorming, code debugging, literature search]. When you use AI,
you must:
1. Disclose the tool, prompt, and date in your submission
2. Critically evaluate and verify all AI-generated content
3. Demonstrate your own understanding in [specific ways]

[OPTION B — Restricted]
AI tools may NOT be used for [specific assessments]. These assessments
test your ability to [specific skill]. Using AI for these tasks
constitutes academic misconduct under UC regulations.

[OPTION C — Integrated]
Some assessments in this course explicitly require AI use. You will
be assessed on your ability to use AI as a tool, evaluate its output,
and apply your domain knowledge to improve it.
```

## Common Mistakes

1. **Banning AI without redesigning assessments** — if the assessment is trivially AI-completable, banning AI just creates an enforcement problem
2. **Assuming AI can do everything** — AI still struggles with: novel data analysis, physical reasoning, multi-step mathematical proofs, and domain-specific judgment. Don't over-correct.
3. **Ignoring AI entirely** — students will use AI regardless. Better to teach them to use it well and assess what matters.
4. **Making AI the content** — "learn about AI" is not the same as "learn with AI." AI literacy is a means, not an end (unless you're teaching an AI course).
5. **One-size-fits-all policy** — different assessments warrant different AI policies within the same course. An in-class exam can ban AI while a literature review can permit it.

## Evolving Landscape

AI capabilities are changing rapidly. Assessment strategies should be reviewed annually. What AI couldn't do in 2023 (complex data analysis, nuanced scientific writing) it may handle by 2026. Design for principles (test understanding, not output) rather than specific AI limitations.
