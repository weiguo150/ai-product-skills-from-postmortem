---
name: ai-agile-learning-governance
description: Govern fast AI product iteration so speed serves learning instead of performative change. Use for sprint plans, daily builds, changelog-driven execution, executive-response queues, delivery or iteration roadmaps for already-positioned AI products, and cases where visible shipping may be crowding out foundations such as personalization, feedback loops, permissions, audits, evaluation, and long-running reliability. Do not use as the first skill for strategic, product, MVP, executive, or enterprise AI roadmaps unless positioning and user proof are already settled; route those through ai-product-lifecycle-router first.
---

# AI Agile Learning Governance

## Overview

Use this skill when an AI product team is moving quickly and needs to know whether iteration is bringing the product closer to the right problem or merely creating visible change.

The core distinction: real agility means faster learning, calibration, error admission, and resource reallocation. Motion without learning is just busyness.

Do not use this skill as the first stop for strategic AI product roadmapping, MVP-level product planning, executive roadmapping, or enterprise AI product planning. Those need ai-product-lifecycle-router first unless the user explicitly says product direction is already approved and they only need delivery sequencing.

## Minimum Inputs

Proceed only when you have:

- current phase goal
- current iteration or roadmap list
- incoming signal sources
- user evidence or metrics
- deadlines, launch pressure, or executive asks
- known foundation work and known debt

## Clarify Before Proceeding

Ask concise questions if unclear:

- Who defines priority today?
- Which user signal is currently underweighted?
- Which work is visible but shallow?
- Which work is foundational but hard to report?
- What competitor or industry narrative is pressuring the team?
- What human cost is the current rhythm creating?

Do not judge agility by output volume alone.

## Workflow

### 1. Build The Signal Queue

For each incoming request, classify:

- source: user, customer, executive, internal dogfood, competitor, incident, metric, strategy narrative
- affected user segment
- evidence quality
- urgency
- reversibility
- learning value
- relationship to the current phase goal

Ask "agile for whom?" A team is always more agile to some signals than others.

### 2. Split Work Into Three Tracks

Use three explicit lanes:

- Visible change: UI, copy, cards, entry points, screenshots, small rules.
- Learning work: experiments, user research, dogfooding, metrics, evaluation, logs.
- Foundation work: data model, personalization, memory, permissions, audit, feedback loops, failure recovery, architecture.

Keep all three lanes visible in planning and reporting. Do not let foundation work disappear because it cannot be screenshotted today.

### 3. Detect Daily-Build Bias

Flag a plan when it disproportionately rewards:

- things that can ship today
- things that can be screenshotted
- things an executive can inspect at night
- things that fit a changelog
- things that answer a competitor narrative

This bias is not automatically bad, but it must be named because it can bury the work that determines long-term AI product quality.

### 4. Maintain A Debt Ledger

Track AI product debt beyond code:

- user relationship debt
- unclear responsibility flow
- missing feedback loop
- weak personalization or memory
- incomplete permission model
- missing audit trail
- missing failure recovery
- shallow evaluation
- insufficient dogfooding
- architecture patched around demos

For each debt item, record impact, trigger, owner, due date, and the symptom users will eventually feel.

### 5. Connect Every Iteration To Learning

Every sprint or daily build should answer:

- What did we learn?
- Which assumption changed?
- Which user behavior moved?
- Which debt decreased?
- Which wrong direction did we stop?
- Which log, metric, or user signal proves it?

If a shipped change cannot answer any of these, classify it as proof-of-motion rather than learning.

### 6. Protect Foundation Capacity

Reserve capacity for foundational work when the product depends on it. For AI agents and proactive systems, foundation work often includes:

- context retrieval
- preference learning
- role and relationship modeling
- permission boundaries
- audit logs
- state management
- failure recovery
- evaluation sets
- manual override and rollback

Do not defer all of this as "important but not urgent"; that is how AI product debt matures.

### 7. Audit Order, Competition, And Human Cost

For high-pressure AI projects, add three checks:

- Organizational order: whose information stream becomes the highest-priority queue, and whose problems disappear?
- Competitive pressure: which competitor story or market slogan is shaping build order without evidence?
- Human sustainability: which recurring rituals, deadlines, or response expectations are consuming judgment, health, or autonomy?

If speed depends on exhausting the team or bypassing product judgment, mark it as operating debt.

## Output

Return an iteration governance note:

```text
Current phase goal:
Signal queue:
Who the team is agile toward:
Three-lane work split:
Daily-build bias risks:
Organizational order risks:
Competitive-pressure risks:
Human sustainability risks:
AI debt ledger:
Learning questions:
Validation and logging plan:
Decisions to stop:
Decisions to defer:
Decisions to protect:
```

## Validation Checklist

- The plan distinguishes visible, learning, and foundation work.
- It names the dominant signal source and who is underserved.
- It includes a debt ledger beyond code.
- It checks competitor pressure without letting it decide build order.
- It checks team and user human cost.
- It ties each iteration to learning, logs, metrics, or a stopped wrong path.

## Golden Example

Input: "We ship a daily AI build because leadership wants visible progress every night."

Expected handling: preserve the speed advantage but identify which user problems are not entering the queue, reserve capacity for foundations such as feedback loops and permissions, and report progress as learning plus debt reduction, not only screenshots or changelog entries.

## Quality Bar

- Do not equate speed with correctness.
- Do not equate changelog volume with product progress.
- Include observability for new or changed features: logs, metrics, evaluation, and review cadence.
- Prefer architectural patience where future speed depends on foundations.
