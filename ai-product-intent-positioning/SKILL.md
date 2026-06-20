---
name: ai-product-intent-positioning
description: Clarify AI product intent, target users, usage scenarios, value proposition, competitive advantage, stage goals, and MVP tradeoffs before PRD, design, or build work. Use when shaping an AI product idea, diagnosing scattered scope, resolving conflicting stakeholder goals, choosing what to build first, or turning a broad AI vision into a focused product brief.
---

# AI Product Intent Positioning

## Overview

Use this skill before writing a PRD or designing a feature. It turns a broad AI product vision into a narrow positioning brief with one primary intent, explicit tradeoffs, and validation questions.

The core warning: an AI product with many equal intents becomes greedy and anxious. Make the main intent explicit before scope, metrics, or design harden around it.

## Minimum Inputs

Proceed only when you have, or can ask for:

- product or feature idea
- expected user or buyer
- usage scenario
- AI capability being promised
- current phase and decision needed
- known business or organization pressure
- evidence already available

## Clarify Before Proceeding

Ask concise product questions if any of these are missing:

- Who is the primary user and who is explicitly not the user?
- What current behavior or workaround proves the problem exists?
- What must the user pay: money, time, attention, migration, authorization, or risk?
- Which intent wins if user value conflicts with launch story or monetization?
- What is the current phase goal and non-goal?

Do not invent market size, user behavior, or willingness to pay.

## Workflow

### 1. Map Intent Layers

Separate the product's motivations into layers:

- User intent: the real problem, burden, or workflow cost to reduce.
- Product intent: the platform or product shape the team wants to create.
- Organization intent: strategic narrative, morale, leadership, or market positioning needs.
- Business intent: monetization, token consumption, upsell, retention, or coverage goals.

For each layer, write:

- owner or stakeholder
- evidence that this intent is real
- expected user behavior change
- cost imposed on users or the team
- conflict with other intent layers

Do not collapse these layers into one sentence. The conflicts between them are often the product problem.

### 2. Choose One Primary Intent

Name the one intent that should win when tradeoffs appear. If stakeholders refuse to choose, produce a risk note instead of pretending the product is aligned.

Use this decision frame:

- Does this solve an unsolved concrete problem?
- Does this improve efficiency for an existing problem?
- Does this serve a specific user group?
- Does this promote a concept or narrative?
- Does this sell or consume a resource?

Prefer concrete user problems over narrative or resource-driven goals unless the user explicitly confirms a different strategy.

### 3. Answer The Four Positioning Questions

Create a positioning table:

| Question | Required answer |
| --- | --- |
| For whom? | Target users, excluded users, roles, industries, habits, scale |
| Where used? | Trigger moment, workflow location, frequency, device, context |
| What problem? | Pain, current workaround, current cost in time, money, attention, risk |
| Why us? | Durable advantage from context, data, permissions, workflow integration, trust, or distribution |

The answer should be clear enough to compress into one product sentence.

### 4. Test The Impossible Triangle

Check whether the product is trying to maximize incompatible goals:

- Broad user base
- High-frequency behavior
- Willingness to pay

Add any local constraints such as model cost, executive narrative, compliance, or content consumption. If the same surface must satisfy all goals, flag the narrow intersection and propose a stage order.

### 5. Convert Vision Into Stage Goals

For the current phase, define:

- the single user behavior to earn
- the one metric that indicates progress
- the main non-goal
- the largest contradiction being deferred
- the kill or pivot signal

Do not let launch slogans become phase goals. A slogan can inspire, but it does not decide what to build first.

## Output

Return this concise positioning brief:

```text
One-line positioning:
Primary intent:
Intent conflict ledger:
Target users:
Non-target users:
Core scenario:
Current workaround and cost:
Durable advantage:
Impossible triangle assessment:
Current stage goal:
Non-goals:
Open product decisions:
Validation questions:
```

## Validation Checklist

- The brief chooses one primary intent.
- It names at least one excluded user, scenario, or goal.
- It explains the current workaround and cost.
- It checks broad users, frequency, and willingness to pay as a tension.
- It separates user value from organization narrative or business pressure.
- It does not proceed to solution details while positioning is incoherent.

## Golden Example

Input: "We want an AI work homepage that summarizes messages, meetings, and tasks for everyone."

Expected handling: ask who "everyone" means, whether the first goal is daily usage, paid value, or strategic AI entry, and whether the product is helping users finish work or only making work visible. The output should narrow to a phase goal such as "help customer-facing operators catch important customer replies without scanning every group" rather than accepting a universal homepage as the MVP.

## Quality Bar

- State assumptions as assumptions.
- Ask product-level questions when a primary intent, target user, or stage goal is missing.
- Do not recommend implementation until positioning is coherent.
- Keep the answer grounded in user behavior, not AI novelty.
