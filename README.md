# ai-native-prompt-library

Versioned prompt patterns for production AI workflows, by use case and industry.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)

> Curated by [AI-Native Agency](https://ai-native-agency.com) across multiple
> production engagements. Each prompt has been validated against a labelled
> test set; the JSON metadata includes the test-set hash, the model it was
> tuned for, and the expected output shape.

## Why a versioned prompt library

Three reasons production AI workflows fail at scale:

1. Prompts get edited by whoever last had the keyboard. No version control, no
   audit trail, no rollback path.
2. Prompts are tested with cherry-picked inputs, not labelled test sets.
3. Each team rediscovers the same patterns (extraction, classification,
   summarisation, routing) at month one of every project.

This library solves (3) directly. (1) and (2) are solved by combining this
library with our [eval-harness-template](https://github.com/ai-native-agency/eval-harness-template).

## What's in the box

```
├── prompts/
│   ├── extraction/             # Structured extraction from unstructured input
│   ├── classification/         # Multi-class intent / category classifiers
│   ├── routing/                # Decision routing (auto / review / escalate)
│   ├── summarisation/          # Long-doc and conversation summarisers
│   ├── compliance-review/      # Policy-clause comparison + flagging
│   ├── customer-service/       # Tier-1 + Tier-2 support response drafters
│   ├── document-processing/    # Invoice, contract, clinical doc patterns
│   ├── lead-qualification/     # ICP + intent + fit scoring
│   └── knowledge-retrieval/    # RAG prompts with citation requirements
├── schemas/
│   └── prompt-metadata.json    # JSON Schema for prompt metadata
├── docs/
│   ├── HOW-TO-USE.md
│   └── CONTRIBUTING.md
└── package.json
```

## Prompt metadata convention

Every prompt ships with a metadata YAML header:

```yaml
---
id: extraction/invoice-line-items-v3
description: Extract line items from PDF invoices with amount validation
model: claude-sonnet-4-6
test_set_hash: sha256:abc123...
test_set_size: 240
metrics:
  accuracy: 0.94
  f1: 0.91
  latency_p95_ms: 1850
  cost_per_1k_cases_usd: 0.42
last_validated: 2026-04-15
authors:
  - ai-native-agency
license: Apache-2.0
---
```

## Quick start

```bash
npm install @ai-native-agency/prompt-library
```

```typescript
import { loadPrompt } from "@ai-native-agency/prompt-library";

const prompt = await loadPrompt("extraction/invoice-line-items-v3");
const result = await anthropic.messages.create({
  model: prompt.metadata.model,
  messages: [{ role: "user", content: prompt.render({ invoiceText }) }],
});
```

## Pattern catalogue (selected)

### Extraction patterns
- `invoice-line-items-v3` — PDF invoice → structured line items + tax + total validation
- `contract-clauses-v2` — Contract → typed clauses with risk flagging
- `clinical-letter-fields-v1` — Clinical letter → structured FHIR-compatible fields
- `kyc-document-fields-v2` — KYC document → applicant data + red-flag signals

### Classification patterns
- `ticket-intent-multi-class-v4` — Support ticket → intent (order/return/sizing/shipping/refund/...)
- `claim-complexity-router-v2` — Insurance claim → routine/complex/suspicious/cat
- `lead-fit-score-v3` — Inbound lead → fit score (0-100) + ICP match

### Routing patterns
- `auto-vs-review-confidence-router-v2` — Threshold-based routing
- `compliance-escalation-router-v1` — Policy-deviation escalation
- `senior-vs-junior-reviewer-router-v1` — Skill-based reviewer matching

### Compliance-review patterns
- `policy-clause-deviation-v3` — Contract clause vs your playbook
- `aml-red-flag-detector-v2` — Transaction patterns vs AML rules
- `hipaa-disclosure-flagger-v1` — Communications vs HIPAA disclosure rules

(...and ~30 more across customer-service, document-processing,
lead-qualification, knowledge-retrieval categories.)

## How we maintain this

- **Quarterly review**: every prompt re-validated against its test set with the
  current generation of models.
- **Deprecation policy**: prompts older than 12 months or 2 model generations
  get a `deprecated: true` flag with a pointer to the replacement.
- **Versioning**: semantic versions (v1, v2, v3...). Breaking changes require a
  new file.

## License

Apache 2.0. Use freely in your own production workflows. Attribution
appreciated but not required.

## Related resources

- [Eval harness template](https://github.com/ai-native-agency/eval-harness-template)
- [AI-Native Agency Glossary](https://ai-native-agency.com/glossary)
- [Money pages](https://ai-native-agency.com/portfolio)

## Maintainers

[AI-Native Agency](https://ai-native-agency.com) — we use these in production
every week. Want to talk about a workflow we could ship together?
[Book a Discovery call](https://ai-native-agency.com/for-us-companies#contact).
