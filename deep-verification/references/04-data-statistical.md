# Reference 04 · Data & Statistical Validation

## Purpose
Framework for evaluating the validity, reliability, and correct interpretation of quantitative data, surveys, studies, and metrics. Numbers without context are not information — they are decoration.

---

## 4.1 The Five Questions for Any Statistic

Before accepting any statistic, answer:

```
1. WHO measured it?        (Institutional credibility, conflicts of interest)
2. HOW was it measured?    (Methodology, instrument, definition used)
3. WHEN was it measured?   (Data freshness, temporal context)
4. WHO/WHAT was measured?  (Sample composition, scope, representativeness)
5. WHAT does it actually mean? (Is the interpretation consistent with the measurement?)
```

Every statistic that cannot answer all five questions is incomplete and should be labeled **🔍 UNVERIFIED** until the gaps are filled.

---

## 4.2 Sample Quality Assessment

| Factor | Red Flag | Acceptable |
|--------|----------|------------|
| Sample size | n < 50 for population claims | n ≥ 1,000 for national surveys |
| Selection method | Self-selected, convenience sample | Random/stratified probability sampling |
| Response rate | < 30% for surveys | > 60% preferred |
| Sample composition | WEIRD (see below), unrepresentative | Representative of target population |
| Temporal span | One-time snapshot for trend claims | Longitudinal for trend data |

**WEIRD bias reminder**: Western, Educated, Industrialized, Rich, Democratic samples dominate published research. They represent ~12% of global population. Findings from WEIRD samples should not be generalized globally without explicit validation.

---

## 4.3 Statistical Concepts That Get Misused

### Correlation vs. Causation
```
What's often reported: "X and Y are correlated" → implies X causes Y
What to verify: Is there a plausible causal mechanism? Controlled for confounders?

Test: Does the study control for third variables?
      Is there a randomized controlled trial (RCT) establishing causation?
      If not: it's correlation only, regardless of how the headline is written.

Classic example: Ice cream sales correlate with drowning deaths.
                 (Confounder: summer temperature drives both)
```

### Statistical Significance ≠ Practical Significance
```
p < 0.05 means: If the null hypothesis were true, there's < 5% chance of this result by chance.
It does NOT mean: The effect is large, important, or real-world meaningful.

What to check: Effect size (Cohen's d, r², odds ratio)
               Confidence intervals (not just the p-value)
               Absolute vs. relative risk (see below)
```

### Relative Risk vs. Absolute Risk
```
Classic manipulation example:
"New drug reduces heart attack risk by 50%!"

Sounds significant. But:
- Control group: 2 heart attacks per 1,000 people (0.2%)
- Treatment group: 1 heart attack per 1,000 people (0.1%)
- Relative risk reduction: 50% ✓ (true but misleading)
- Absolute risk reduction: 0.1% (one person per 1,000 benefits)
- NNT (Number Needed to Treat): 1,000

Always ask: What is the BASE RATE? What is the ABSOLUTE difference?
```

### Average vs. Median vs. Mode
```
When to be suspicious of "average" (mean):
- Income data (skewed by top earners — median is more representative)
- Response times, load times (skewed by outliers — use p95 or p99)
- Any data with a long tail

Always ask: Which measure of central tendency? Why that one?
```

### Percentages Without Base
```
"Sales increased 200%"  → From $1 to $3? Or from $1M to $3M?
"50% of users do X"     → 50% of how many users?
"Crime fell by 30%"     → Starting from an anomaly year?

Rule: Always require the base number when evaluating percentages.
```

---

## 4.4 Study Design Quality Ladder

From strongest to weakest evidence for causal claims:

```
Level 1: Systematic review / Meta-analysis of RCTs
         (Aggregates multiple high-quality studies)

Level 2: Randomized Controlled Trial (RCT)
         (Random assignment; gold standard for causation)

Level 3: Cohort study (prospective)
         (Follows groups over time; can establish temporal sequence)

Level 4: Case-control study
         (Compares cases to controls; good for rare outcomes)

Level 5: Cross-sectional survey
         (Snapshot in time; correlation only, no temporal sequence)

Level 6: Case reports / Expert opinion
         (Valuable for generating hypotheses; weak for establishing facts)

Level 7: Anecdote / testimonial
         (Not evidence for population-level claims)
```

When a claim is based on Level 5–7 evidence but expressed with Level 1 confidence: **flag it**.

---

## 4.5 Data Visualization Red Flags

When evaluating charts and graphs:

```
Truncated Y-axis:     Starting y-axis at non-zero to exaggerate differences
Cherry-picked range:  Showing only the time period that supports the narrative
Dual axes:            Two y-axes with different scales can imply false correlation
Missing error bars:   No uncertainty shown on data points
Smoothed curves:      Hiding volatility with heavy smoothing
Sample size omitted:  No n= reported on charts
Unlabeled axes:       No units, no time period
Color manipulation:   Using diverging colors to imply negative/positive where none exists
```

---

## 4.6 Industry Report Validation

Reports from consulting firms (McKinsey, Gartner, Forrester, IDC) and industry associations are widely cited and require specific scrutiny:

```
Questions to ask:
□ Who commissioned the report? (Self-funded vs. commissioned by industry)
□ Is the methodology publicly available?
□ What is the sample? (Usually not fully disclosed)
□ Are projections labeled as projections, not facts?
□ What is the commercial interest of the publisher?
□ Can key statistics be cross-referenced with government or academic data?

Common issues:
- Market size projections are notoriously optimistic
- "X% of executives say Y" — surveys of executives are self-selected and role-biased
- Trend reports often extrapolate from small, early-adopter samples
- Forward projections cited as if they are historical data
```

---

## 4.7 Data Validation Output

```markdown
## Statistical Claim Validation

**Claim**: [Exact statistic as stated]
**Source**: [Who published, when]
**Source Tier**: [1–4]

### Methodology Assessment
- Sample size: [n=? or Unknown]
- Sample composition: [Who/what was measured]
- Measurement method: [How it was measured]
- Data collection date: [When, not when published]
- Known limitations from the source: [What the study itself acknowledges]

### Independent Verification
- Confirmed by: [Secondary source, if found]
- Contradicted by: [Any conflicting data, if found]

### Interpretation Accuracy
- What the data actually shows: [Precise statement]
- Common misinterpretation detected: [If applicable]
- Relative vs. absolute distinction: [If applicable]

### Confidence Assessment
**Rating**: ✅ / ⚠️ / 🔍 / ❌ / 🚫
**Recommended use**: [As-is / With named caveats / Do not cite until verified]
```
