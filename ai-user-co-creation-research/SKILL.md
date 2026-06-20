---
name: ai-user-co-creation-research
description: Plan, run, and synthesize AI product user research and co-creation interviews that reveal real behavior, costs, commitments, and workflow structure. Use when validating an AI product hypothesis, preparing customer interviews, interpreting polite feedback, distinguishing co-creation users from real users, or applying Mom Test style questioning.
---

# AI User Co-Creation Research

## Overview

Use this skill to avoid false validation. The goal is to learn what users actually do, what they pay in money, time, attention, migration, authorization, or risk, and what commitments they will make.

## Minimum Inputs

Proceed only when you have:

- hypothesis to validate
- target user segment
- current workflow assumption
- expected behavior change
- desired commitment or decision
- interview context: co-creation, internal test, sales call, support call, or real usage

## Clarify Before Proceeding

Ask before designing research if unclear:

- Which user role are we validating: buyer, admin, operator, manager, recipient, or affected non-user?
- What behavior would count as real validation?
- What current cost does the user already pay?
- What commitment can the user realistically make?
- What off-target segment might reveal a stronger product opportunity?

Do not write questions that ask users to predict future liking or usage.

## Workflow

### 1. Define The Hypothesis

Write the hypothesis in this form:

- User role:
- Situation:
- Current workaround:
- Current cost:
- AI value promised:
- Behavior change expected:
- Commitment needed:

If the expected commitment is unclear, the interview cannot validate demand.

### 2. Segment The People In The System

For enterprise AI products, separate:

- buyer
- admin
- daily user
- affected non-user
- manager or sender
- recipient or executor
- customer-facing operator
- executive or extreme power user

Do not let one powerful user's workflow stand in for everyone. Extreme users are valuable, but they are not the average path.

### 3. Distinguish Co-Creation From Reality

Before trusting feedback, identify the test setting:

- Co-creation user: has context, relationship, patience, and sunk cost.
- Internal tester: may understand the team's intent and forgive rough edges.
- Real user: sees only the product, not the team story.
- Market user: may have no obligation to try, forgive, or explain.

Mark which feedback may be inflated by relationship, explanation, or special service.

### 4. Ask For Past Behavior, Not Future Praise

Use these question types:

- "Walk me through the last time this happened."
- "What did you do next?"
- "Who was involved?"
- "How much time, money, attention, or risk did it cost?"
- "What did you try before?"
- "What broke or got ignored?"
- "What would need to happen for you to switch?"
- "Who else must approve or tolerate this?"

Avoid:

- "Do you like this idea?"
- "Would you use this?"
- "Would you pay for this?"
- "Is this useful?"

Compliments are not evidence.

### 5. Look For Real Signals

Classify each signal:

- Weak: praise, curiosity, vague interest, feature suggestions without cost.
- Medium: detailed workflow disclosure, repeated pain, concrete workaround, named blocker.
- Strong: time commitment, pilot agreement, decision-maker intro, workflow data access, budget discussion, signed intent, or explicit refusal with a clear reason.

Every conversation should produce at least one new fact, one commitment or rejection, and one next action.

### 5.5 Watch For Unexpected Segment Truth

If a non-target segment shows stronger pain, higher commitment, or more natural adoption, do not dismiss it as noise. Decide whether:

- the original target user is invalidated
- the product should pivot to the unexpected segment
- the use case should split into two products or phases
- the design works only for a narrower role than originally claimed

Unexpected adoption can be a product clue, not a research error.

### 6. Record Immediately

Within minutes of the conversation, record:

- facts heard
- exact workflow steps
- observed costs
- emotional intensity
- direct commitments
- decision makers and blockers
- contradictions
- open follow-up questions

Share notes with the team to reduce individual interpretation bias.

## Interview Prompt Template

Use or adapt this prompt in English when asking an AI assistant to prepare interview questions:

```text
Help me design a Mom Test style interview for an AI product hypothesis.
Product hypothesis: [describe]
Target user role: [role]
Current workflow I believe exists: [workflow]
What I need to learn: past behavior, current costs, workarounds, decision makers, switching constraints, and real commitments.
Avoid questions about whether they like my idea or would use the product.
Return a 20-minute interview guide with opening, past-behavior questions, follow-ups, commitment asks, and a note-taking table.
```

## Output

Return:

```text
Research goal:
Hypothesis:
User segment map:
Interview guide:
Questions to avoid:
Signal strength rubric:
Commitment ask:
Unexpected segment watchlist:
Unexpected segment decision: pivot / split phase / keep target / collect more evidence:
Note-taking template:
Synthesis plan:
Decisions this research can answer:
Decisions this research cannot answer:
```

## Validation Checklist

- Questions ask about past behavior, current cost, and concrete workflow.
- The plan separates buyer, user, admin, and affected non-user where relevant.
- The plan distinguishes co-creation feedback from real usage.
- It defines what counts as commitment, rejection, and ambiguous non-evidence.
- It includes a rule for unexpected stronger segments.
- It requires notes soon after the conversation.

## Golden Example

Input: "Customers said our AI assistant is interesting. Can we count that as validation?"

Expected handling: classify praise as weak evidence, ask what those customers currently do, whether they gave time, workflow access, budget, decision-maker introduction, or a pilot commitment, and check whether another segment showed stronger behavior than the intended target.

## Quality Bar

- Treat "this is interesting" as non-evidence.
- Treat refusal as useful evidence when the reason is clear.
- Do not hide behind "users cannot say what they want"; ask what they already did.
