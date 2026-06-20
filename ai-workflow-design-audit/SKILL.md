---
name: ai-workflow-design-audit
description: Audit AI assistant, agent, feed, card, notification, summarization, automation, or proactive-service designs for workflow fit, user control, hidden costs, responsibility transfer, and failure handling. Use before launch, during PRD review, after user complaints, or when an AI design looks impressive but may disturb real work.
---

# AI Workflow Design Audit

## Overview

Use this skill to review whether an AI workflow helps users master their work or makes work master the user. The audit focuses on responsibility, control, and hidden costs rather than visual polish.

## Minimum Inputs

Proceed only when you have:

- proposed AI workflow or feature
- original non-AI workflow
- user roles affected
- AI trigger and action
- consequences of the AI action
- launch context or decision needed

## Clarify Before Proceeding

Ask concise questions before auditing if unclear:

- What does the AI do automatically versus suggest?
- Who benefits from the action and who absorbs the cost?
- Can users preview, confirm, undo, turn off, or tune it?
- What state changes can create obligation, such as read, assigned, escalated, sent, approved, or deleted?
- What failure would make users stop trusting it?

Do not assume a proactive workflow is good because it feels efficient.

## Workflow

### 1. Reconstruct The Original Workflow

Before judging the AI design, describe the pre-AI workflow:

- where the work currently starts
- what the user notices first
- what they decide manually
- what context they rely on
- which actions create social, operational, or compliance consequences
- which users benefit and which users absorb the cost

Do not assume a workflow is inefficient just because it looks manual. Manual steps often protect control, timing, or accountability.

### 2. Map The AI Intervention

Describe exactly what the AI changes:

- trigger: when the AI appears or acts
- surface: card, feed, chat, button, notification, inbox, dashboard, background job
- action: summarize, rank, remind, mark read, draft, execute, escalate, hide, create
- default: opt-in, opt-out, forced, configurable
- model basis: what data, context, rules, or confidence signals drive the action
- fallback: what happens when the AI is wrong or uncertain

### 3. Audit Responsibility Flow

For each AI action, ask:

- Who gains certainty?
- Who loses choice?
- Who is made accountable after the AI acts?
- Who pays for false positives, false negatives, delay, or overreach?
- Can the affected user preview, confirm, undo, mute, tune, or explain the action?
- Does the AI change read state, urgency, visibility, ownership, or obligation?

Treat responsibility transfer as a product decision, not an implementation detail.

### 4. Audit Hidden User Costs

List the costs users may silently reject:

- attention cost
- migration cost from old paths
- psychological safety cost
- interruption cost
- social pressure cost
- permission and privacy cost
- trust repair cost after an incorrect action
- token, latency, or waiting cost
- cost of explaining the AI to colleagues or customers

Many users reject the unspoken cost, not the spoken value proposition.

### 5. Check Control Rights

Every proactive AI workflow should answer:

- Can users understand why this appeared?
- Can users correct the AI?
- Can users set personal or role-based preferences?
- Can users turn off a module without losing unrelated value?
- Can users preserve their existing workflow until trust is earned?
- Can admins and end users have different controls where needed?

Prefer gradual learning and configuration over one hard global rule when importance varies by role.

### 6. Decide Positive Work Or Negative Work

Score the design:

- Positive work: the AI reduces search, memory, coordination, or decision burden while preserving control.
- Neutral work: the AI repackages existing workflow without meaningful behavior change.
- Negative work: the AI creates new obligations, risks, interruptions, or trust loss while claiming efficiency.

Recommend changes only after naming which category the current design falls into.

## Output

Return an audit note with:

```text
Original workflow:
AI intervention:
Affected roles:
Responsibility-flow changes:
Hidden user costs:
Control-right gaps:
Failure and recovery gaps:
Positive / neutral / negative work judgment:
Launch blockers:
Safer experiment or redesign:
```

## Validation Checklist

- The audit maps the original workflow before judging the AI version.
- It names who gains certainty and who loses control.
- It identifies at least one hidden user cost or states why none applies.
- It checks preview, confirm, undo, disable, tune, and feedback rights.
- It distinguishes workflow value from engagement or visual novelty.
- It gives a launch decision or safer experiment.

## Golden Example

Input: "AI will show message cards and mark them read when the user sees them."

Expected handling: flag read state as a responsibility transfer. The audit should ask whether the recipient chose to accept the obligation, whether senders can tell where read happened, whether users can preview without marking read, and whether the product helps the user control work or forces work onto the user earlier.

## Quality Bar

- Do not praise a design for feeling "AI-native" unless it improves the real workflow.
- Do not treat engagement, exposure, or clicks as proof of workflow value.
- Prefer fewer actions with higher trust over more proactive actions with weak control.
