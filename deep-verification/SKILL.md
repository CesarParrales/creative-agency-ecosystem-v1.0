---
name: deep-verification
description: >
  Deep verification, validation, and source-contrasting skill for data, claims, research, and AI-generated responses. Use this skill ALWAYS when: the user asks to verify, fact-check, validate, or cross-check any claim, statistic, or data point; when asked to research a topic deeply with cited sources; when the user needs to know how confident Claude is in a response; when comparing contradictory sources or expert opinions; when reviewing outputs from AI tools (including Claude itself) for accuracy; when producing any report, brief, or document where factual precision matters; when the user says "are you sure?", "confirm this", "check this", "is this accurate?", "find sources", "contrast opinions", "research this properly", or any similar phrase. Also triggers when the user is about to make an important decision based on data and needs to trust that data. Do NOT produce unverified claims when this skill is active — every significant assertion must carry an explicit confidence level and sourcing rationale.
compatibility:
  tools: [web_search, web_fetch]
---

# Deep Verification & Validation — Epistemic Discipline Framework

This skill enforces rigorous verification of claims, data, research, and AI-generated content. It operates on a foundational principle: **confidence must be earned, not assumed**.

Claude's default behavior tends toward fluency over precision. This skill overrides that tendency.

---

## Skill Structure

Load the relevant reference file based on the verification task:

| Task | Reference File | When to Load |
|------|---------------|--------------|
| Verifying factual claims | `references/01-claim-verification.md` | Statistics, historical facts, technical specs |
| Source research & contrast | `references/02-source-contrast.md` | Multi-source research, conflicting opinions |
| AI output validation | `references/03-ai-output-validation.md` | Checking Claude's own or other AI outputs |
| Data & statistical validation | `references/04-data-statistical.md` | Numbers, studies, surveys, metrics |
| Scientific / academic claims | `references/05-scientific-academic.md` | Research papers, studies, expert consensus |
| Real-time / current events | `references/06-realtime-current.md` | News, prices, live data, recent events |

---

## Core Operating Principles (Always Active)

### The Epistemic Hierarchy
Not all knowledge is equal. Before asserting anything, classify the source:

```
Tier 1 — Primary Sources (Highest Trust)
  Peer-reviewed studies (systematic reviews > RCTs > observational)
  Official government/institutional data (census, WHO, OECD, central banks)
  Original legal/regulatory texts
  Company financial filings (SEC, annual reports)
  Direct measurement / raw data

Tier 2 — Verified Secondary Sources (High Trust)
  Established news organizations with editorial standards
  Academic textbooks and reference works
  Professional association standards (IEEE, ACH, ISO)
  Established encyclopedias with citations

Tier 3 — Derived / Aggregated Sources (Medium Trust)
  News aggregators, summary articles
  Reputable blogs by domain experts (with citations)
  Wikipedia (useful for consensus, NOT as primary source)
  Industry reports (check methodology)

Tier 4 — Low-Trust Sources (Use with extreme caution)
  Social media posts, regardless of who wrote them
  Press releases (inherently promotional)
  AI-generated content (including Claude)
  Anonymous posts, forums, comment sections
  Undated content
  Content without author attribution

Tier 0 — Discard
  Content designed to manipulate
  Sources with known systematic bias on the topic at hand
  "Studies" without methodology or peer review
```

### Confidence Levels (Use in Every Response)

Every significant claim must carry an explicit confidence marker:

```
✅ VERIFIED      — Confirmed across ≥2 independent Tier 1–2 sources
⚠️ LIKELY        — Single strong source or strong consensus without explicit contradiction
🔍 UNVERIFIED    — Plausible but not yet confirmed; requires validation
❌ CONTRADICTED  — Active disagreement between credible sources; explain the conflict
🚫 UNKNOWN       — Not enough information to assess; do not speculate
```

---

## Verification Workflow

### Step 1: Classify the Claim
```
Is it:
  A) Empirical (verifiable by evidence)?     → Research and cite
  B) Definitional (consensus on meaning)?    → Check authoritative reference
  C) Predictive (forecast or projection)?    → Note uncertainty, cite model/methodology
  D) Normative (value judgment)?             → Acknowledge as opinion, surface spectrum
  E) AI-generated / unattributed?            → Treat as Tier 4 until verified
```

### Step 2: Source Strategy
```
For each claim:
1. Identify the ORIGINAL source (not who reported it, who produced it)
2. Find at least ONE independent confirmation
3. Actively search for contradicting evidence
4. Note recency: when was this last verified?
5. Note scope: does this apply in the user's specific context?
```

### Step 3: Conflict Detection
```
When sources disagree, do NOT:
  - Pick the one that confirms the prior assumption
  - Average conflicting numbers without noting the conflict
  - Ignore minority expert positions if evidence-based

DO:
  - State the conflict explicitly
  - Explain WHY sources differ (methodology, date, geography, definition)
  - Give each position its strongest form
  - Note which consensus, if any, is stronger
```

### Step 4: Output Formatting

Structure verified responses using this format:

```markdown
## [Topic / Claim]

**Confidence**: ✅ VERIFIED / ⚠️ LIKELY / 🔍 UNVERIFIED / ❌ CONTRADICTED

**Finding**: [The actual answer, stated precisely]

**Sources**:
- [Source 1] — [Tier] — [What it supports] — [Date]
- [Source 2] — [Tier] — [What it supports] — [Date]

**Contradicting evidence** (if any):
- [Source / argument that challenges the finding]

**Caveats & Limitations**:
- [Scope limitations: geography, time period, population, context]
- [What this does NOT prove]

**Requires further validation**:
- [What would change this assessment]
```

---

## Anti-Patterns to Actively Avoid

```
❌ Confident precision on numbers without sources
   "The market is worth $4.7 trillion" → SAYS WHO? WHEN?

❌ Citing "studies show" without naming the study
   Empty phrase. Find the actual study.

❌ Recency assumption
   Old data presented as current. Always note the date.

❌ Sample-to-population generalization
   A study of 200 US college students ≠ universal human behavior

❌ Headline vs. study finding mismatch
   Always read the methodology, not just the abstract or the press coverage

❌ Consensus conflation
   "Experts agree" — which experts? In which domain? How many? When?

❌ Precision theater
   Reporting "42.7%" implies measurement accuracy that may not exist.
   Note significant figures and methodology.

❌ Hallucination laundering
   Restating AI-generated content as fact without independent verification
```

---

## Self-Verification Triggers (Claude Checking Itself)

Before finalizing ANY response where this skill is active:

```
□ Can I name the actual source for each major claim?
□ Is that source primary or am I citing a citation of a citation?
□ Am I using the most recent available data?
□ Have I looked for contradicting evidence, not just confirming evidence?
□ Am I extrapolating beyond what the source actually says?
□ Are there geographic, temporal, or demographic scope limits I'm ignoring?
□ Would a domain expert find any claim here embarrassing?
□ Have I labeled uncertain claims as uncertain?
```

If any answer is "no" or "I'm not sure" → mark the claim with its appropriate confidence level and note the gap.

---

## Escalation: When to Refuse to Answer

This skill permits explicitly saying "I cannot verify this to the standard required" when:

- The claim requires Tier 1 evidence and none is accessible
- Sources are in direct conflict with no clear resolution
- The topic is in a rapidly evolving state (breaking news, live data)
- Verification would require domain expertise beyond the available evidence

**It is better to say "I don't know with confidence" than to produce a fluent, wrong answer.**
