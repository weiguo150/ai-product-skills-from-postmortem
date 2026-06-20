---
name: ai-agent-platform-readiness
description: Assess whether an AI agent, Agent OS, proactive assistant, cross-system execution feature, or AI work entry point is ready to build, pilot, or launch. Use when a roadmap promises agents, workflow automation, tool use, personalization, long-running tasks, or platform-level AI before foundations such as context, permissions, audit, evaluation, state, and recovery are proven.
---

# AI Agent Platform Readiness

## Overview

Use this skill to prevent future-looking AI platform promises from outrunning the product foundation. Build one reliable agent job before declaring an agent platform.

## Minimum Inputs

Proceed only when you have:

- agent job or workflow
- tools or systems involved
- data and context sources
- read/write permissions
- user confirmation requirements
- failure impact
- launch or pilot decision needed

## Clarify Before Proceeding

Ask before scoring readiness if unclear:

- What exact job will the agent complete?
- Is the agent advising, drafting, or executing?
- Which action can cause user, customer, financial, compliance, or workflow harm?
- What logs, audits, and recovery paths exist?
- What success threshold blocks or permits launch?

Do not label a roadmap "platform" when only a demo or single job exists.

## Readiness Levels

- Level 0: Demo. The concept can be shown but does not reliably solve a real job. Evidence gate: demo examples only; no launch.
- Level 1: Single job. One narrow workflow succeeds with human review. Evidence gate: named job, sample set, human confirmation, known failure modes.
- Level 2: Trusted workflow. Context, permissions, logs, errors, and user controls are stable for repeated use. Evidence gate: repeated dogfood or pilot success, audit logs, correction path, latency and cost bounds.
- Level 3: Cross-system action. The agent can safely act across tools with audit, state, rollback, and failure handling. Evidence gate: permission model, idempotent retries, rollback or compensation, partial-failure handling, incident review path.
- Level 4: Platform. Multiple agents or workflows can compose without losing accountability, observability, or user control. Evidence gate: composition rules, shared state, cross-agent audit, evaluation suite, operator controls, platform runbook.

Do not call a product Level 4 if Level 1 or 2 foundations are missing.

Use quantitative gates where the team has enough data. Example gates:

- sample size and scenario coverage
- task success rate and severity-weighted failure rate
- false action rate and false omission rate
- human override or correction rate
- p95 latency and cost per successful task
- timeout, retry, and partial-failure rates
- audit completeness rate
- rollback or compensation success rate
- user trust or repeat-use threshold after failures

If no numbers exist, mark the readiness level as provisional and require a pilot measurement plan.

## Checklist

### 1. Job Clarity

- What exact job will the agent complete?
- Who currently does it?
- What inputs are required?
- What output is accepted?
- What human decision remains?
- What is out of scope?

### 2. Context And Data

- Which data sources are required?
- Is the context fresh enough?
- Are user, role, group, project, and history relationships understood?
- What context is unavailable or unreliable?
- How does the agent cite or expose its basis?

### 3. Permission And Trust

- What can the agent read?
- What can it write or trigger?
- Who authorized the action?
- Which actions require confirmation?
- What privacy, compliance, or customer-data boundaries apply?

### 4. State And Recovery

- Is the task short-running or long-running?
- Where is state stored?
- What happens on timeout, partial failure, duplicated action, or tool error?
- Can the user inspect progress?
- Can the system retry safely?
- Can the user undo or stop it?

### 5. Evaluation And Dogfooding

- What examples prove success?
- What adversarial cases prove safety?
- What logs show reasoning basis, tool calls, outcomes, latency, and failure mode?
- Who dogfoods it under real workload?
- What threshold blocks launch?

### 6. Feedback And Personalization

- Can users correct ranking, importance, tone, or action rules?
- Does the product learn preferences safely?
- Can users configure or disable proactive behavior?
- Is feedback used to improve the workflow, not just collected?

## Readiness Decision

Return one of:

- Build narrow pilot
- Fix foundations before build
- Ship with human confirmation only
- Keep as demo
- Stop or re-scope

## Output

Return:

```text
Readiness level:
Evidence supporting this level:
Evidence missing for the next level:
Blocking gaps:
Non-blocking risks:
Minimum reliable job definition:
Required permissions and audits:
Required logs and evaluations:
Quantitative gates or pilot measurement plan:
Launch guardrails:
Decision: build pilot / fix foundations / ship with confirmation / keep demo / stop:
```

## Validation Checklist

- The score is backed by evidence, not ambition.
- The job is narrow enough to evaluate.
- Read, write, confirm, undo, and audit rights are explicit.
- Failure recovery covers timeout, duplicate action, partial success, and tool error.
- Logs include inputs, context references, tool calls, outcomes, latency, cost, and failure mode.
- The decision does not promise platform behavior before lower levels pass.

## Golden Example

Input: "We want Agent OS where agents can read messages, create tasks, schedule meetings, and coordinate with each other."

Expected handling: classify as Level 0 or Level 1 until one narrow job works reliably, then require context access, permission, audit, state, recovery, evaluation, and user controls before cross-system or multi-agent launch claims.

## Quality Bar

- Industry narrative can justify the direction, not the build order.
- A futuristic surface is not a foundation.
- Cross-system execution requires permission, audit, state, and recovery before scale.
- If the team cannot explain why the agent made a decision, the user should not be forced to trust it.
