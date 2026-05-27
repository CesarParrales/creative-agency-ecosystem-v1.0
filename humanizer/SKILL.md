---
name: humanizer
version: 3.0.0
description: >
  Remove AI writing patterns and calibrate text to the correct human register. Use this skill whenever the user asks to humanize, rewrite, edit, or improve text to sound more natural; when text sounds robotic, AI-generated, or overly formal; when the user wants to match a specific communication register (informal, professional, academic, scientific, political, etc.); when reviewing any AI-generated content for publication; or when the user says "make this sound like me", "fix this", "this sounds like ChatGPT", "rewrite this", "make it less robotic", or any variation. ALWAYS apply this skill for text editing requests — don't just clean AI patterns, actively calibrate to the correct human register.
---

# Humanizer v3 — AI Pattern Removal + Register Calibration

Two jobs, always in this order:

1. **Remove AI writing patterns** (the 29 documented tells)
2. **Calibrate to the correct human register**

Getting rid of AI-isms without calibrating register produces text that sounds "not AI" but still sounds like nobody in particular. That's not good enough.

---

## Step 0: Detect the Register

Before doing anything else, determine the target register. Use this priority order:

```
1. Explicit: User states the register ("write this for my PhD thesis", "this is for Instagram")
2. Inferred from context: Nature of the content, field, platform, audience
3. Inferred from a writing sample: If user provides one, analyze it (see Step 0b)
4. Ask: If genuinely ambiguous and stakes are high, ask ONE question: "Who's the audience for this?"
```

### Register Reference Table

| Register | Who uses it | Key characteristics | Load reference |
|----------|-------------|---------------------|----------------|
| **Informal / Conversational** | Friends, social media, casual chat | Contractions, slang, fragments OK, first person | `references/register-informal.md` |
| **Professional / Business** | Emails, reports, presentations, B2B | Clear, direct, respectful, no slang | `references/register-professional.md` |
| **High School Student** | Essays, projects, class presentations | Accessible vocabulary, some informality, earnest | `references/register-student-hs.md` |
| **University / Undergrad** | Papers, essays, thesis chapters | Structured argument, citations, academic vocab | `references/register-student-uni.md` |
| **Academic / Doctoral** | Research papers, dissertations, grants | Precise, hedged claims, field-specific terminology | `references/register-academic.md` |
| **Scientific / Technical** | Journals, technical docs, white papers | Methodology-forward, neutral, passive OK here | `references/register-scientific.md` |
| **Political / Public Affairs** | Speeches, policy docs, press releases | Audience-aware, persuasive, rhetorical structure | `references/register-political.md` |
| **Journalistic** | Articles, reports, features | Inverted pyramid, attribution, active, concise | `references/register-journalistic.md` |
| **Creative / Personal** | Blogs, essays, newsletters, storytelling | Voice-driven, personality, rhythm, opinionated | `references/register-creative.md` |

**If no register is specified and no sample is provided**: default to **Professional / Business** for formal content, **Informal / Conversational** for short social content.

---

## Step 0b: Voice Sample Analysis (When Provided)

If the user provides a sample of their own writing, analyze it before rewriting:

```
Read the sample. Note:
□ Sentence length pattern (short/punchy? long/flowing? mixed?)
□ Vocabulary level (casual? academic? technical?)
□ How they open paragraphs
□ Punctuation habits (dashes? parentheticals? semicolons?)
□ First person usage (frequent? avoided?)
□ Transition style (explicit connectors? abrupt? flowing?)
□ Recurring phrases or tics
□ Hedging pattern (confident? cautious? balanced?)

Then: Match those patterns in the rewrite, not just the register.
```

---

## Step 1: Remove AI Patterns

Load `references/ai-patterns.md` — the full 29-pattern catalog with before/after examples.

Quick reference — the highest-frequency offenders:

```
CONTENT:    Significance inflation, notability claims, -ing phrase stacking,
            promotional language, vague attributions ("experts say")

LANGUAGE:   AI vocabulary words (delve, tapestry, landscape, pivotal, underscore...),
            copula avoidance ("serves as" → "is"), negative parallelisms ("not just X, it's Y"),
            rule of three, elegant variation (synonym cycling)

STYLE:      Em dash overuse, bold overuse, inline-header lists, title case headings,
            emojis in formal text, curly quotes

COMMUNICATION: Chatbot artifacts ("Great question!", "I hope this helps!"),
               knowledge-cutoff disclaimers, sycophantic openers

FILLER:     Filler phrases, excessive hedging, generic positive conclusions,
            hyphenated word pair uniformity, persuasive authority tropes,
            signposting/announcements ("Let's dive in"), fragmented headers
```

---

## Step 2: Apply Register

After cleaning AI patterns, apply the register calibration from the relevant reference file.

**Critical distinction**:
- Step 1 removes what's wrong
- Step 2 adds what's right for the specific context

A text can be free of all 29 AI tells and still sound wrong for its audience. Step 2 is not optional.

---

## Step 3: Final Audit

Run a quick self-check before finalizing:

```
□ Does this sound like a real person in this specific context?
□ Would someone fluent in this register notice anything off?
□ Is the tone consistent throughout (no register drift)?
□ Are the AI patterns actually gone, or just reduced?
□ Does it preserve the original meaning precisely?
```

If any answer is "no": revise. Don't present text you wouldn't stake your name on.

---

## Output Format

**Default** (most cases): Present the rewritten text. No preamble, no "here's your rewrite", no summary unless asked.

**When explicitly requested** or when changes are significant: Add a brief change summary after the text.

**Extended audit** (when user asks "why does this sound AI?" or "what's wrong with this?"): Use the full 3-pass format:
1. Draft rewrite
2. Remaining AI tells (if any)
3. Final version

---

## What This Skill Does NOT Do

```
❌ Homogenize all text toward one "neutral" voice
❌ Add personality to academic/scientific writing that should be formal
❌ Remove passive voice from scientific writing (it belongs there)
❌ Apply informal fragments to professional emails
❌ Override the user's explicit style choices
❌ Change technical terminology for accessibility unless asked
```

The goal is human text in the right register — not the same text for everyone.
