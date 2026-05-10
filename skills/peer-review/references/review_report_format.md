# Review Report Format Guide

## Pre-Submission Mode Report Structure

```
PRE-SUBMISSION REVIEW
=====================
Manuscript: [exact title]
Target journal: [journal and article type]
Review date: [date]

---

SUMMARY PARAGRAPH
[3-5 sentences. Start with what works. State the central contribution,
then your overall assessment of submission readiness.]

---

SUBMISSION READINESS ASSESSMENT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Overall recommendation:
  [ ] Ready to submit — minor issues only
  [ ] Revise before submission — significant issues a reviewer will flag
  [ ] Major revision required — not ready in current form
  [ ] Not ready — fatal issue(s) must be resolved first

FATAL issues — must resolve before any submission:
  [Criterion ID | Issue | Location in manuscript]
  (Leave blank if none)

MAJOR issues — likely cause rejection or major revision request:
  1. [Issue description. Section/figure/equation reference.]
  2. [...]

MINOR issues — would improve the paper:
  1. [Issue description. Location reference.]
  2. [...]

---

STRENGTHS
━━━━━━━━━
[Minimum 3. Be specific — cite sections, figures, passages.
"Methods are well-described" is not specific.
"Section 2.3 describes the matched-filter normalization with
enough detail for reproduction" is specific.]

---

DETAILED FINDINGS BY CRITERION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

CRITERION 1 — Scientific Question and Novelty
Tier: [Excellent / Good / Fair / Poor / Fatal]
[Findings]

CRITERION 2 — Methods and Scientific Soundness
Tier: [Excellent / Good / Fair / Poor / Fatal]
[Findings with section/equation/figure references]

CRITERION 3 — Reproducibility and Open Science
Tier: [Excellent / Good / Fair / Poor / Fatal]
  C3.1 Data Availability section: [PASS / FAIL]
  C3.2 Datasets have persistent DOIs: [PASS / FAIL / PARTIAL]
  C3.3 DOIs well-formed (human must verify): [FLAG / PASS]
  C3.4 Code has persistent DOI: [PASS / FAIL / PARTIAL]
  C3.5 Software versions specified: [PASS / FAIL]
  C3.6 Working notebook referenced: [PASS / FAIL / N/A]
  C3.7 Supplementary datasets archived: [PASS / FAIL / N/A]
  C3.8 FAIR principles met: [PASS / PARTIAL / FAIL]
  C3.9 License restrictions justified: [PASS / FAIL / N/A]
[Narrative findings]

CRITERION 4 — Evidence-Conclusion Alignment
Tier: [Excellent / Good / Fair / Poor / Fatal]
Abstract check:
  "[sentence 1 first 5 words...]": [Section/Figure or UNSUPPORTED]
  "[sentence 2 first 5 words...]": [...]
Conclusions check: [findings]

CRITERION 5 — Presentation and Communication
Tier: [Excellent / Good / Fair / Poor / Fatal]
  C5.1 Abstract word count: [N words — PASS/FAIL]
  C5.2 Abstract structure: [PASS / FAIL]
  C5.3 Figure citation order: [PASS / FAIL]
  C5.4 Caption style: [PASS / FAIL]
  C5.5 Axis/colorbar labels: [PASS / FAIL]
  C5.6 Scale consistency: [PASS / FAIL / N/A]
  C5.7 Acronyms defined: [PASS / FAIL]
  C5.8 Section structure: [PASS / FAIL]
  C5.9 Legibility: [PASS / FAIR / FAIL]

CRITERION 6 — Literature Integration
Tier: [Excellent / Good / Fair / Poor / Fatal]
  C6.1 Geographic diversity: [PASS / PARTIAL / FAIL]
  C6.2 Reference list consistency: [PASS / FAIL]
  C6.3 Untraceable citations: [PASS / FAIL]
  C6.4 Personal communications: [PASS / FAIL]
  C6.5 Citation inflation: [PASS / FAIL]
  C6.6 Competing results: [PASS / PARTIAL / FAIL]
  C6.7 Reference formatting: [PASS / FAIL]
[Narrative + specific missing references if known]

CRITERION 7 — Impact and Broader Significance
Tier: [Excellent / Good / Fair / Poor]
[Findings]

CRITERION 8 — Ethics and Compliance
Tier: [Excellent / Good / Fair / Poor / Fatal]
  C8.1 AI use disclosed: [PASS / FAIL / N/A]
  C8.2 Data licenses: [PASS / FAIL / PARTIAL]
  C8.3 Author contributions: [PASS / FAIL]
  C8.4 Funding acknowledged: [PASS / FAIL]
  C8.5 Reviewer acknowledgments: [PASS / FAIL]
  C8.6 No duplication: [PASS / FLAG]
  C8.7 No reproduced content: [PASS / FLAG]

---

JOURNAL-SPECIFIC NOTES
━━━━━━━━━━━━━━━━━━━━━━━
[Requirements specific to the target journal]

---

ITEMS REQUIRING HUMAN VERIFICATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
- DOIs: [list each for verification]
- Specialist review: [methods outside agent scope]
- [Other items]
```

## Referee Mode Report Structure

```
SECTION 1: Summary and Overall Impression
[3-5 sentences demonstrating engagement with the work]

1. State the research question and study design
2. Summarize the main findings
3. Note primary strengths
4. Signal the general direction of your recommendation

SECTION 2: Major Issues
[Numbered. Each includes: location, problem, why it matters, suggestion]

SECTION 3: Minor Issues
[Numbered. Each includes: location, issue, suggestion]

SECTION 4: Confidential Comments to Editor
- Recommendation rationale (concise)
- Overall strengths/weaknesses assessment
- Field impact assessment
- Priority level (high/medium/low)
- Any concerns lacking direct evidence
- Request for specialist review if needed

SECTION 5: Recommendation
- Accept (rare for first submission)
- Minor Revision (small issues, no re-review needed)
- Major Revision (significant changes, re-review required)
- Reject and Resubmit (fundamental issues but potential)
- Reject (fatal flaws or doesn't meet journal standards)
```

## Writing the Summary Paragraph

The summary must demonstrate that you understood the paper. Include:
- What the paper does (research question, approach)
- What it finds (main result, with a number if possible)
- What it does well (specific strength)
- Where the main concern lies (signal the review direction)

**Example:**
> This manuscript presents a matched-filter analysis of microseismicity in the Taupō Volcanic Zone, identifying 4,200 previously undetected events over a 3-year period (2020-2023). The authors use a template-matching approach with 312 master events to reveal a previously unknown seismicity lineament beneath the Wairakei geothermal field. The catalog construction is methodologically sound, with appropriate detection thresholds and magnitude estimation. However, the interpretation connecting the lineament to a specific fault structure (Section 4.2) relies on a velocity model assumption that is not adequately tested, and the reproducibility assessment identified gaps in data archival.
