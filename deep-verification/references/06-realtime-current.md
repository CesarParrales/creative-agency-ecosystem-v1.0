# Reference 06 · Real-Time & Current Events Verification

## Purpose
Framework for verifying claims about current events, live data, recent developments, and any information that may have changed since Claude's knowledge cutoff. Time-sensitive information is the highest-risk category for presenting stale or incorrect data with false confidence.

---

## 6.1 The Cutoff Problem — Honest Accounting

Claude's knowledge has a training cutoff. This is not a caveat to mention once and forget — it is a structural constraint that affects entire categories of information:

```
ALWAYS outdated (require web_search):
- Current prices (any asset, product, currency)
- Current positions held by people (CEOs, politicians, officials)
- Current laws, regulations, and their status
- Software versions, API specifications, framework features
- Ongoing events, conflicts, negotiations
- Company status (funding, acquisitions, closures, products)
- Scientific consensus on rapidly evolving topics (AI, medicine, climate data)
- Population figures, economic indicators
- Active sports seasons, standings, records

SOMETIMES outdated (verify before citing):
- Organizational structures
- Product availability and pricing tiers
- Research consensus in fast-moving fields
- Policy positions of institutions

LIKELY STABLE (verify if precision matters):
- Historical events (completed, documented)
- Established scientific fundamentals
- Mathematical and logical proofs
- Classical literature and art attribution
```

---

## 6.2 Real-Time Verification Protocol

When a query involves potentially time-sensitive information:

### Step 1: Classify the temporal sensitivity
```
Is this information that could have changed in the last 6–12 months?
  YES → Mandatory web_search before answering
  NO  → Can proceed from training knowledge (but note the cutoff)
```

### Step 2: Search strategy for current information
```
Primary search: Direct query for the specific fact + "2025" or "current"
Secondary search: Find the authoritative source (official site, regulator, company)
Tertiary search: Cross-check with a second independent source

For BREAKING or RAPIDLY EVOLVING events:
  - Search multiple times with different query formulations
  - Prioritize sources with explicit timestamps
  - Explicitly note when last verified and by which source
  - Acknowledge if situation may have changed since the search
```

### Step 3: Source prioritization for current events
```
Highest trust (current events):
  Official government/institution announcements with date
  Major wire services (AP, Reuters, AFP) — editorially conservative
  Established newspapers of record (NYT, FT, Guardian, Le Monde) with date

Medium trust:
  Trade publications in the relevant domain
  Established digital outlets with editorial standards
  Academic or research institution announcements

Lower trust:
  Social media posts (even from official accounts — context can be missing)
  User-generated content
  Aggregator sites that republish without editorial addition
  Sites without clear publication dates
```

---

## 6.3 News Verification Protocol

When evaluating a specific news claim or event:

```
Step 1: Find the original reporting (who broke the story, when)
Step 2: Check for wire service confirmation (AP/Reuters rarely get the basic facts wrong)
Step 3: Look for official statement from the primary parties involved
Step 4: Check for corrections or updates to the original story
Step 5: Look for expert commentary that adds context

Red flags:
🚩 Only one source is reporting it
🚩 The story relies entirely on anonymous sources
🚩 The claim is surprising and not yet confirmed by mainstream outlets
🚩 The story is from a known hyperpartisan outlet
🚩 The article lacks an author, date, or publication
🚩 Multiple small sites are all publishing the exact same text (coordinated)
```

---

## 6.4 Live Data — What Never to State as Fact

These categories must be searched for, not recalled from training:

```
Market data:
  Stock prices, crypto values, exchange rates, commodity prices
  → Always use live sources; training data is useless here

Software specifications:
  API endpoints, function signatures, parameter names, pricing tiers
  → Check official documentation for current version

Personnel:
  Who holds any role at any organization
  → Search explicitly; leadership changes are common

Statistics with annual updates:
  GDP, unemployment, inflation, population
  → State the year explicitly; look up current figures

Regulatory and legal status:
  Whether something is legal, approved, regulated
  → Laws and regulations change; check current status
```

---

## 6.5 Temporal Caveat Standards

When temporal uncertainty exists, apply these explicit caveats:

```
For training-derived information on time-sensitive topics:
"As of [approximate knowledge period], [claim]. This may have changed — 
recommend verifying current status via [relevant official source]."

For web-search-verified information:
"As of [search date], [claim]. Source: [outlet/name], published [date]."

For rapidly evolving situations:
"Based on [source] as of [date]. This situation is evolving and 
current status may differ."

For information Claude cannot verify in real time:
"I cannot verify the current status of this. To get accurate 
current information, check [specific recommended source]."
```

---

## 6.6 Misinformation Pattern Recognition (Current Events)

Recurring patterns in false or misleading current events content:

```
The Decontextualized Truth:
  A real quote or fact, stripped of context that changes its meaning.
  Detection: Find the full original; restore context.

The Outdated Fact:
  A fact that was true at one point, presented as current.
  Detection: Check the date on the original source.

The Misattribution:
  Real event, wrong actor assigned responsibility.
  Detection: Trace back to primary accounts.

The Scale Distortion:
  Real event, but scope greatly exaggerated.
  Detection: Find baseline comparisons and official figures.

The Synthetic Media:
  Fabricated images, audio, or video of real events or people.
  Detection: Reverse image search, metadata check, cross-reference.

The Manufactured Urgency:
  Old content redistributed with language implying it's current.
  Detection: Check upload/publication dates vs. claimed event date.
```

---

## 6.7 Real-Time Verification Output

```markdown
## Current Events Verification Report

**Claim / Query**: [What is being verified]
**Verification Date**: [Today's date — when this was checked]

### Search Summary
- Queries run: [List search terms used]
- Sources consulted: [List with publication dates]

### Finding
[What was found — stated with appropriate precision]

### Source Assessment
| Source | Type | Date | Tier | Supports/Contradicts |
|--------|------|------|------|----------------------|
| ...    | ...  | ...  | ...  | ...                  |

### Temporal Validity
- Information current as of: [Date of most recent source]
- Next validation recommended: [When this should be re-checked]
- Rate of change: [High / Medium / Low — how quickly this category changes]

### Confidence
**Rating**: ✅ / ⚠️ / 🔍 / ❌
**Caveat**: [Any limitation on the finding's current validity]
```
