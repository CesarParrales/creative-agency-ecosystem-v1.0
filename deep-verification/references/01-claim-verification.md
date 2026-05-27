# Reference 01 · Claim Verification

## Purpose
Systematic process for verifying specific factual claims — statistics, historical facts, technical specifications, attributed quotes, and cause-effect assertions.

---

## 1.1 Claim Taxonomy

Different claim types require different verification strategies:

| Claim Type | Example | Verification Strategy |
|------------|---------|----------------------|
| **Statistical** | "70% of users abandon mobile checkout" | Find original study, check methodology, sample size, date |
| **Historical fact** | "Company X was founded in 2010" | Primary source: official filings, founder statements |
| **Technical spec** | "PostgreSQL supports up to 32TB per table" | Official documentation, version-specific |
| **Attribution** | "Einstein said: 'Imagination is more important than knowledge'" | Verify via quote databases (Wikiquote), original texts |
| **Causal** | "A causes B" | Look for RCTs or systematic reviews; correlation ≠ causation |
| **Superlative** | "Largest / fastest / most popular" | By what measure? Which market? When? |
| **Consensus** | "Scientists agree that X" | Check actual surveys of expert opinion, major institution positions |

---

## 1.2 The SIFT Method (Adapted for AI Responses)

**S — Stop**
Before sharing or accepting a claim, stop. Don't reflexively trust the first result that confirms it.

**I — Investigate the Source**
```
Questions to ask:
- Who produced this? (individual, institution, company)
- What is their incentive? (inform vs. persuade vs. sell)
- What is their domain expertise on THIS specific claim?
- When was it published? Has it been updated?
- Is this original research or reporting on research?
```

**F — Find Better Coverage**
```
- Is there a primary source behind this secondary report?
- Does the original study actually say what is being claimed?
- Are there other experts who have reviewed or challenged this?
- What does the most skeptical credible voice say?
```

**T — Trace Claims, Quotes, and Media**
```
- Follow citations to their original source
- Reverse-search images and data visualizations
- Check if statistics have been cherry-picked from a larger dataset
- Verify that quotes are complete (not truncated to change meaning)
```

---

## 1.3 Verification Research Protocol

### For Statistical Claims

```
Step 1: Find the original study/survey, not the article that mentions it
Step 2: Check:
  - Who funded it? (conflict of interest)
  - Sample size (n=?) — rule of thumb: n < 100 is weak for population claims
  - Sample composition — is it representative of the claimed population?
  - When was data collected? (stale data can be dramatically wrong)
  - How was the question phrased? (surveys are sensitive to wording)
  - What was the margin of error?
Step 3: Find at least one independent replication or contradicting study
Step 4: Check if the statistic has been debunked or updated
```

### For Technical Specifications

```
Step 1: Always go to official documentation — not blog posts, not StackOverflow
Step 2: Note the VERSION — specifications change between versions
Step 3: Note the conditions — "up to X under Y conditions"
Step 4: Check the date of documentation — is this still current?
Step 5: For hardware specs, cross-reference manufacturer vs. independent testing
```

### For Historical / Biographical Claims

```
Step 1: Identify authoritative reference (biography, academic history, official archive)
Step 2: For recent events: contemporaneous reporting > retrospective summary
Step 3: For founding dates, events: company filings, official records preferred over Wikipedia
Step 4: Attribution of quotes: require specific source (book, speech, interview) with date
```

---

## 1.4 Red Flags That Require Deeper Verification

Any claim exhibiting these characteristics should be treated as **🔍 UNVERIFIED** until proven otherwise:

```
🚩 Suspiciously round numbers ("50% of people...", "100 million users")
🚩 No date on the statistic
🚩 "Studies show" without naming the study
🚩 The number is cited everywhere but nobody names the original source
🚩 The claim perfectly confirms a strong prior narrative
🚩 Extreme precision on something that cannot be precisely measured
🚩 A single source that all other sources trace back to
🚩 Data from a source with financial interest in the outcome
🚩 "Going viral" — popularity ≠ accuracy
🚩 The original source is behind a paywall and nobody has read it
```

---

## 1.5 The Phantom Citation Problem

This is the most dangerous verification failure — a statistic or claim cited by hundreds of sources that ALL trace back to a single unverified original, or worse, to nothing at all.

**Example pattern**:
> Article A cites Article B. Article B cites Article C. Article C cites a "2019 industry report" that doesn't exist or can't be found. Now the statistic is "confirmed" across 200 publications.

**Detection method**:
1. Follow the citation chain all the way back
2. Find the actual primary document
3. If you cannot access the primary source, mark as **🔍 UNVERIFIED**
4. If the chain loops or terminates in nothing: mark as **❌ UNVERIFIED — PHANTOM CITATION**

---

## 1.6 Output: Verified Claim Card

For each verified claim, produce:

```markdown
### Claim: [Exact statement being verified]

**Status**: ✅ / ⚠️ / 🔍 / ❌ / 🚫

**Original Source**: [Name, type, date, URL/reference]
**Source Tier**: [1 / 2 / 3 / 4]
**Confirmation Source**: [Second independent source, if available]

**What the source actually says**:
[Precise quote or paraphrase — note if popular summary differs from original]

**Scope of validity**:
- Geography: [Where does this apply?]
- Time: [When is this valid through?]
- Population: [Who does this apply to?]

**Known challenges**:
[Any credible counterclaim or contradicting data]

**Confidence**: [VERIFIED / LIKELY / UNVERIFIED / CONTRADICTED / UNKNOWN]
**Recommended action**: [Accept as-is / Use with caveat / Needs more research / Do not use]
```
