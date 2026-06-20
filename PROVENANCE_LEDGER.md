# Provenance Ledger

## Source Handling

- Source type: 105-page Chinese product postmortem article
- Raw source PDF included: no
- Extracted raw text included: no
- Rendered page images included: no
- Public package contains only distilled workflows, skill files, routing tests, and validation notes

## Extraction Summary

- Extraction method: local PDF text extraction followed by Unicode normalization
- Extracted pages: 105
- Empty extracted pages: 0
- Extracted character count: 557919
- Purpose of normalization: reduce missed matches caused by glyph variants in Chinese text

## Source-To-Skill Map

| Source area | Source range | Skill usage |
| --- | --- | --- |
| Product intent and mixed motivations | pages 2-8 | `ai-product-intent-positioning`, `ai-product-lifecycle-router` |
| Positioning questions and impossible triangle | pages 8-24 | `ai-product-intent-positioning` |
| Cards, read state, responsibility, active service | pages 24-54 | `ai-workflow-design-audit` |
| Buyer/user split, co-creation, user truth, unexpected segments | pages 54-67 | `ai-user-co-creation-research` |
| Daily build, visible change, foundation debt | pages 67-76 | `ai-agile-learning-governance` |
| Agent OS and AI product debt | pages 73-75 | `ai-agent-platform-readiness` |
| Organizational order and priority ownership | pages 76-83 | `ai-agile-learning-governance`, `product-postmortem-constants`, `ai-product-lifecycle-router` |
| Competitive pressure and market narratives | pages 84-93 | `ai-agile-learning-governance`, `ai-product-lifecycle-router` |
| Long-term work and human cost | pages 94-101 | `product-postmortem-constants`, `ai-agile-learning-governance` |
| Postmortem purpose and constants | pages 2 and 101 | `product-postmortem-constants` |
| Mom Test appendix | pages 103-105 | `ai-user-co-creation-research` |

## Review-Driven Changes

- Added `ai-product-lifecycle-router` to prevent broad AI product work from triggering only one partial skill.
- Split strategic product roadmap from sprint or delivery roadmap.
- Added minimum input and clarification gates to every skill.
- Added output templates, validation checklists, and examples to every skill.
- Added order, competition, and human sustainability checks to router, agile governance, and postmortem skills.
- Added evidence gates and quantitative examples to agent readiness.
- Added unexpected segment decision to user research.
- Added public routing tests for roadmap ambiguity.
