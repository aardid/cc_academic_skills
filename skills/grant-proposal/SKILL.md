---
name: grant-proposal
description: >
  Draft and refine grant proposals for NZ funding schemes (Marsden Fast-Start,
  MBIE Endeavour, Rutherford Discovery) and international grants. Use when the
  user asks to "write a grant proposal", "draft my Marsden application", "structure
  my research plan", "write an impact narrative", "write a budget justification",
  "draft my significance statement", or mentions theory of change, Vision Mātauranga,
  pathway to impact, or any NZ funding body (RSNZ, MBIE, HRC). Also triggers for
  "review my grant draft", "is this competitive for Marsden?", "help with my
  Endeavour proposal", or requests about framing research significance.
  SKIP: writing journal manuscripts (use scientific-writing), literature synthesis
  for a review paper (use literature-review).
allowed-tools: [Read, Write, Edit, Bash, WebSearch, WebFetch]
effort: high
---

# Grant Proposal Development

## Overview

Develop competitive grant proposals by combining rigorous research planning with persuasive scientific argument. A proposal must answer three questions: Why does this matter? How will you do it? Why are you the right team? Every section serves one of these three functions.

## Step 1 — Identify Scheme and Constraints

Before drafting, establish the funding context. Consult `references/marsden_fast_start.md` or `references/mbie_endeavour.md` for scheme-specific details.

| Constraint | Why it matters |
|---|---|
| Scheme and round | Determines section structure, page limits, assessment criteria |
| Budget ceiling | Shapes scope — don't propose $2M of work on a $300K Fast-Start |
| Duration | Determines how many objectives are realistic |
| Assessment criteria | Your proposal is scored on these — weight your writing accordingly |
| Panel composition | Influences how much domain context to provide |
| Eligibility rules | PI career stage, institution, co-PI rules |

**Marsden Fast-Start** — 3 years, ~$300K. Single PI (within 10 years of PhD). Panel-assessed on scientific merit and investigator potential. Consult `references/marsden_fast_start.md`.

**MBIE Endeavour Fund** — up to 5 years, $0.5-10M. Team-based. Assessed on excellence, impact, and team. Requires pathway to impact and stakeholder engagement. Consult `references/mbie_endeavour.md`.

**Rutherford Discovery Fellowship** — 5 years, ~$800K. Individual researcher. Assessed on track record, research vision, and leadership potential.

For international schemes not covered in reference files, ask the user for the assessment criteria and page limits, then apply the general principles below.

## Step 2 — Frame the Significance

The significance framing is the single most important element. It answers: "Why should anyone care about this research?"

### The significance escalation

Build significance in three layers:

1. **Knowledge gap** — what we don't know (necessary but not sufficient)
2. **Why the gap matters** — what can't be done, decided, or predicted because of this gap
3. **What changes if the gap is filled** — concrete outcomes for science, society, policy, industry, or communities

Most weak proposals stop at layer 1. Competitive proposals reach layer 3 with specific, credible claims.

**Example (weak):** "The mechanisms controlling induced seismicity are poorly understood."

**Example (strong):** "The mechanisms controlling induced seismicity are poorly understood, which means regulators cannot set evidence-based injection limits for geothermal operations. This project will develop physics-based forecasting models that translate directly into operational decision tools, enabling the NZ geothermal industry to manage seismic risk quantitatively rather than reactively."

### Differentiation from prior work

Explicitly state what is new. Not "this hasn't been done before" (which is usually false) but "prior work has done X but not Y because Z, and Y is essential because W." Position the proposal in the landscape, not in a vacuum.

## Step 3 — Structure the Proposal

### Research plan architecture

A well-structured research plan follows this pattern:

1. **Aims/Objectives** — 2-4 specific, measurable aims that collectively address the significance gap. Each aim should be independently publishable.

2. **Research approach** — for each aim:
   - What will be done (methodology)
   - Why this approach (justification, alternatives considered)
   - What will constitute success (deliverables, milestones)
   - Key risks and mitigation strategies

3. **Timeline** — Gantt chart or milestone table showing the sequencing and dependencies. Include student recruitment, data collection, analysis, and publication timelines.

4. **Expected outcomes** — concrete deliverables: publications, datasets, tools, methods, trained researchers.

### Theory of change (for impact-focused schemes like MBIE)

Map the causal chain from research activities to ultimate impact:

```
Research activities → Outputs (papers, data, tools) →
Short-term outcomes (knowledge, capability) →
Medium-term outcomes (uptake, policy change, industry practice) →
Long-term impact (societal, economic, environmental benefit)
```

Be specific about each link. "Stakeholder engagement" without naming stakeholders and engagement mechanisms is not a pathway to impact.

See `references/grant_writing_principles.md` for the full theory-of-change framework.

## Step 4 — Write Scheme-Specific Components

### Vision Mātauranga (Marsden requirement)

Vision Mātauranga (VM) is the RSNZ policy for "unlocking the innovation potential of Māori knowledge, resources and people." It is not optional or a checkbox — panels can tell the difference.

**Genuine VM engagement includes:**
- Research questions that intersect with Māori interests, knowledge systems, or communities
- Methodological approaches informed by mātauranga Māori
- Benefits to Māori communities, researchers, or students
- Partnerships with iwi, hapū, or Māori researchers
- If the research has no VM dimension, say so honestly — a forced VM statement is worse than acknowledging it doesn't apply

**Do NOT fabricate VM connections.** If the research is in pure mathematics or fundamental physics with no Māori dimension, state this clearly rather than inserting superficial references to "Māori communities may benefit."

### Budget justification

Every budget line must be justified by the methodology:
- **Personnel** — who, what fraction of time, why they're needed (link to specific aims)
- **Equipment** — what, why existing equipment is insufficient, competitive quotes if >$50K
- **Travel** — where, why, how it connects to research activities (fieldwork, collaborator visits, conferences)
- **Subcontracting** — what specialist services, why they can't be done in-house
- **Other direct costs** — consumables, computing, publication charges

The budget tells a story: it should be consistent with the methodology. If Aim 2 involves 6 months of fieldwork in the Southern Alps, the budget should reflect travel, field equipment, and possibly a field assistant.

### Track record / team capability

For team grants (MBIE Endeavour):
- Focus on outputs relevant to this proposal, not a complete CV
- Show a trajectory: early career → building capability → ready for this project
- Highlight complementarity: why this team, not just these individuals
- Include non-academic impact where relevant (policy advice, industry engagement, media)

## Step 5 — Review Against Assessment Criteria

Before finalizing, check the proposal against the scheme's assessment criteria. For each criterion, ask: "If I were a panelist scoring this section, would I give it a 5/7 or above?"

**Common assessment criteria and what panels actually look for:**

| Criterion | What panels look for | Common failures |
|---|---|---|
| Significance | Layer 3 significance (see Step 2) | Stopping at "this is poorly understood" |
| Innovation | Genuine methodological or conceptual novelty | Claiming novelty without positioning against prior work |
| Methodology | Feasibility, rigor, contingency planning | Methodology that doesn't match the budget or timeline |
| Team | Right people for this project | Generic CVs not tailored to the proposal |
| Impact | Credible pathway, named stakeholders | Vague "will benefit society" claims |
| Budget | Consistent with methodology, reasonable | Unexplained costs, budget/methodology mismatch |

## Failure Modes to Avoid

- **Vague impact narratives.** "This will benefit society" without specifying how, for whom, and through what mechanism. Name the stakeholders, the benefit, and the pathway.
- **Scope mismatch.** Proposing 5 years of work on a 3-year grant, or $1M of methodology on a $300K budget. The panel knows the constraints — overscoping signals poor planning.
- **Forced Vision Mātauranga.** Panels recognize superficial VM statements. Either engage genuinely or state honestly that the research has no VM dimension.
- **Missing risk register.** Every methodology section should acknowledge what could go wrong and how it would be addressed. "Everything will work as planned" is not credible.
- **Citation-free significance.** Claims about the state of knowledge without references. This undermines credibility even in space-constrained proposals.
- **Generic framing.** A significance section that could apply to any project in the field rather than this specific one.

## Reference Files

- **`references/marsden_fast_start.md`** — Marsden Fund Fast-Start section structure, page limits, assessment criteria, panel expectations, VM guidance
- **`references/mbie_endeavour.md`** — MBIE Endeavour Fund section structure, excellence/impact/team criteria, pathway-to-impact framework
- **`references/grant_writing_principles.md`** — Theory of change framework, significance escalation, risk-mitigation strategies, general grant writing best practices

## Integration with Other Skills

- **literature-review**: Use to build the evidence base for the significance section and to identify the gap the proposal addresses.
- **scientific-writing**: The writing principles (clarity, conciseness, precision) apply equally to grant proposals. But grant writing is more persuasive — you're making an argument for funding, not just reporting results.
- **student-guidance**: Most NZ grants fund graduate students. The milestone planning and thesis structure from student-guidance inform the proposal's student development plan.
