# Claude Code Academic Skills

A suite of six [Claude Code skills](https://docs.anthropic.com/en/docs/claude-code/skills) for academic workflows. Each skill gives Claude domain-specific procedures and reference material so it can assist with research, teaching, and supervision tasks at a professional level.

Built with a geoscience / seismology focus and New Zealand university context, but most content is broadly applicable across STEM disciplines.

## Skills

| Skill | What it does | References |
|---|---|---|
| **[scientific-writing](skills/scientific-writing/)** | Draft, revise, and format journal manuscripts (IMRAD, abstracts, cover letters, response to reviewers) | 7 files: IMRAD structure, citation styles, journal conventions (GRL, WRR, JGR, BSSA, Seismica, GJI, Nature Comms), figures/tables, reporting guidelines, writing principles, response-to-reviewers template |
| **[peer-review](skills/peer-review/)** | Structured manuscript review in two modes: pre-submission self-review and formal referee report | 7 files: scoring rubric, review report templates, tone guide, geoscience calibration, methods checklists, ethics checklist, bias framework |
| **[literature-review](skills/literature-review/)** | Build literature reviews: corpus synthesis, evidence tables, gap identification, systematic review protocols | 3 files: PRISMA/systematic review protocol, evidence table templates, gap identification framework |
| **[course-development](skills/course-development/)** | Design courses, lectures, and assessments using constructive alignment and Bloom's taxonomy | 4 files: Bloom's taxonomy, constructive alignment, AI pedagogy strategies, assessment rubric templates |
| **[grant-proposal](skills/grant-proposal/)** | Draft grant proposals for NZ schemes (Marsden Fast-Start, MBIE Endeavour, Rutherford Discovery) and international grants | 3 files: Marsden Fast-Start guide, MBIE Endeavour guide, grant writing principles (significance escalation, theory of change, panel psychology) |
| **[student-guidance](skills/student-guidance/)** | Support MSc/PhD supervision: thesis planning, milestones, meeting prep, writing feedback, troubleshooting | 3 files: thesis structure (traditional and paper-based), milestone planning (UC-specific), meeting preparation templates |

## Installation

Copy the skills into your Claude Code personal skills directory:

```bash
# Clone the repo
git clone https://github.com/aardid/cc_academic_skills.git

# Copy all skills to your personal skills directory
# macOS / Linux
cp -r cc_academic_skills/skills/* ~/.claude/skills/

# Windows (PowerShell)
Copy-Item -Recurse cc_academic_skills\skills\* $env:USERPROFILE\.claude\skills\
```

Restart Claude Code (or start a new session) for the skills to be discovered.

### Verify installation

In a Claude Code session, the skills should trigger automatically when you ask relevant questions. You can also check they're loaded:

```
> "Draft my methods section for GRL"          # triggers scientific-writing
> "Review my paper before I submit"           # triggers peer-review
> "Synthesize the literature on induced seismicity"  # triggers literature-review
> "Design a rubric for my ENCN404 assignment" # triggers course-development
> "Help me draft my Marsden application"      # triggers grant-proposal
> "Plan milestones for my MSc student"        # triggers student-guidance
```

## How skills work

Each skill follows Claude Code's [progressive disclosure](https://docs.anthropic.com/en/docs/claude-code/skills) architecture:

1. **YAML frontmatter** (~100 tokens) is always loaded into context. It contains the skill name, description, and trigger conditions. Claude uses this to decide whether to activate the skill.
2. **SKILL.md body** (<500 lines) is loaded when the skill triggers. It contains the step-by-step procedure Claude follows.
3. **references/** (unlimited size) are loaded on demand when the procedure references them. These contain domain knowledge, templates, rubrics, and checklists.

This means the skills consume minimal context until they're actually needed.

### Skill boundaries

The skills are designed not to overlap. Each skill's description includes explicit SKIP conditions that redirect to the correct skill:

- Writing a manuscript section &rarr; `scientific-writing`
- Reviewing a manuscript &rarr; `peer-review`
- Synthesizing a body of literature &rarr; `literature-review`
- Designing a course or assessment &rarr; `course-development`
- Writing a grant application &rarr; `grant-proposal`
- Supervising a graduate student &rarr; `student-guidance`

## Repository structure

```
skills/
├── scientific-writing/
│   ├── SKILL.md
│   └── references/
│       ├── imrad_structure.md
│       ├── citation_styles.md
│       ├── figures_tables.md
│       ├── journal_conventions.md
│       ├── reporting_guidelines.md
│       ├── response_to_reviewers.md
│       └── writing_principles.md
├── peer-review/
│   ├── SKILL.md
│   └── references/
│       ├── scoring_rubric.md
│       ├── review_report_format.md
│       ├── tone_guide.md
│       ├── geoscience_calibration.md
│       ├── methods_checklist.md
│       ├── ethics_checklist.md
│       └── bias_framework.md
├── literature-review/
│   ├── SKILL.md
│   └── references/
│       ├── systematic_review_protocol.md
│       ├── evidence_table_template.md
│       └── gap_identification.md
├── course-development/
│   ├── SKILL.md
│   └── references/
│       ├── blooms_taxonomy.md
│       ├── constructive_alignment.md
│       ├── ai_pedagogy.md
│       └── assessment_rubrics.md
├── grant-proposal/
│   ├── SKILL.md
│   └── references/
│       ├── marsden_fast_start.md
│       ├── mbie_endeavour.md
│       └── grant_writing_principles.md
└── student-guidance/
    ├── SKILL.md
    └── references/
        ├── thesis_structure.md
        ├── milestone_planning.md
        └── meeting_prep.md

skill-design-notes.md    # Research document on skill architecture and design decisions
```

## Customisation

### Adapting to your discipline

The skills are built with geoscience defaults (journal conventions, methods checklists, field-specific calibration). To adapt for another discipline:

- **scientific-writing**: Edit `references/journal_conventions.md` to add your target journals
- **peer-review**: Edit `references/geoscience_calibration.md` and `references/methods_checklist.md` for your domain's norms
- **grant-proposal**: Edit or add scheme-specific guides in `references/` (the current ones cover NZ Marsden and MBIE Endeavour)
- **student-guidance**: Edit `references/milestone_planning.md` for your university's milestone requirements

### Adjusting trigger behaviour

Each skill's `description` field in the YAML frontmatter controls when Claude activates it. Edit the trigger phrases and SKIP conditions to match your workflow. The description should be "slightly pushy" -- Claude tends to undertrigger rather than overtrigger.

## Design document

[`skill-design-notes.md`](skill-design-notes.md) contains the research synthesis that informed these skills: how Claude Code's skill system works under the hood, the description-writing checklist, domain analysis across all six academic workflows, and the architectural decisions behind the suite design.

## License

MIT
