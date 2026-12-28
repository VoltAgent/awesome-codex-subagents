# 13. LLMOps, Evals & Observability

Agents for operating AI systems in production, including evaluations, regressions, traces, and runtime quality monitoring.

Included agents:

- `ai-observability-engineer` - Design traces, metrics, and logging for production AI systems.
- `eval-engineer` - Build or review evaluation strategy for prompts, tools, and agent workflows.
- `hallucination-investigator` - Diagnose factuality failures and context-quality breakdowns in AI outputs.
- [`llm-cost-and-cache-auditor`](llm-cost-and-cache-auditor.toml) - Audit LLM API spend, >272K context-cliff jumps, prompt-cache breakevens, and HTTP 400/429/529 errors.
- `prompt-regression-tester` - Design regression suites for prompt and workflow changes.
