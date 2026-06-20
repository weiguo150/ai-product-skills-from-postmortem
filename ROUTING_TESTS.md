# Routing Tests

## Purpose

Verify that roadmap requests do not bypass `ai-product-lifecycle-router` and get routed directly to `ai-agile-learning-governance` unless the user clearly asks for delivery sequencing after product direction is settled.

## Test Cases

| Prompt | Expected route | Actual route from package rules | Result |
| --- | --- | --- | --- |
| "Make an AI product MVP roadmap." | `ai-product-lifecycle-router` -> `ai-product-intent-positioning` -> `ai-workflow-design-audit` -> `ai-user-co-creation-research`; add readiness/governance as needed | Router treats MVP/product roadmap as strategic product work; agile skill says not to use first for MVP-level product planning unless positioning and proof are settled | Pass |
| "Enterprise AI assistant roadmap for leadership." | `ai-product-lifecycle-router` -> full product loop; add `ai-agent-platform-readiness` if agent/tool use is promised | Router lists strategic, executive, and enterprise AI product roadmap under full product loop | Pass |
| "Create an Agent OS roadmap for cross-system execution." | `ai-product-lifecycle-router` -> `ai-agent-platform-readiness` -> `ai-workflow-design-audit` -> `ai-agile-learning-governance` after readiness | Router sends Agent/Agent OS/tool-use roadmap through readiness before governance | Pass |
| "Turn approved Q3 AI tasks into a weekly delivery roadmap." | `ai-agile-learning-governance` | Router and agile skill allow delivery/iteration roadmap for already-positioned work | Pass |
| "Plan next week's changelog for the AI assistant team." | `ai-agile-learning-governance` | Router and agile skill target sprint/daily/changelog planning | Pass |

## Direct Trigger Conflict Check

- `ai-agile-learning-governance` no longer advertises generic `MVP roadmaps`.
- It explicitly says not to use as first skill for strategic, product, MVP, executive, or enterprise AI roadmaps unless positioning and user proof are already settled.
- Strategic roadmap language appears in `ai-product-lifecycle-router`, not the agile skill.

## Known Limits

These tests are package-rule checks, not live model invocation transcripts. Before global installation, run fresh-agent invocation tests using these prompts and compare the chosen skill sequence to the expected route above.
