# Gap Identification Framework

## Overview

Research gaps are the spaces between what is known and what needs to be known. Identifying gaps is the most strategically valuable output of a literature review — gaps motivate new research, strengthen grant proposals, and frame research questions.

## Five Dimensions of Research Gaps

### 1. Methodological Gaps

**Question:** What methods haven't been applied to this problem, or what existing methods need validation?

**Sub-types:**
- **Untested methods** — a technique proven in one domain hasn't been applied here
- **Unvalidated methods** — a method is used but hasn't been validated against independent data
- **Scalability gaps** — methods work at one scale but haven't been tested at another
- **Integration gaps** — individual methods exist but haven't been combined

**How to identify:** Look at the "Methods" column of your evidence table. Are there methods from adjacent fields that could apply? Are the same methods used repeatedly without cross-validation?

**Example:** "Machine learning approaches have been used to detect earthquakes in California, Japan, and Italy, but have not been tested on volcanic seismicity where waveform characteristics differ substantially from tectonic events."

### 2. Geographic / Contextual Gaps

**Question:** What regions, populations, or settings haven't been studied?

**Sub-types:**
- **Geographic gaps** — regions where the phenomenon occurs but hasn't been studied
- **Population gaps** — demographic groups not represented
- **Contextual gaps** — settings (e.g., different geological, climatic, or social contexts) not examined
- **Transfer gaps** — findings from one context not tested in another

**How to identify:** Map the "Region/Setting" or "Sample" column of your evidence table. Look for blank spots on the map or missing contexts.

**Example:** "Studies of injection-induced seismicity have focused predominantly on Oklahoma, Alberta, and the Basel region. Data from geothermal operations in volcanic settings (New Zealand, Iceland, Indonesia) are underrepresented despite fundamentally different stress regimes."

### 3. Temporal Gaps

**Question:** What time periods or durations haven't been covered?

**Sub-types:**
- **Historical gaps** — periods with no data or analysis
- **Duration gaps** — studies are too short to capture important processes
- **Longitudinal gaps** — lack of repeated measurements over time
- **Real-time gaps** — no studies using real-time or near-real-time data

**How to identify:** Check the observation periods in your evidence table. Are they long enough to capture the processes of interest? Are there temporal blind spots?

**Example:** "Post-injection seismicity has been monitored for up to 6 months after well shut-in, but the longest documented delayed triggering occurred 3 years post-injection. No study has systematically monitored beyond 1 year."

### 4. Scale Gaps

**Question:** What spatial, temporal, or organizational scales haven't been examined?

**Sub-types:**
- **Spatial scale** — studies at one scale (e.g., individual well) but not another (e.g., basin-wide)
- **Temporal scale** — processes studied at one timescale but not across timescales
- **Magnitude scale** — studies covering one range of magnitudes but not another
- **Multi-scale** — connections between scales not explored

**How to identify:** Note the domain/scale of each study. Where are the jumps between scales that no study bridges?

**Example:** "Laboratory measurements of fault friction have been conducted at cm-scale, and field observations of induced seismicity operate at km-scale. The gap between lab and field — the fault-segment scale (10s-100s of meters) — remains poorly constrained."

### 5. Integration Gaps

**Question:** What fields, datasets, or approaches haven't been combined?

**Sub-types:**
- **Disciplinary gaps** — two fields study the same system but haven't connected
- **Data integration gaps** — complementary datasets exist but haven't been analyzed together
- **Theory-observation gaps** — theoretical predictions not tested against observations (or vice versa)
- **Stakeholder-science gaps** — scientific knowledge not translated to practice

**How to identify:** Look for studies that cite completely different literature sets but study the same phenomenon. Look for theoretical papers without observational validation, or observational studies without theoretical framing.

**Example:** "Hydrogeological models of pore-pressure diffusion and seismological analyses of induced earthquake sequences have been developed independently. Only two studies have attempted to couple fluid-flow models with seismicity forecasts, and both used simplified 1D geometries."

## Distinguishing Real Gaps from Non-Gaps

Not everything unstudied is a gap worth filling. Apply these filters:

| Test | Question | If "No" |
|---|---|---|
| **Importance** | Would filling this gap advance understanding or practice? | Not a meaningful gap |
| **Feasibility** | Could this gap be addressed with current methods, data, or technology? | May be a gap, but not actionable now — note as "future direction" |
| **Non-triviality** | Is the answer genuinely unknown (not just unstated)? | May be so obvious it doesn't need a study |
| **Motivation** | Would anyone change their behavior, model, or interpretation if this gap were filled? | Low-impact gap — deprioritize |

## From Gaps to Research Questions

Each gap can be transformed into a research question:

```
Gap: No studies of induced seismicity forecasting in volcanic settings
→ Question: Can physics-based seismicity forecasting models developed
  for sedimentary basins be adapted to volcanic geothermal systems?

Gap: Lab-to-field scale gap in fault friction
→ Question: How do rate-and-state friction parameters measured at
  cm-scale map to fault behavior at the km-scale?
```

## Reporting Gaps in Writing

When presenting gaps in a manuscript or review:

1. **State what is known** (with citations)
2. **State what is not known** (the gap)
3. **Explain why the gap matters** (why filling it would advance the field)
4. **If applicable:** state how your study addresses the gap

**Template sentence:**
"Although [what is known, citations], [what is not known]. This gap is significant because [why it matters], and addressing it would [benefit]."
