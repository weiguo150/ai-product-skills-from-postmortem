---
name: ai-product-lifecycle-router
description: Route broad AI product tasks across the AI product skill bundle. Use when the user asks for an AI product PRD, roadmap, feature review, Agent OS plan, launch review, user research plan, iteration plan, or postmortem and the task may require multiple skills in sequence. This skill decides which specialized skill to use first, what to combine, and which cross-cutting tensions must not be skipped.
---

# AI Product Lifecycle Router

## Overview

Use this skill first for broad AI product work. It prevents a fresh agent from picking one narrow checklist and missing the lifecycle: intent, positioning, workflow design, user proof, iteration governance, agent readiness, and postmortem learning.

## Minimum Inputs

Collect or infer only from provided evidence:

- product or feature idea
- current phase: idea, PRD, design, build, pilot, launch, growth, shrinkage, postmortem
- target users and affected users
- workflow or scenario
- AI capability promised
- stakeholder pressure or deadline
- known evidence: user data, interviews, metrics, incidents, demos, docs

## Clarify Before Proceeding

Ask concise product questions before routing if any of these are unknown:

- primary user or affected user
- current phase
- whether the goal is to create, review, validate, govern, or retrospect
- whether the AI will only advise or also act
- whether there is executive, competitor, launch, or monetization pressure

Do not invent missing users, metrics, or organizational constraints.

## Routing Tree

Start with the user's job:

- New AI product idea, PRD, strategic roadmap, executive roadmap, or enterprise AI product roadmap: use `ai-product-intent-positioning`, then `ai-workflow-design-audit`, then `ai-user-co-creation-research`; add `ai-agent-platform-readiness` if the roadmap promises agents or tool use, and add `ai-agile-learning-governance` only after the product method is clear.
- AI assistant, card, feed, notification, or proactive service review: use `ai-workflow-design-audit`; add `ai-product-intent-positioning` if target users or value are unclear.
- Agent, Agent OS, tool use, cross-system execution, or automation roadmap: use `ai-agent-platform-readiness`; add `ai-workflow-design-audit` for user control and `ai-agile-learning-governance` for build order.
- User research or co-creation plan: use `ai-user-co-creation-research`; add `ai-product-intent-positioning` if the hypothesis is vague.
- Sprint plan, daily build, changelog, delivery roadmap, iteration roadmap, or executive feedback queue for an already-positioned product: use `ai-agile-learning-governance`; add `ai-agent-platform-readiness` when foundations are being deferred.
- Failed launch, project shrinkage, pivot, or retrospective: use `product-postmortem-constants`; pull evidence from all other lenses.
- Broad request such as "make this AI product": chain the full loop: positioning -> workflow audit -> research -> readiness -> agile governance.

When a user says "roadmap", disambiguate before routing:

- Strategic product roadmap: route through the full product loop before delivery planning.
- Iteration or sprint roadmap: route to agile governance after positioning is already settled.
- Agent roadmap: route through readiness before governance.

## Cross-Cutting Tensions

Every routed task must check these source-derived tensions:

- Intent conflict: user value versus product narrative versus organization mission versus business/resource pressure.
- Positioning triangle: broad users, high frequency, and willingness to pay rarely all maximize together.
- Responsibility flow: proactive AI can move obligation from one person to another.
- Co-creation bias: co-creation users may understand context that real users never receive.
- Daily-build bias: visible progress can crowd out foundations.
- Organizational order: who defines urgency, who gets instant response, and whose problems become "important but not urgent".
- Competitive pressure: market narratives can justify direction but cannot decide build order.
- Human sustainability: a product system that burns judgment, health, or autonomy creates hidden debt.

## Output Template

Return:

```text
Task classification:
Current phase:
Recommended skill sequence:
Why this sequence:
Skills to skip:
Missing inputs to ask:
Cross-cutting tensions to inspect:
Expected deliverables:
Validation plan:
```

## Validation Checklist

- The route names at least one specialized skill.
- Broad tasks include more than one skill when needed.
- Missing critical inputs are asked instead of invented.
- Organizational order, competition, and human sustainability are considered when the task is strategic, high-pressure, or retrospective.
- The output tells the user what will be produced at the end of the sequence.

## Golden Example

User asks: "Help me write a PRD for an enterprise AI assistant that reads messages, makes tasks, and can later become Agent OS."

Expected route:

- Start with `ai-product-intent-positioning` to clarify primary user, scenario, value, and tradeoffs.
- Use `ai-workflow-design-audit` to test read state, responsibility, user control, and hidden cost.
- Use `ai-user-co-creation-research` to validate current behavior and commitments.
- Use `ai-agent-platform-readiness` before promising cross-system execution.
- Use `ai-agile-learning-governance` to separate visible MVP changes from foundation work.

Do not start by writing UI requirements or agent architecture before the primary user, workflow cost, and readiness level are clear.

## Negative Routing Example

User asks: "Make an enterprise AI assistant roadmap for leadership."

Expected route: treat this as a strategic product roadmap, not a sprint plan. Use positioning, workflow audit, user research, agent readiness, then agile governance. Ask whether the roadmap is meant to decide product direction or only sequence already-approved work.

User asks: "Turn these approved Q3 AI tasks into a weekly delivery roadmap."

Expected route: treat this as an iteration roadmap. Use agile governance, and only loop back to positioning if approved tasks reveal unresolved product contradictions.
