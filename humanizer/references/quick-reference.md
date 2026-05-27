# Humanizer — Quick Reference & Decision Tree

## Register Detection Decision Tree

```
User provides text to humanize
        │
        ▼
Is the target register explicitly stated?
        │
    YES ├──────────────────────────────────────────────────►  Go to that register
        │
    NO  ▼
Does context make it obvious?
(email? thesis? speech? Instagram post?)
        │
    YES ├──────────────────────────────────────────────────►  Infer and apply

    NO  ▼
Did user provide a writing sample?
        │
    YES ├──────────────────────────────────────────────────►  Analyze sample → Apply
        │
    NO  ▼
What's the content type?
        │
        ├── Short text (< 100 words), casual topic ────────►  Informal
        ├── Email / memo / report ──────────────────────────►  Professional
        ├── Essay with citations ──────────────────────────►  Academic/University
        ├── Research content, methods, results ─────────────►  Scientific
        ├── News / reporting ────────────────────────────────►  Journalistic
        ├── Speech / advocacy ───────────────────────────────►  Political
        └── Ambiguous + high stakes ────────────────────────►  Ask: "Who's the audience?"
```

---

## Register Cheat Sheet

| Register | Contractions | First Person | Passive Voice | Hedging | Formatting |
|----------|-------------|--------------|---------------|---------|------------|
| Informal | Always | Yes | Avoid | Casual ("probably") | Loose, fragments OK |
| Professional | Common | Yes | Sparse | Moderate | Clear, structured |
| HS Student | In opinion essays | Sometimes | Mostly avoid | Light | Paragraph structure |
| University | Avoid | Discipline-dependent | Rare | Academic ("suggests") | Structured with citations |
| Academic/PhD | Avoid | Discipline-dependent | Methods sections | Mandatory, precise | Dense, cited |
| Scientific | Avoid | Rare | Appropriate | Mandatory | IMRaD or equivalent |
| Political | Speeches: yes | Speeches: heavy | Avoid | Advocacy-appropriate | Strategic rhythm |
| Journalistic | Features: yes | Hard news: avoid | Avoid leads | Attribution-based | Inverted pyramid |
| Creative | Always | Central | Avoid | Personal ("I think") | Voice-driven |

---

## Anti-Patterns Priority by Register

Different registers have different tolerances. Some AI patterns are catastrophic everywhere; others are only wrong in specific contexts.

### ❌ Catastrophic in ALL registers
- Chatbot artifacts (hope this helps, great question)
- Significance inflation (pivotal, groundbreaking, testament)
- Vague attributions (experts say, industry observers)
- Sycophantic openers
- Filler phrases (in order to, due to the fact that)

### ❌ Catastrophic in formal/academic/scientific
- Promotional language
- Generic positive conclusions
- Signposting announcements
- Unsupported superlatives
- Rule of three padding

### ⚠️ Context-dependent
- **Passive voice**: Remove in most registers. KEEP in scientific/academic methods sections.
- **Hedging**: Reduce in informal/political. Maintain in academic/scientific.
- **First person**: Essential in creative. Avoided in hard news. Variable in academic.
- **Formatting bullets**: Remove in journalistic and narrative. OK in professional.
- **Em dashes**: Reduce everywhere, but one per section is fine in creative/professional.

### ✓ Not problems in certain contexts
- Fragments: Fine in informal and creative
- Second person ("you"): Fine in professional and creative, odd in scientific
- Short punchy sentences: Fine in journalistic and informal
- Rhetorical questions: OK in political speeches, bad everywhere else

---

## Handling Edge Cases

### Ambiguous register
When a text genuinely could be multiple registers (e.g., a corporate blog post that's half-informal, half-professional):
→ Pick the dominant one, apply it, note the choice in a one-line aside if helpful.

### Mixed-audience content
Some content addresses multiple audiences (a policy brief that scientists and politicians will both read):
→ Professional register as the baseline; apply academic precision for technical claims, political clarity for recommendations.

### User writing sample conflicts with stated register
User says "write this formally" but their sample is casual:
→ Follow the stated register. The sample shows voice (rhythm, tics), not formality level. Extract voice elements, apply formal register.

### Dialect and regional variation
Political, journalistic, and informal registers vary significantly by country and culture.
→ Look for signals in the original text (spelling, references, idioms). Match the regional variety unless asked otherwise.

### Technical jargon
Never remove technical jargon for accessibility unless explicitly asked.
→ If jargon is correct and audience-appropriate, keep it. If it's jargon used incorrectly (a common AI pattern), correct the usage.

---

## Common Mistakes to Avoid

```
1. Over-cleaning academic writing
   Hedged language in academic/scientific contexts is NOT an AI pattern.
   "The data suggest" is correct academic writing. Don't change it to "The data show."

2. Informalizing everything
   "Natural human writing" is not the same as "informal writing."
   A Supreme Court brief should not have contractions.

3. Removing all structure
   AI overuses bullet lists. But some documents need bullet lists.
   Remove formatting AI patterns, don't destroy document structure.

4. Personality injection in scientific text
   Don't add "voice" to a methods section. It doesn't belong there.
   Clean the AI patterns; don't add a narrator.

5. Changing the substance
   Humanization changes HOW something is said, not WHAT is said.
   If the user's claim is wrong, that's a different task.
```
