# Agents SDK workbooks

Use these materials in this order:

1. **Optional beginner course:** [OpenAI Agents SDK beginner notebook](beginner-course/OpenAI_Agents_SDK_Beginner.ipynb) — interactive introduction to agents, tools, sessions, handoffs, guardrails, streaming and evaluation. It has a dedicated uv project in `beginner-course` and supports either OpenAI or an optional OpenRouter free-model route. Set credentials only in the repository-root `.env`, copied from the root `.env.example`.
2. **Required capability checkpoint:** [W-AGENTS-01 — Inspect a bounded tool loop](tool-loop/README.md) — deterministic offline evidence for tool authorization, failure handling, loop limits, deadlines and local tracing.

The live notebook demonstrates behavior but does not replace the bounded lab's repeatable tests. Free-model availability, capabilities and output can vary; record the provider, resolved model, date and observed limitations when using the OpenRouter route.
