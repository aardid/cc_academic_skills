# Bias Detection Framework

## Purpose

Systematically evaluate a manuscript for potential biases that could affect the validity and reliability of its findings. Each bias type has specific indicators and questions to guide assessment.

## Design Bias

**Definition:** The study design artificially confirms or rejects the hypothesis through inappropriate outcome measures or comparators.

**Check:**
- Is the study design appropriate for the research question?
- Are outcome measures valid and relevant?
- Are comparators appropriate and well-justified?
- Could the design inherently favor a particular outcome?

**Example:** Using a highly sensitive detection method for the treatment group but a less sensitive one for the control.

## Selection Bias

**Definition:** The study population is unrepresentative of the target population.

**Types:**
- **Sampling bias** — non-random or convenience sampling
- **Spectrum bias** — study population doesn't represent the full range of the condition
- **Volunteer bias** — participants who volunteer differ from those who don't
- **Survivorship bias** — only successful cases are included

**Check:**
- How were participants/samples selected?
- Are inclusion/exclusion criteria clearly defined and justified?
- Is the sample representative of the population the conclusions are applied to?
- Are there systematic differences between groups being compared?

## Information Bias

**Definition:** Errors in data collection that distort findings.

**Types:**
- **Misclassification bias** — errors in applying classification schemes
- **Observer bias** — subjective distortions favoring the hypothesis
- **Recall/reporting bias** — memory or perception artifacts in self-reported data
- **Measurement bias** — inconsistent or inaccurate measurement tools

**Check:**
- Were measurements objective or subjective?
- Were observers blinded to group assignment?
- Were measurement tools validated?
- Could measurement timing affect results?

## Confounding Bias

**Definition:** Extraneous factors distort the exposure-outcome relationship.

**Types:**
- **Confounding by indication** — treatment prescribed for specific reasons correlated with outcome
- **Group confounding** — systematic differences between comparison groups
- **Temporal confounding** — changes over time affecting both exposure and outcome

**Check:**
- Are potential confounders identified?
- Are confounders controlled for (matching, stratification, regression)?
- Is there residual confounding from unmeasured variables?
- Could temporal trends explain the observed association?

## Analysis Bias

**Definition:** Data handling that favors the hypothesis.

**Indicators:**
- Selective outlier removal without pre-specified criteria
- Multiple testing without correction
- Unplanned subgroup analyses presented as confirmatory
- p-hacking or data dredging (fishing for significance)
- Outcome switching (reporting different outcomes than planned)
- Selective reporting (only significant results reported)

**Check:**
- Were analysis methods pre-specified?
- Are all planned analyses reported, including non-significant results?
- Are subgroup analyses labeled as exploratory or confirmatory?
- Is there evidence of multiple testing without correction?
- Do the reported outcomes match the stated aims?

## Publication Bias (for Reviews and Meta-analyses)

**Definition:** Selective inclusion of positive results in the reviewed literature.

**Check:**
- Were unpublished studies sought?
- Were negative results included?
- Was a funnel plot analysis performed?
- Is there evidence of asymmetry suggesting missing negative studies?
- Were pre-registered studies checked for outcome reporting?

## Applying the Framework

1. Work through each bias type during the Methods and Results evaluation
2. For each bias identified, assess severity: **Low** (unlikely to affect conclusions), **Moderate** (may affect some conclusions), **High** (likely affects main conclusions)
3. Report identified biases in Criterion 2 (Methods) findings
4. Consider cumulative bias: multiple moderate biases in the same direction may constitute a high overall risk
5. Distinguish between biases that can be addressed in revision (reporting improvements, additional analyses) and those that are inherent to the study design (cannot be fixed post hoc)
