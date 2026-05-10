---
name: literature-review
description: >
  Build structured literature reviews: thematic synthesis, evidence tables,
  gap identification, and citation mapping from PDF collections or search
  queries. Use when the user asks to "review the literature on X", "synthesize
  these papers", "build an evidence table", "identify research gaps", "what
  does the literature say about X", "find papers on X", "summarize this corpus",
  or provides PDFs for analysis. Also triggers for systematic review protocols,
  PRISMA flow diagrams, scoping review frameworks, or "what should I cite for X?".
  SKIP: writing manuscript sections with integrated citations (use scientific-writing),
  reviewing a single manuscript (use peer-review), finding papers for a grant
  proposal (use grant-proposal for that context).
allowed-tools: [Read, Write, Edit, Bash, WebSearch, WebFetch]
effort: high
---

# Literature Review

## Overview

Build structured literature reviews from corpus analysis through thematic synthesis to written output. Support narrative reviews, systematic reviews, and scoping reviews with appropriate rigor for each. Every cited paper must be verifiable — never fabricate references.

## Step 1 — Define Review Scope

Establish the review parameters before searching:

1. **Review type:**
   - **Narrative review** — selective, argument-driven synthesis of a topic. Appropriate for introductions, discussion sections, and standalone review articles where comprehensive coverage is less important than interpretive depth.
   - **Systematic review** — exhaustive, protocol-driven search with explicit inclusion/exclusion criteria. Follows PRISMA guidelines. Required when the goal is to answer a specific research question with minimal bias.
   - **Scoping review** — maps the breadth of literature on a topic, identifies gaps and key concepts. Less restrictive inclusion criteria than systematic. Appropriate for emerging fields or pre-study landscape assessment.

2. **Research question** — state the specific question the review addresses. For systematic reviews, use the PICO/PECO framework (Population, Intervention/Exposure, Comparison, Outcome).

3. **Scope boundaries** — time period, geographic scope, languages, study types to include/exclude, disciplines.

If the user hasn't specified a review type, default to narrative review unless they mention "systematic", "PRISMA", "protocol", or "scoping."

## Step 2 — Build the Corpus

### For narrative and scoping reviews

1. Start with seed papers the user provides (PDFs, DOIs, or titles)
2. Extract references from seed papers to identify the citation network
3. Search for additional papers using key terms from the research question
4. Prioritize recent literature (last 5-10 years for active fields) alongside foundational/seminal papers
5. Check geographic diversity — ensure coverage beyond a single research community

### For systematic reviews

1. Develop a search strategy with Boolean operators across multiple databases
2. Document the exact search strings used
3. Apply inclusion/exclusion criteria to screen results
4. Record the screening process for the PRISMA flow diagram — see `references/systematic_review_protocol.md`
5. Assess quality of included studies using appropriate tools (Cochrane RoB, GRADE, Newcastle-Ottawa Scale)

### Citation verification rule

**Never fabricate a reference.** Every paper cited must be one that:
- The user provided directly (PDF or DOI), OR
- Was found via WebSearch with a verifiable source, OR
- Is a well-known foundational paper in the field that can be verified

If uncertain whether a paper exists, flag it: "This reference should be verified — I am not confident it exists as cited." Better to flag than to hallucinate.

## Step 3 — Extract and Organize

### Evidence table construction

For each paper in the corpus, extract into a structured table:

| Column | Content |
|---|---|
| Author, Year | First author et al., publication year |
| Study Design | RCT, cohort, case-control, modeling, field study, etc. |
| Sample/Data | Population, dataset, study area, sample size |
| Methods | Key analytical approach |
| Key Finding | Primary result with quantitative detail |
| Limitations | As reported by authors + your assessment |
| Relevance | How this paper relates to the review question |

See `references/evidence_table_template.md` for a complete template with variants for different disciplines.

### Thematic coding

After building the evidence table, identify recurring themes across the corpus:

1. Read through the key findings column and group papers that address similar sub-questions
2. Name each theme with a descriptive label
3. Note which papers contribute to each theme and whether their findings agree, disagree, or address different aspects
4. Identify papers that span multiple themes (bridging papers)

This thematic structure becomes the outline for the written review.

## Step 4 — Identify Gaps

Systematically look for gaps across five dimensions — see `references/gap_identification.md` for detailed framework:

1. **Methodological gaps** — methods not yet applied to this question, or methods that need validation
2. **Geographic/contextual gaps** — regions, populations, or settings not studied
3. **Temporal gaps** — time periods not covered, or lack of longitudinal data
4. **Scale gaps** — scales (spatial, temporal, organizational) not examined
5. **Integration gaps** — fields or datasets that haven't been combined but should be

Gap identification is the most valuable output of a literature review — it directly motivates new research and strengthens grant proposals.

## Step 5 — Synthesize and Write

### Structure the review

Organize by themes identified in Step 3, not by paper. A literature review that reads "Smith (2020) found X. Jones (2021) found Y. Lee (2022) found Z." is a bibliography, not a synthesis.

**Synthesis structure:**
1. Open with the overarching question and why it matters
2. For each theme: state the theme, present the evidence across studies, note agreements and contradictions, assess the weight of evidence
3. Identify gaps and unresolved questions
4. Close with a synthesis statement connecting back to the research question

### Writing conventions

- Write in full paragraphs, never bullet points in the final review text
- Integrate citations within sentences, not as lists
- Use present tense for established knowledge ("Seismicity rates increase with..."), past tense for specific study findings ("Smith et al. (2020) found that...")
- Compare and contrast across studies rather than summarizing sequentially
- Acknowledge contradictory findings rather than ignoring them
- Be explicit about the weight of evidence ("Three large-scale studies consistently show X, while one smaller study reports Y")

## Output Formats

Depending on what the user needs:

- **Evidence table** — structured table as above, delivered as Markdown or CSV
- **Thematic synthesis** — written review paragraphs organized by theme
- **Gap analysis** — structured list of gaps with supporting rationale
- **PRISMA flow diagram** — text description of the flow for the user to render (enrollment → screening → eligibility → inclusion)
- **Annotated bibliography** — per-paper summaries with relevance assessment
- **Full review section** — ready to insert into a manuscript introduction or standalone review paper

## Failure Modes to Avoid

- **Never hallucinate papers.** This is the cardinal sin. Flag uncertainty rather than guessing.
- **Never summarize papers sequentially** ("Smith found X, Jones found Y") instead of synthesizing thematically.
- **Never ignore contradictory evidence.** A good review presents the tension, not just the consensus.
- **Never over-rely on a single database or geographic community.** Check for Asian, South American, and European contributions alongside North American work.
- **Never confuse review types.** A narrative review should not claim systematic rigor, and a systematic review must follow PRISMA.
- **Never cherry-pick findings** that support a preferred narrative while ignoring contradicting evidence.

## Reference Files

- **`references/systematic_review_protocol.md`** — PRISMA checklist, search strategy documentation, inclusion/exclusion criteria framework, quality assessment tools
- **`references/evidence_table_template.md`** — Evidence table format with variants for different study types and disciplines
- **`references/gap_identification.md`** — Five-dimension gap identification framework with worked examples

## Integration with Other Skills

- **scientific-writing**: After completing the review, use scientific-writing to polish the prose for a specific manuscript section or standalone review article.
- **grant-proposal**: Literature reviews feed directly into significance and innovation sections of grant proposals.
- **peer-review**: When a review reveals that a manuscript has gaps in literature coverage, flag specific missing references.
