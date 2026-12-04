# GenAI system design: designing an AI assistant

Revision handout for a four-session workshop on designing a conversational AI assistant. The fictional NovaAI architecture is a learning reference, not a description of ChatGPT's private production architecture; load, dataset and cost figures are illustrative assumptions. Open the complete [Designing an AI Assistant handout](Designing%20an%20AI%20Assistant.md).

The guide covers:

- Discovering user needs, defining an MVP and making requirements measurable.
- Comparing rules, retrieval, model APIs, fine-tuning and self-hosting.
- Reviewing tokenization, Transformer inference and the model training lifecycle.
- Designing context management, safety checks, capacity controls and application architecture.
- Evaluating quality, monitoring behavior, managing failures and defending architecture decisions.

Read the sessions in order for the workshop, or jump to a section in the handout:

## Workshop route

1. [Discover the problem](Designing%20an%20AI%20Assistant.md#session-1--discover-the-problem) — frame the request, agree scope, define quality and estimate capacity.
2. [Design the intelligence](Designing%20an%20AI%20Assistant.md#session-2--design-the-intelligence) — compare model acquisition, prepare data and understand training stages.
3. [Build the application](Designing%20an%20AI%20Assistant.md#session-3--build-the-application) — manage inference, context, safety and capacity.
4. [Prepare for production](Designing%20an%20AI%20Assistant.md#session-4--production-readiness) — evaluate, observe, recover and defend the release.
5. [System design method](Designing%20an%20AI%20Assistant.md#quick-reference--reusable-system-design-method) — a reusable sequence for design discussions.
6. [Rapid review](Designing%20an%20AI%20Assistant.md#rapid-review-check-your-understanding) — reconstruct the design reasoning.
7. [Glossary](Designing%20an%20AI%20Assistant.md#glossary) — revise key terms.

## Related course material

Use this handout to connect the course's focused modules into an end-to-end architecture. For implementation practice, continue to the relevant [retrieval foundations](../retrieval-foundations/README.md), [LLM reliability guide](../llm-reliability/README.md), [tool interface guide](../tool-interfaces/README.md), [Application LLMOps guide](../application-llmops/README.md), and [merchant-support capstone](../../workbooks/capstone/merchant-support/README.md).
