---
name: full-stack-marketing
version: 1.0.0
description: >
  Full-spectrum marketing skill — strategy through execution — for any product, service, or category. Covers: brand strategy, positioning, campaign planning, audience analysis, channel strategy, launch planning, copywriting, CRO, SEO, email marketing, paid ads, content strategy, social media, analytics, pricing, retention, and sales enablement. Use for ANY marketing task regardless of category: physical goods (FMCG, durables, food, fashion, real estate, automotive), services (financial, healthcare, education, consulting), experiences (tourism, hospitality, events), digital products (SaaS, apps, content), B2B (industrial, commodities, enterprise tech), and frontier categories (space tourism, novel biotech). Triggers include: "how do I market this", "write copy for", "optimize this page", "what channels should I use", "help me position", "write an email", "marketing plan", "launch strategy", "increase conversions", "SEO audit", "what's my strategy", or any marketing request from any category.
---

# Full-Stack Marketing — Strategy Through Execution

This skill covers the complete marketing stack: from discovering the human truth that drives a category, to writing the headline that converts. No gaps between strategy and execution. No category left behind.

---

## Architecture

```
LAYER 1 — FOUNDATION (always load first)
  product-context.md         → What are we marketing? Category diagnosis.
  
LAYER 2 — STRATEGY (load when defining direction)
  strategy/01-audience.md    → Who, demand type, decision unit, journey
  strategy/02-positioning.md → Where to compete, what to own
  strategy/03-insight.md     → Human truth, creative tension
  strategy/04-communication.md → What to say, message architecture
  strategy/05-channels.md    → Where to reach them, budget allocation

LAYER 3 — EXECUTION (load for specific deliverables)
  execution/copy.md          → Website, landing pages, headlines, CTAs
  execution/email.md         → Email sequences, drip, lifecycle
  execution/cro.md           → Conversion optimization, forms, onboarding
  execution/seo.md           → Organic search, content, AI search (AEO/GEO)
  execution/paid.md          → Ads, ad creative, paid social
  execution/content.md       → Content strategy, editorial, social media
  execution/launch.md        → Go-to-market, launch planning
  execution/retention.md     → Churn prevention, loyalty, referrals
  execution/analytics.md     → Measurement, attribution, KPIs
  execution/sales.md         → Sales enablement, pricing, revops
  execution/research.md      → Customer research, competitor analysis
```

---

## Step 0 — Intake protocol (always run first)

Read what the user provides. Identify what's missing. Ask maximum 4 questions before proceeding — prioritize by impact on the task.

### The minimum viable context

```
PRODUCT / OFFER
  □ What is it? Physical description or functional definition.
  □ What does it do for the person who uses it? (Functional + emotional)
  □ Price point and purchase frequency
  □ New product or existing? Where in its lifecycle?

MARKET & CATEGORY
  □ What category does it belong to? (See category map in product-context.md)
  □ Geography: which country, region, city?
  □ Who are the main competitors and what do they say?

AUDIENCE
  □ Who buys it today? Who should buy it?
  □ What drives the purchase — rational or emotional?
  □ Decision speed: seconds / days / weeks / months?

OBJECTIVE
  □ What ONE thing needs to change? (awareness / consideration / purchase / loyalty)
  □ What does success look like in 90 days?
  □ Budget order of magnitude?
```

---

## Operating mode — how this skill routes

When a request comes in, identify the primary need and load the relevant layer:

```
"Help me position my brand"          → STRATEGY: strategy/02-positioning.md
"What's the insight for this brief"  → STRATEGY: strategy/03-insight.md
"Write copy for my landing page"     → EXECUTION: execution/copy.md
"Set up an email drip sequence"      → EXECUTION: execution/email.md
"Optimize my signup flow"            → EXECUTION: execution/cro.md
"Audit my SEO"                       → EXECUTION: execution/seo.md
"Plan a launch"                      → EXECUTION: execution/launch.md
"Reduce churn"                       → EXECUTION: execution/retention.md
"What channels should I use"         → STRATEGY: strategy/05-channels.md
"Research my competitor"             → EXECUTION: execution/research.md
"Build a marketing plan"             → STRATEGY: All strategy files
"Set up analytics"                   → EXECUTION: execution/analytics.md
"Help me price this"                 → EXECUTION: execution/sales.md
"Create social content"              → EXECUTION: execution/content.md
```

For complex requests requiring strategy + execution: load foundation + relevant strategy files first, then execution.

---

## Non-negotiables

```
1. Always start from the product truth — marketing can't fix a bad product
2. Never default to "build a funnel" — that's one solution for one category
3. Always ask: who is actually making this decision?
4. Insight before execution — knowing WHAT to say before HOW
5. Category context determines everything — a commodity playbook kills a luxury brand
6. Measurement defined before campaign starts — not after
```

---

## What this skill covers that standard digital marketing skills miss

```
✓ Physical goods categories: FMCG, real estate, automotive, fashion, food
✓ Offline channels: TV, radio, OOH, print, events, direct mail, field sales
✓ B2B categories: industrial, commodities, enterprise, professional services
✓ Experiential categories: tourism, hospitality, entertainment
✓ Frontier categories: space tourism, novel biotech, emerging markets
✓ Non-digital audiences: older demographics, rural markets, developing economies
✓ Commodity marketing with premium potential
✓ The 60/40 brand/activation budget principle (Binet & Field)
✓ Long-term brand equity vs. short-term conversion balance
✓ Cultural context and geographic market differences
```
