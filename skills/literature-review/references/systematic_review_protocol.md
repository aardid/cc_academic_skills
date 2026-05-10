# Systematic Review Protocol

## Overview

A systematic review follows a pre-specified protocol to minimize bias in literature selection and synthesis. This reference covers the PRISMA framework, search strategy documentation, screening procedures, and quality assessment tools.

## PRISMA 2020 Checklist (Key Items)

PRISMA (Preferred Reporting Items for Systematic Reviews and Meta-Analyses) is the standard reporting framework. The full checklist has 27 items — these are the most critical:

### Registration and Protocol
- Register the review protocol before starting (PROSPERO for health sciences, OSF for others)
- Document: research question, search strategy, eligibility criteria, data extraction plan, synthesis method

### Eligibility Criteria
Define explicitly using the PICO/PECO framework:

| Element | Description | Example |
|---|---|---|
| **P**opulation | Who/what is studied | Volcanic regions with geothermal exploitation |
| **I**ntervention/**E**xposure | What is being evaluated | Fluid injection operations |
| **C**omparison | What it's compared against | Natural background seismicity |
| **O**utcome | What is measured | Induced seismicity rate and magnitude distribution |

Additional criteria to specify:
- Study types included (observational, experimental, modeling, etc.)
- Date range
- Language restrictions (state if English-only and acknowledge limitation)
- Geographic restrictions (if any)
- Publication status (peer-reviewed only, or also preprints/grey literature?)

### Search Strategy

**Databases to search (discipline-dependent):**
- Earth sciences: Web of Science, Scopus, GeoRef, Google Scholar
- Biomedical: PubMed, MEDLINE, Embase, Cochrane Library
- Engineering: Compendex, IEEE Xplore
- Cross-disciplinary: Web of Science, Scopus, Google Scholar

**Search string documentation:**
For each database, record:
1. The exact search string used (including Boolean operators)
2. The date the search was performed
3. Any filters applied (date range, language, document type)
4. The number of results returned

**Example search string:**
```
("induced seismicity" OR "triggered seismicity" OR "injection-induced earthquake*")
AND ("geotherm*" OR "enhanced geothermal" OR "EGS")
AND ("forecast*" OR "predict*" OR "model*" OR "hazard")
```

**Supplementary search methods:**
- Forward citation tracking (who cited key papers)
- Backward citation tracking (references of included studies)
- Hand-searching key journals
- Contacting authors for unpublished data
- Searching preprint servers (ESSOAr, EarthArXiv, arXiv)

### Screening Process

**Two-stage screening:**

1. **Title/abstract screening** — apply inclusion/exclusion criteria to titles and abstracts. When in doubt, include for full-text screening.
2. **Full-text screening** — read full papers and apply criteria. Record reasons for exclusion.

**For reproducibility:**
- Use two independent screeners (in a human-led review)
- Report inter-rater agreement (Cohen's kappa)
- Resolve disagreements by discussion or third reviewer

### PRISMA Flow Diagram

Document the screening process:

```
Records identified through database searching (n = __)
  + Records from other sources (n = __)
  = Total records (n = __)

After duplicates removed (n = __)
Records screened (n = __)
  Excluded at title/abstract (n = __)

Full-text articles assessed (n = __)
  Excluded at full-text (n = __)
    Reason 1 (n = __)
    Reason 2 (n = __)
    Reason 3 (n = __)

Studies included in synthesis (n = __)
  In quantitative synthesis / meta-analysis (n = __)
```

## Quality Assessment Tools

Use discipline-appropriate tools to assess included studies:

| Study Type | Assessment Tool | Key Dimensions |
|---|---|---|
| Randomized trials | Cochrane Risk of Bias (RoB 2) | Randomization, blinding, completeness, reporting |
| Observational studies | Newcastle-Ottawa Scale | Selection, comparability, outcome |
| Diagnostic studies | QUADAS-2 | Patient selection, index test, reference standard, flow |
| Qualitative studies | CASP Checklist | Clear aims, methodology, findings |
| Modeling studies | No standard tool — assess: validation, sensitivity, assumptions | Model-specific |

For geoscience/seismology studies without standard quality tools, assess:
- Data quality and completeness
- Method appropriateness and reproducibility
- Statistical rigor
- Uncertainty quantification
- Sensitivity analysis
- Validation against independent data

## Synthesis Methods

### Narrative synthesis
- Organize by theme, not by study
- Compare and contrast findings across studies
- Assess weight of evidence (consistency, sample sizes, methodological quality)
- Acknowledge heterogeneity and potential explanations

### Quantitative synthesis (meta-analysis)
- Assess heterogeneity (I², Q statistic)
- Choose fixed-effect vs random-effects model based on heterogeneity
- Report forest plots, funnel plots
- Conduct sensitivity analyses (leave-one-out, subgroup)
- Assess publication bias (Egger's test, trim-and-fill)

## Scoping Review Differences

Scoping reviews (Arksey & O'Malley framework, refined by Levac et al.) differ from systematic reviews:

| Aspect | Systematic Review | Scoping Review |
|---|---|---|
| Question | Specific, answerable | Broad, exploratory |
| Eligibility | Strict criteria | Broader inclusion |
| Quality assessment | Required | Optional |
| Synthesis | Quantitative (meta-analysis) possible | Descriptive, mapping |
| Goal | Answer a question | Map a field |

Scoping reviews use PRISMA-ScR (Scoping Reviews extension) for reporting.
