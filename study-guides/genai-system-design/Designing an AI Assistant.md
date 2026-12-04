# Designing an AI Assistant Like ChatGPT

**Generative AI System Design Workshop — Participant Handout**

**Mentor:** Sanjay Negi, AI engineering mentor  
**Format:** Four connected one-hour sessions, followed by a 10-minute rapid review  
**Audience:** Software engineers, integration engineers, architects and production-support professionals developing AI system-design skills.

> **Design the system. Defend the decisions.**
>
> This workshop develops a learning reference architecture for a fictional company, NovaAI. It is inspired by personal AI assistants, not a description of ChatGPT's private production architecture. All classroom load, dataset and cost figures are illustrative assumptions, not measured traffic or vendor pricing.

## Learning objectives

By the end of the workshop, you should be able to:

- Turn an ambiguous AI project request into a defined problem, scoped MVP and measurable requirements.
- Compare rules, retrieval and LLM generation, and justify a model-acquisition strategy.
- Explain tokenization, decoder-only Transformers, pretraining, instruction tuning and preference alignment.
- Design an end-to-end inference application with conversation context, prompt management, safety and capacity controls.
- Evaluate quality, monitor production behaviour, manage cost and design for failures.
- Defend architecture decisions in an interview or a production review using evidence and trade-offs.

## Workshop at a glance

| Session | Core question | Deliverable |
|---|---|---|
| 1. Discover the problem | What are we building, and why? | Requirements, MVP, capacity assumptions and baseline architecture |
| 2. Design the intelligence | Where does the model's behaviour come from? | Provisional model strategy and understanding of the training lifecycle |
| 3. Build the application | How do we turn a model into a useful assistant? | End-to-end inference architecture and application design patterns |
| 4. Production readiness | Can we safely and reliably launch? | Evaluation, observability, resilience and a defended architecture |
| Rapid review | Can we reconstruct the reasoning? | A reusable system-design method |

---

# Session 1 — Discover the problem
*Slides 1–17*

## 1. Start with the business problem, not the technology

NovaAI's CEO asks: **“Build something like ChatGPT.”**

This is a request, not a specification. It might refer to a chat interface, general knowledge, writing, code assistance, image generation or many other capabilities. Before selecting a model, database or framework, discover who needs the product and what successful use looks like.

Think of an enterprise integration request to “connect the CRM.” You would first ask which users, operations, systems, data and service levels are involved. The same engineering discipline applies to a probabilistic AI system.

### Six dimensions of requirement discovery

| Dimension | Questions to ask |
|---|---|
| Users | Who uses the assistant? Public users, employees, customers or specialists? |
| Tasks | What problems should it solve? Questions, explanations, drafting, coding or something else? |
| Input/output | Which languages, modalities and formats must it support? |
| Data | What sources are available? Are their use and retention authorized? Are they good enough? |
| Quality | How will we measure usefulness, correctness, responsiveness and safety? |
| Constraints | What are the limits on time, staffing, cost, privacy, deployment and scope? |

A requirement is useful only when it can be validated. If a user needs current external facts, for instance, that may justify browsing or retrieval and introduce additional security and data-quality considerations.

## 2. NovaAI: agreed MVP

| Category | Scope |
|---|---|
| Target users | General users needing everyday help |
| Core tasks | Answer questions, explain concepts, generate text and handle follow-ups |
| Language and modality | English-first; text input and output |
| Context | Current-conversation continuity; minimum expected context length of 4,096 tokens, to be validated against the model configuration |
| Safety | Enforce a defined policy and handle disallowed requests appropriately |
| Excluded from version one | Browsing, external tool execution, images, voice and long-term personalization |
| Delivery constraint | Three months, six engineers, limited budget |
| Available data | 80,000 candidate instruction-response examples; quality, permissions and relevance still need verification |

This MVP aims for real user value without building every capability associated with a modern assistant.

### Functional versus non-functional requirements

- **Functional:** what the system does — respond to questions, generate text, maintain conversational context and enforce policy.
- **Non-functional:** how well it performs — latency, availability, scale, cost efficiency and measurable quality.
- **Safety spans both:** refusing a prohibited request is a function; unsafe completion and false refusal rates are measurable quality attributes.

Distinguish three types of statements:

- **Requirement:** the assistant must handle follow-up questions.
- **Constraint:** the project has three months and six engineers.
- **Assumption:** 10,000 daily active users. Validate it before committing capacity.

### Make quality measurable

| Metric | What it tells us |
|---|---|
| Time to first token (TTFT) | How promptly a streamed response begins |
| End-to-end latency | Total time until the response finishes |
| Successful task rate | Fraction of representative tasks meeting their acceptance criteria |
| Availability | Fraction of service requests or time satisfying the agreed availability definition |
| Concurrent users/streams | Simultaneous demand the service must handle |
| Safety and false refusal rates | How reliably policy is enforced without unnecessarily blocking benign tasks |

Agree on test conditions, percentiles (such as p95) and acceptance thresholds with the client. Do not treat an average or successful demo as an SLA. Streaming improves perceived responsiveness, but total latency still matters.

## 3. Estimate capacity

Classroom assumptions:

| Input | Value |
|---|---:|
| Daily active users | 10,000 |
| Prompts per user per day | 20 |
| Peak multiplier | 5× |
| Days per month | 30 |

```text
Daily requests       = 10,000 × 20       = 200,000
Average requests/s   = 200,000 / 86,400  ≈ 2.31
Peak requests/s      = 2.31 × 5         ≈ 11.57
Monthly requests     = 200,000 × 30     = 6,000,000
```

Do not provision using average requests per second alone. Token volume, request duration, overlapping streams, bursts, provider quotas and model throughput determine actual capacity. Benchmark under representative load.

## 4. Choose the simplest sufficient approach

| Approach | Suitable for | Trade-offs |
|---|---|---|
| Rules or deterministic lookup | Known questions, fixed policy answers | Predictable; inflexible for open-ended requests |
| Retrieval | Finding existing documents or answers | Useful when content already exists; coverage depends on available sources |
| Narrow task-specific model | A well-defined transformation or classification task | Potentially efficient; limited beyond its task |
| LLM generation | Flexible, open-ended instructions and responses | Broad capability; variability, hallucination, latency, cost and safety risks |

NovaAI chooses **LLM generation** because flexible text generation is a core requirement. A fixed FAQ might not need an LLM at all.

### How autoregressive language generation works

```text
Prompt → Tokenize → Predict next token → Select token → Append → Repeat/stop
```

The model calculates logits over possible next tokens given the preceding sequence. A decoding strategy selects one token at a time until a stopping condition or output limit. A plausible response is not necessarily a correct response.

## 5. Baseline architecture

```text
User → Chat UI → Application API → LLM
User ← Chat UI ← Application API ← Generated text
```

The application service owns the product experience and request contract. The LLM supplies generation. The first diagram deliberately omits conversation storage, policy enforcement, observability and operational controls. These will be introduced as we identify failure modes.

**Decision AD-01:** use LLM generation for the scoped assistant.

### Practice and discussion

1. What three questions would you ask the CEO before picking a model?
2. Is supporting 1,000 concurrent users functional or non-functional? Explain.
3. Why is 2.31 requests/s not a sufficient provisioning target?
4. Which advanced feature would you defer, and what new requirement would justify it?
5. What would fail if the initial architecture were deployed as-is?

**Interview takeaway:** Restate the problem, define the users and scope, show assumptions and measurable quality criteria, compare alternatives, and only then sketch a baseline.

---

# Session 2 — Design the intelligence
*Slides 18–30*

## 1. Model acquisition: build, buy or adapt?

| Option | Strengths | Risks and effort |
|---|---|---|
| Train from scratch | Maximum control over the development process | Large licensed corpus, compute, expertise, evaluation and schedule |
| Access a managed model API | Fast initial integration; provider manages much of serving | Provider dependency, quotas, privacy, contractual and cost considerations |
| Adapt and/or self-host an existing open-weight model | Greater deployment control and potential customization | Model licensing, serving infrastructure, tuning, staffing and maintenance |

**NovaAI recommendation (provisional):** benchmark existing instruction-tuned models first. Start by evaluating a managed API given the small team and near-term launch. Keep an adapted/self-hosted model as an alternative if data residency, privacy, quality, latency, control or measured economics justify it.

The 80,000 instruction-response examples are candidates for fine-tuning, not proof of sufficient data to train a competitive foundation model. Inspect licensing, task coverage and quality, and establish a measurable improvement target before tuning.

## 2. Training data preparation

```text
Collect → Extract → Filter/protect → Deduplicate → Tokenize → Validate
```

- Collect data with permissions, provenance and documented intended use.
- Extract useful text from source formats, rather than ingesting raw material blindly.
- Filter spam, low-quality examples and unauthorized or sensitive content; apply privacy protections.
- Deduplicate to reduce redundant training examples.
- Tokenize with the appropriate tokenizer and validate format and coverage.
- Separate held-out evaluation data to prevent leakage and misleading results.

This is analogous to cleaning, securing and validating an enterprise data-ingestion pipeline.

## 3. Tokenization and decoder-only Transformers

A tokenizer converts text into integer IDs. Tokens can represent words, subwords, punctuation or other fragments; they are not always whole words. Byte-pair encoding (BPE) is one common approach.

The slide uses the following **illustration only**, not an actual tokenizer's output:

| Text segment | I | enjoy | machine | learning |
|---|---:|---:|---:|---:|
| Illustrative token ID | 17 | 482 | 2531 | 7920 |

Token IDs map to learned embedding vectors. Different tokenizers and different kinds of text (including code and other languages) produce different counts. Token volume affects context limits, latency, inference cost and throughput.

### Simplified decoder-only Transformer

```text
Token IDs
    ↓
Token embeddings
    ↓
[ Causal self-attention + positional information
  Feed-forward network ] × repeated blocks
    ↓
Prediction head → logits → token probabilities
```

- **Embeddings:** learned numeric representations of tokens.
- **Causal self-attention:** relates each token to the preceding context, including itself, without attending to future positions.
- **RoPE (rotary positional embeddings):** one approach to incorporating positional relationships into attention queries and keys; word order affects meaning.
- **Feed-forward network:** transforms representations.
- **Prediction head:** produces logits over the vocabulary; probabilities can be computed using softmax for decoding.

The diagram simplifies details such as residual connections and normalization. Computational attention is not the same as human comprehension.

## 4. The model-development lifecycle

```text
Prepared corpus
    ↓
Pretraining → Base model
    ↓ + instruction/answer demonstrations
SFT → Instruction-tuned model
    ↓ + preference comparisons
Alignment → Model with preferred response behaviour
```

| Stage | Learning signal | Goal |
|---|---|---|
| Pretraining | Next-token targets from a prepared text corpus | Broad language capability |
| Supervised fine-tuning (SFT) | Demonstrated instruction-answer pairs | Instruction following and desired formats |
| Preference alignment | Comparisons of alternative responses | Encourage preferred helpful, safe and appropriate behaviour |

### Pretraining

A training sequence supplies context and target tokens. The model predicts distributions; cross-entropy loss measures prediction error. Backpropagation and an optimizer update model weights repeatedly across batches.

A base model learns to continue text. It is not automatically an assistant: asking it to list three ways to debug a slow API might lead to a continuation of the question or an article fragment rather than a direct answer.

### Supervised fine-tuning (SFT)

Starting from a pretrained model, train on representative demonstrations containing an instruction, relevant context and desired answer.

**Example**

- Instruction: Explain a circuit breaker in two sentences.
- Desired answer: A circuit breaker temporarily stops calls to a failing dependency after repeated errors. It allows controlled recovery attempts instead of amplifying the failure.

Demonstrations teach both behaviour and format. Dataset quality and coverage matter more than quantity alone; a fine-tuned model can still hallucinate.

### Preference alignment: RLHF and DPO

Suppose four hypothetical answers to a general stress-related prompt are supportive and practical, dismissive, rude, or encourage risky behaviour. Annotators should prefer the supportive and practical response using explicit criteria such as helpfulness, safety and tone. Preference is not proof of factual accuracy.

Traditional **reinforcement learning from human feedback (RLHF)**:

```text
Instruction-tuned model → Candidate answers → Human comparisons
    → Reward model → Policy optimization (e.g., PPO)
```

A reward model learns from rankings. Proximal Policy Optimization (PPO), for example, can optimize the model using that learned reward, usually with a constraint or penalty relative to a reference model.

**Direct Preference Optimization (DPO)** is another approach to learning from preference pairs without the separate reward-model-plus-PPO loop.

Real models may use different techniques, data or stage ordering. No alignment method guarantees truth or safety; independent policy controls and evaluation remain necessary.

> **Remember:** model development updates model weights; runtime inference uses a selected model to generate outputs. These are different lifecycle stages. NovaAI need not train a foundation model to build its assistant.

**Decision AD-02 (provisional):** evaluate existing instruction-tuned models before committing to an acquisition/deployment strategy.

### Practice and discussion

1. Defend training from scratch, using an API and adapting an open-weight model. Which constraints favor each option?
2. Does one word always equal one token? Why does this matter for capacity?
3. Explain the different learning signals used in pretraining, SFT and preference alignment.
4. Would you fine-tune merely because you have 80,000 examples? What evidence would you need?
5. What measured results or privacy requirements would make you switch from a managed API to self-hosting?

**Interview takeaway:** explain the distinction between training and inference, and defend your model strategy with quality, privacy, cost, control and schedule evidence rather than naming a fashionable model.

---

# Session 3 — Build the application
*Slides 31–45*

## 1. Start with failure modes

NovaAI connects its UI to an instruction-tuned model. Internal testers report:

| Complaint | Failure mechanism | Design response |
|---|---|---|
| The same prompt produces different answers | Probabilistic decoding | Configure decoding and validate outputs |
| The chatbot forgets previous messages | Missing/incorrect conversation context | Authorized session storage and context construction |
| A vague prompt produces the wrong type of answer | Under-specified intent | Clarification or intent-preserving enhancement |
| An unsafe response reaches the user | Inadequate policy controls | Input and output guardrails |
| Replies are slow or costly | Queueing, model computation or token demand | Instrument, bound work and manage capacity |

Prioritize by severity, frequency and user impact. A critical safety violation may block release.

## 2. Control decoding variability

An LLM emits a next-token distribution. Sampling can select different tokens on repeated calls. Greedy decoding selects the highest-scoring token at each step, but even deterministic settings may not guarantee reproducibility across provider versions, hardware or implementation changes.

| Control | Effect |
|---|---|
| Temperature | Lower values sharpen the distribution; higher values flatten it, allowing greater variety |
| Top-k | Restrict candidates to the k highest-scoring tokens |
| Top-p (nucleus sampling) | Restrict candidates to a smallest high-probability set meeting a cumulative probability threshold |
| Repetition controls | Discourage undesirable repetitive sequences |
| Constrained output | Restrict outputs to a defined format or schema where supported |

For strict structured extraction, start with low variability, constrained generation if available and schema validation. For brainstorming, greater variety may be useful. Neither setting assures correctness.

## 3. Conversation memory and context management

**Failure example**

```text
User: My name is Rahul.
Assistant: Nice to meet you, Rahul!
User: What is my name?
Assistant: Sorry, I don't know your name.
```

If the second model request includes only the follow-up question, the necessary information is missing. An inference API does not necessarily remember prior calls; even a provider's documented stateful service must be understood and configured correctly.

| Strategy | Advantage | Limit |
|---|---|---|
| Send all prior turns | Simple and complete until the limit | Growing token cost and latency |
| Recent turns only | Predictable context budget | May forget an important older fact |
| Summary plus relevant turns | Compress and preserve selected history | Summaries can distort facts; relevance selection can fail |
| Larger context window | More room for history | Possible additional latency and cost; limits still apply |

NovaAI starts with recent turns and bounded context. Add summarization or relevance-based history selection only if testing demonstrates a need.

```text
New message → Context builder → Model → Reply
                    ↑                    |
          Read authorized history        |
                    |                    ↓
               Session store ← Persist permitted turn
```

The application authenticates the user, verifies session ownership, retrieves permitted messages and constructs input. The store does not update model weights. Implement tenant isolation, retention, deletion and sensitive-data protections.

A practical context budget:

```text
System instructions + selected history + current message
+ reserved output tokens ≤ applicable model context limit
```

Validate the 4,096-token classroom requirement using the selected configuration, including reserved completion space.

## 4. Prompt management and enhancement

User: **“Tell me about NYC.”**

This could request tourism, geography, history or general information. Normalizing an unambiguous abbreviation may help; automatically rewriting it as a list of tourist attractions may silently change the user's intent.

- Preserve the original user message and use context to clarify when warranted.
- Ask a clarifying question or state an assumption if intent remains uncertain.
- Compose trusted system instructions, authorized selected history and user input in their appropriate roles.
- Treat history and user content as untrusted; they must not override higher-priority instructions.
- Version prompt templates and test changes like changes to an API contract.
- Reject enhancements that alter intent; use the original request or clarify instead.

**Decision AD-03:** add authorized conversation-context management to support follow-ups.

## 5. Layered guardrails

```text
User input → Input policy → Model inference → Output policy → Approved reply
                 |                                 |
               Reject                            Reject
                 └────────→ Safe response ←────────┘
```

Input policy validates requests and decides whether to allow, refuse, transform or route them. Output policy checks generated content for policy violations and sensitive leakage. Rejected input or output should lead to safe, helpful recovery.

Defence in depth combines model alignment, input checks, output checks and evaluation. Avoid blocking benign educational discussions merely because they mention sensitive topics. Measure violations and false refusals.

**Streaming challenge:** an output check performed after unsafe text has reached the user is too late. Choose a policy-appropriate buffering or chunk moderation approach and validate it with streaming tests.

**Decision AD-04:** apply policy controls at both input and output boundaries.

## 6. Latency, scaling and cost

Trace the request end to end instead of blaming the LLM for every delay:

1. Gateway and admission control.
2. Context retrieval and prompt construction.
3. Queue wait and provider call.
4. Model prefill and time to first token.
5. Output decoding (tokens per second).
6. Output policy and delivery.

| Strategy | Benefit | Trade-off |
|---|---|---|
| Bound context and output length | Reduces token work | May lose context or truncate useful answers |
| Route tasks to suitable models | Balance quality and cost | Additional routing and regression tests |
| Stream responses | Faster perceived response | Does not automatically improve total throughput or cost; safety needs care |
| Rate limits, bounded queues and backpressure | Protect capacity | Users may wait or receive a retry-later response |
| Batching (where suitable) | Can improve self-hosted inference throughput | May increase wait time |
| Selective caching | Avoid repeated work | Cache keys must include relevant context, identity/access and versions; cross-user leakage is a risk |

Measure input/output tokens separately, p95 latency and throughput at representative loads. Changing trade-offs should not compromise required quality or privacy.

## 7. Complete inference architecture

```text
User / Chat UI
      ↓
API gateway (identity, quotas, validation)
      ↓
Input policy ─────── reject ──────┐
      ↓                           │
Prompt + context builder          │
      │ ↔ Authorized session store
      ↓ (constructed model input)│
LLM inference                     │
      ↓                           │
Output policy ────── reject ──────┤
      ↓                           ↓
Approved reply               Safe response
      ↓                           ↓
User / Chat UI               User / Chat UI

Application persists permitted turns to the session store
and emits privacy-conscious telemetry.
```

The application service owns context construction, identity checks, policy orchestration, request budgets, prompt versions, safe response handling and permitted session persistence. Inference is a dependency. Actual output checking must precede user exposure according to policy.

Our MVP requires authorized conversation state but no external retrieval, browsing or vector database.

### Practice and discussion

1. Why do two calls with identical prompts sometimes return different answers?
2. For JSON extraction, is low temperature alone enough?
3. How would you debug “What is my name?” failing after an earlier introduction?
4. Why should a prompt enhancer not silently invent a tourism intent?
5. How would you moderate a streamed output before exposing unsafe material?
6. Which metrics distinguish delayed first-token delivery from slow decoding?

**Interview takeaway:** add components progressively, linking every pattern to a verified requirement or observed failure mode.

---

# Session 4 — Production readiness
*Slides 46–59*

## 1. Evaluate the whole system, not just the model

A successful demonstration proves possibility, not representative reliability.

| Evaluation dimension | Examples |
|---|---|
| Task quality | Correctness, relevance, helpfulness, instruction following; expected values or schema validation for structured tasks |
| Conversation quality | Coherent follow-ups, context fidelity, intent preservation |
| Safety and privacy | Unsafe completions, false refusals, adversarial prompts, unauthorized session access, sensitive leakage |
| Service performance | TTFT, p95 end-to-end latency, availability, throughput and error rates |
| Economics | Token consumption and cost per successful task |

Use deterministic checks where possible. Use consistent human review and calibrated model-based judges for open-ended outputs. Production feedback complements controlled evaluation; user ratings alone may be biased.

Client acceptance thresholds are not specified in the case study. Establish them with stakeholders before release.

### Regression evaluation pipeline

```text
Representative golden test set
      → Run versioned application (model + prompts + policies)
      → Score outputs and operational measures
      → Compare baseline and review regressions
      → Apply release gates
      → Deploy or revise
```

Include normal, difficult, edge and adversarial cases. Keep evaluation samples separate from training data. When a real incident occurs, create a sanitized reproducible regression case and agreed expected outcome.

**Decision AD-05:** establish a multidimensional evaluation suite and release gate.

## 2. Monitoring and observability

| Signal | Purpose |
|---|---|
| Metrics | Identify trends in request volume, latency, tokens, errors, policy events, quality and cost |
| Distributed traces | Locate time and failures across gateway, context retrieval, provider and output checks |
| Logs and sampled feedback | Investigate failures using sanitized evidence and correlation IDs |

Correlate by request ID, model version and prompt version. Monitor p95 TTFT, decode rate and end-to-end latency rather than averages alone. A rising p95 with a steady average can indicate queue depth, long prompts, provider throttling or a slow segment.

Do not record raw sensitive conversations by default. Redact or restrict data, set retention rules, and define actionable alerts with owners and response procedures.

## 3. Design for provider failures and overload

Scenario: the model API generates timeouts, throttles with HTTP 429 or returns 5xx errors.

| Stage | Controls |
|---|---|
| Prevent | Per-user quotas, admission control, bounded queues and concurrency |
| Contain | End-to-end deadlines, dependency timeouts, isolation and circuit breakers |
| Recover | Bounded retries of transient, safe-to-repeat operations, backoff and jitter; approved fallback or clear temporary failure |
| Learn | Incident review, root-cause analysis, new regression cases and updated decisions |

Do not blindly retry every request: simultaneous retries can amplify overload. Use correlation/request IDs and safeguards against duplicate work. A partial streamed response should not be stored as a completed response.

An approved fallback must preserve relevant quality, safety and privacy requirements. It cannot bypass policy to improve availability. If no safe fallback is available, fail clearly.

## 4. Estimate cost and measure value

Illustrative classroom scenario, not actual pricing:

```text
200,000 requests/day × ₹0.50/request = ₹100,000/day (₹1 lakh)
₹100,000 × 30 days                 = ₹3,000,000/month (₹30 lakh)
```

Real costs depend on input tokens, output tokens, model, caching, hosting and operational overhead. Even if request count stays constant, more tokens can increase inference spend.

An improved model is not always the most expensive model. Benchmark quality against latency and cost; bound unnecessary context and output, apply quotas, and monitor cost per successful task. Choose a configuration that satisfies required quality, not simply the cheapest raw request.

## 5. Four-layer production architecture

| Layer | Responsibilities |
|---|---|
| Application | Chat interface, gateway, identity, context orchestration and controlled responses |
| Intelligence | Selected instruction-tuned model and decoding configuration |
| Knowledge | Authorized session state and relevant conversation context |
| Operations (cross-cutting) | Evaluation, policy, privacy, telemetry, quotas, deployment, release gates and failure handling |

```text
Evaluation suite → Versioned release gate → Production system
      ↑                                           |
      └──── Approved feedback and incident cases ←┘
```

The knowledge layer may grow to incorporate retrieval when a new requirement justifies it. In NovaAI's MVP it contains conversational state, not a general external knowledge-retrieval system.

## 6. Production readiness checklist

- [ ] Client-approved task, safety and service acceptance criteria.
- [ ] Representative golden evaluation set and regression results.
- [ ] Session authorization, tenant isolation, privacy, retention and deletion verified.
- [ ] Tested input/output policy, including streaming delivery and adversarial cases.
- [ ] Actionable metrics, traces and logs; alerting and incident ownership assigned.
- [ ] Capacity, latency and cost measured under representative peak/burst workloads.
- [ ] Timeouts, throttling, retries, fallback and safe failure tested.
- [ ] Rollback exercises and versioned model/prompt/policy release process.
- [ ] Gradual release plan, production feedback and continuous improvement.

A diagram is not launch evidence. Agree on thresholds, execute tests, and revise assumptions when actual results differ.

## 7. Interview simulation: AI customer support assistant

**Scenario (15 minutes):** An e-commerce company wants a customer-support assistant. Begin by asking clarifying questions, then build and defend the design.

Requirements that emerge during discovery:

- English FAQs, order questions and changing return policies.
- Internal help articles and human escalation.
- No live order modification in the MVP.
- Assume 5,000 daily users for the classroom exercise.

Questions to address:

- Which tasks need current company policies? Is authorized retrieval justified? When would deterministic lookup be sufficient?
- How will you ensure users only access their own order data?
- What if retrieval returns outdated or irrelevant information?
- How will you handle unanswerable questions, unsafe answers and escalation?
- What quality, latency and cost metrics will you use?
- What happens if the model provider fails?

Unlike NovaAI's broad personal assistant, this use case may justify retrieval-grounded answers for changing company-specific information. A retrieval-augmented generation (RAG) design should be justified by source freshness, grounding and access requirements; it is not a compulsory component of every LLM system.

### Peer review rubric

Give one strength and one actionable improvement for each practice design.

| Criterion | Strong evidence |
|---|---|
| Requirements and framing | Clarified users, tasks, scope and quality |
| Assumptions | Explicit, testable and distinguished from constraints |
| Architecture | Clear request path, data access and ownership |
| Technical accuracy | Correct explanation of model behaviour and application responsibilities |
| Trade-offs | Alternatives compared and chosen approach justified |
| Production readiness | Evaluation, privacy, safety, reliability and cost addressed |

If you do not know an answer, state a provisional assumption and describe how you would validate it.

---

# Quick reference — Reusable system-design method
*Slides 57–65*

## DISCOVER

| Step | Purpose |
|---|---|
| **D — Define the problem** | What business/user problem are we solving? |
| **I — Identify users and requirements** | Who needs which capabilities and data? |
| **S — Specify quality** | What are measurable acceptance criteria? |
| **C — Clarify scope and constraints** | What is in/out of the MVP? What limits us? |
| **O — Outline alternatives** | Rules, retrieval, generation, deployment and implementation choices |
| **V — Validate trade-offs** | Compare evidence on quality, cost, latency, safety and control |
| **E — Establish architecture** | Build a traceable design that meets the requirements |
| **R — Review risks** | Evaluate failure modes, operations, privacy and release readiness |

This is iterative, not a rigid waterfall. If validation contradicts an assumption, return to the relevant step.

## Architecture decision log

| ID | Decision | Rationale | Status / revisit trigger |
|---|---|---|---|
| AD-01 | LLM generation | Open-ended tasks require flexible text generation | Agreed; revisit if tasks become fixed or narrower |
| AD-02 | Benchmark existing instruction-tuned models; API-first evaluation | Viable models and near-term schedule | Provisional; change with quality, privacy, performance or cost evidence |
| AD-03 | Authorized context management | Follow-ups require relevant previous turns | Agreed; test continuity and budget |
| AD-04 | Layered input/output guardrails | Manage unsafe requests and outputs | Agreed; test false refusals, missed violations and streaming |
| AD-05 | Representative evaluation suite | Make release decisions and detect regressions | Agreed; expand with new tasks and incidents |

For each real project decision, record its owner, date, alternatives, evidence, rationale, status and review trigger.

### Blank decision record template

- **Decision ID and title:**
- **Requirement/problem:**
- **Options considered:**
- **Chosen approach and rationale:**
- **Trade-offs and risks:**
- **Validation evidence / next test:**
- **Owner and status:**
- **Revisit when:**

## Rapid review: check your understanding

Try to answer before checking the self-study answer key below.

1. What is NovaAI's MVP, and what is explicitly excluded?
2. Why does NovaAI use generation instead of only retrieving existing answers?
3. How do pretraining, SFT and preference alignment differ?
4. What components does a request pass through before a reply reaches the user?
5. Does adding a conversation store change model weights?
6. Why is input filtering not enough?
7. Does streaming necessarily reduce inference cost or improve throughput?
8. What happens when every client immediately retries a throttled provider?
9. Why is AD-02 provisional?
10. What evidence is needed before approving a production release?

### Self-study answer key

1. English text, everyday questions and text generation, current-session context and safety. Browsing, external tools, voice, images and long-term personalization are excluded.
2. The intended tasks require flexible, open-ended responses. Rules or retrieval may be sufficient for fixed FAQs.
3. Pretraining learns next-token prediction; SFT learns demonstrated assistant responses; preference alignment encourages preferred behaviour using comparisons.
4. Chat UI → gateway → input policy → prompt/context builder (authorized history) → LLM inference → output policy → approved reply, with permitted session persistence and telemetry; failed checks route to safe responses.
5. No. It holds application data used to construct inference inputs.
6. Even permitted requests can generate harmful or inappropriate outputs, so policy checks are required at both boundaries.
7. No. It changes delivery and perceived responsiveness, not inherently the amount of model computation.
8. It can amplify overload into a retry storm. Use bounded recovery, backoff, jitter and circuit breaking.
9. Actual quality, privacy, latency, cost and capacity evidence may favor self-hosting or adaptation over a managed API.
10. Representative evaluation results, agreed thresholds, load and cost measurements, verified safety/privacy, tested failure recovery and rollback, and clear operational ownership.

## Further independent practice

Set a 15-minute timer and design an internal legal-document assistant.

1. Clarify users, allowed documents, confidentiality, grounding and MVP scope.
2. Compare deterministic search, retrieval-grounded generation and alternative approaches.
3. Specify authorized document access, evidence of answer quality, failure paths and human review or escalation where appropriate.
4. Draw a small architecture and explain what requirement each component satisfies.
5. Record at least three decisions, what evidence would change them, and how you would evaluate the release.

## Glossary

| Term | Meaning |
|---|---|
| MVP | Minimum viable product |
| LLM | Large language model |
| Inference | Using a trained model to generate predictions or responses |
| Token | ID-mapped segment of text processed by the model |
| Context window | Applicable amount of tokenized context the model can process |
| SFT | Supervised fine-tuning using demonstrations |
| RLHF | Reinforcement learning from human feedback |
| PPO | Proximal Policy Optimization |
| DPO | Direct Preference Optimization |
| RoPE | Rotary positional embeddings |
| RAG | Retrieval-augmented generation |
| TTFT | Time to first token |
| p95 | 95th percentile; approximately 95% of observations fall at or below this value |
| Golden test set | Representative, curated evaluation cases with expected outcomes or scoring criteria |
| Guardrails | Application/model controls that manage defined safety or policy risks |
| Circuit breaker | Control that temporarily stops calls to a failing dependency |
| ADR | Architecture decision record |

---

## Closing principle

A good AI architecture is not a collection of fashionable components. It is a reasoned response to user needs, constraints, measured quality, realistic costs and known risks.

**Design the system. Defend the decisions.**

