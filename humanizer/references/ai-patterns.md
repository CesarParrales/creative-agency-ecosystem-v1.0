# AI Patterns Catalog — 29 Documented Tells

Full reference for Step 1 of the humanization process. Based on Wikipedia's "Signs of AI writing" (WikiProject AI Cleanup) with additions from observed LLM outputs.

---

## CONTENT PATTERNS

### 1. Significance Inflation
**Trigger words**: stands/serves as, testament, vital/crucial/pivotal role, underscores/highlights its importance, reflects broader, symbolizing its enduring, contributing to, setting the stage for, marking/shaping the, represents a shift, key turning point, evolving landscape, indelible mark

**What it is**: Inflating the importance of ordinary things by claiming they "represent" or "mark" broader trends.

```
Before: The Statistical Institute was established in 1989, marking a pivotal moment in the evolution of regional statistics, contributing to the broader movement to decentralize governance.
After:  The Statistical Institute was established in 1989 to publish regional data independently of the national office.
```

### 2. Notability Overstatement
**Trigger words**: independent coverage, local/national/regional media, active social media presence, featured in X, Y, and Z

```
Before: Her views have been cited in The New York Times, BBC, and the Financial Times. She maintains an active social media presence.
After:  In a 2024 New York Times interview, she argued that AI regulation should focus on outcomes.
```

### 3. Superficial -ing Phrase Stacking
**Trigger words**: highlighting..., underscoring..., emphasizing..., ensuring..., reflecting..., symbolizing..., contributing to..., cultivating..., fostering..., showcasing...

Tacking present-participle phrases onto sentences to fake depth.

```
Before: The temple uses blue, green, and gold, symbolizing Texas bluebonnets, reflecting the community's deep connection to the land.
After:  The temple uses blue, green, and gold. The architect said the colors reference local wildflowers and the Gulf coast.
```

### 4. Promotional Language
**Trigger words**: boasts, vibrant, rich (figurative), profound, enhancing its, showcasing, exemplifies, commitment to, nestled, in the heart of, groundbreaking, renowned, breathtaking, must-visit, stunning

```
Before: Nestled within the breathtaking region of Gonder, Alamata Raya Kobo stands as a vibrant town with a rich cultural heritage.
After:  Alamata Raya Kobo is a town in Ethiopia's Gonder region, known for its weekly market and 18th-century church.
```

### 5. Vague Attributions
**Trigger words**: Industry reports, Observers have cited, Experts argue, Some critics argue, several sources, research suggests (without naming it)

```
Before: Experts believe the river plays a crucial role in the regional ecosystem.
After:  The river supports several endemic fish species, according to a 2019 survey by the Chinese Academy of Sciences.
```

### 6. Formulaic Challenges/Prospects Sections
**Trigger words**: Despite its [success], faces challenges typical of..., Despite these challenges, Future Outlook, Challenges and Legacy

```
Before: Despite its prosperity, Korattur faces challenges typical of urban areas. Despite these challenges, it continues to thrive.
After:  Traffic congestion increased after 2015 when three new IT parks opened.
```

---

## LANGUAGE & GRAMMAR PATTERNS

### 7. AI Vocabulary Words
Words statistically overrepresented in post-2023 AI text:

**High-risk**: actually, additionally, align with, crucial, delve, emphasizing, enduring, enhance, fostering, garner, highlight (verb), interplay, intricate/intricacies, key (adjective), landscape (abstract), pivotal, showcase, tapestry (abstract), testament, underscore (verb), valuable, vibrant

```
Before: Additionally, an enduring testament to Italian influence is the widespread adoption of pasta in the culinary landscape, showcasing how these dishes have integrated.
After:  Pasta dishes, introduced during Italian colonization, remain common in the south.
```

### 8. Copula Avoidance
**Trigger words**: serves as, stands as, marks, represents (instead of "is"), boasts, features, offers (instead of "has")

```
Before: Gallery 825 serves as LAAA's exhibition space. The gallery features four spaces and boasts 3,000 square feet.
After:  Gallery 825 is LAAA's exhibition space. The gallery has four rooms totaling 3,000 square feet.
```

### 9. Negative Parallelisms
**Trigger structure**: "It's not just X; it's Y" / "Not only X but Y" / Tailing negation fragments ("no guessing", "no wasted motion")

```
Before: It's not just about autocomplete; it's about unlocking creativity at scale.
After:  It speeds up boilerplate, not creative decisions.

Before: The options come from the selected item, no guessing.
After:  The options come from the selected item without forcing the user to guess.
```

### 10. Rule of Three Overuse
Groups of three ideas where two or one would be more natural.

```
Before: The event features keynote sessions, panel discussions, and networking opportunities.
After:  The event has talks and time for informal networking.
```

### 11. Elegant Variation (Synonym Cycling)
Substituting synonyms to avoid repeating a word when repetition would be clearer.

```
Before: The protagonist faces challenges. The main character must overcome obstacles. The central figure triumphs.
After:  The protagonist faces many challenges but eventually triumphs.
```

### 12. False Ranges
"From X to Y" where X and Y aren't on a meaningful scale.

```
Before: Our journey has taken us from the singularity of the Big Bang to the grand cosmic web, from the birth of stars to dark matter.
After:  The book covers the Big Bang, star formation, and current theories about dark matter.
```

### 13. Passive Voice / Subjectless Fragments
Hiding the actor. (Note: passive voice is appropriate in scientific writing — see register files.)

```
Before: No configuration file needed. The results are preserved automatically.
After:  You don't need a configuration file. The system saves the results automatically.
```

---

## STYLE PATTERNS

### 14. Em Dash Overuse
More than one em dash per paragraph is usually too many. Most can be replaced with commas, periods, or parentheses.

```
Before: The term is promoted by Dutch institutions—not by the people themselves. You don't say "Netherlands, Europe"—yet this mislabeling continues—even in official documents.
After:  The term is promoted by Dutch institutions, not by the people themselves. You don't say "Netherlands, Europe," yet the mislabeling continues in official documents.
```

### 15. Bold Overuse
Bolding phrases mechanically rather than for genuine emphasis.

```
Before: It blends **OKRs**, **KPIs**, and **the Business Model Canvas (BMC)**.
After:  It blends OKRs, KPIs, and the Business Model Canvas.
```

### 16. Inline-Header Bullet Lists
Bullet points with bolded headers followed by colons that can become prose.

```
Before: • **Speed:** Code generation is faster. • **Quality:** Output is improved. • **Adoption:** Usage is growing.
After:  The update makes code generation faster, improves output quality, and has seen growing adoption.
```

### 17. Title Case in Headings
Capitalizing all main words in headings unnecessarily.

```
Before: ## Strategic Negotiations And Global Partnerships
After:  ## Strategic negotiations and global partnerships
```

### 18. Decorative Emojis
Emojis in headings, bullet points, or formal text.

```
Before: 🚀 **Launch Phase:** The product launches in Q3. 💡 **Key Insight:** Users prefer simplicity.
After:  The product launches in Q3. User research showed a preference for simplicity.
```

### 19. Curly Quotation Marks
Using "smart quotes" instead of straight quotes.

---

## COMMUNICATION PATTERNS

### 20. Chatbot Artifacts
Phrases from conversational AI that leak into published content.

**Trigger words**: I hope this helps, Of course!, Certainly!, You're absolutely right!, Would you like..., let me know if, here is a...

```
Before: Here is an overview of the French Revolution. I hope this helps! Let me know if you'd like me to expand.
After:  The French Revolution began in 1789 when financial crisis and food shortages led to widespread unrest.
```

### 21. Knowledge-Cutoff Disclaimers
```
Before: While specific details are not extensively documented in readily available sources, it appears to have been established in the 1990s.
After:  The company was founded in 1994, according to its registration documents.
```

### 22. Sycophantic Tone
```
Before: Great question! You're absolutely right that this is complex.
After:  [Remove entirely, or: "The economic factors you mentioned are relevant here."]
```

---

## FILLER & HEDGING

### 23. Filler Phrases
```
"In order to achieve this" → "To achieve this"
"Due to the fact that" → "Because"
"At this point in time" → "Now"
"Has the ability to" → "Can"
"It is important to note that" → [Delete the phrase, keep the claim]
```

### 24. Excessive Hedging
```
Before: It could potentially possibly be argued that the policy might have some effect.
After:  The policy may affect outcomes.
```

### 25. Generic Positive Conclusions
```
Before: The future looks bright. Exciting times lie ahead as they continue their journey toward excellence.
After:  The company plans to open two more locations next year.
```

### 26. Hyphenated Word Pair Uniformity
Humans hyphenate inconsistently. AI hyphenates perfectly every time.

**Over-hyphenated**: third-party, cross-functional, client-facing, data-driven, decision-making, well-known, high-quality, real-time, long-term, end-to-end

Remove hyphens from common compound modifiers used as adjectives. Keep them when genuinely needed for clarity.

### 27. Persuasive Authority Tropes
```
Before: The real question is whether teams can adapt. At its core, what really matters is readiness.
After:  The question is whether teams can adapt. That mostly depends on habits, not technology.
```

**Trigger words**: The real question is, at its core, in reality, what really matters, fundamentally, the deeper issue, the heart of the matter

### 28. Signposting Announcements
```
Before: Let's dive into how caching works. Here's what you need to know.
After:  Next.js caches data at multiple layers.
```

**Trigger words**: Let's dive in, let's explore, let's break this down, here's what you need to know, without further ado

### 29. Fragmented Headers
A heading followed by a one-line restatement of the heading before the real content.

```
Before: ## Performance
        Speed matters.
        When users hit a slow page, they leave.

After:  ## Performance
        When users hit a slow page, they leave.
```
