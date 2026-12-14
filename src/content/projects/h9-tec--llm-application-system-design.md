---
title: "h9-tec/llm-application-system-design"
owner: "h9-tec"
name: "llm-application-system-design"
fullName: "h9-tec/llm-application-system-design"
description: "An engineering field guide to building reliable LLM applications: inference, context, retrieval, tools, workflows, agents, evaluation, and operations."
sourceUrl: "https://github.com/h9-tec/llm-application-system-design"
stars: 72
forks: 7
language: "未知"
topics: []
license: "CC-BY-4.0"
defaultBranch: "main"
snapshotDate: "2026-12-14"
pushedAt: "2026-12-13T06:34:50Z"
---

> 本页保存的是公开项目资料快照，阅读过程不需要连接 GitHub。

# LLM Application System Design

> An engineering field guide to building reliable AI applications: distributed systems, inference, context, model gateways, tool execution, workflows, agents, evaluation, and production operations.


  


Figure 1. The reference architecture used throughout this guide. Section 1.2 defines the four responsibilities and section 4 specifies each component.

## About this guide

This guide is intended for software engineers, AI engineers, technical leads, architects, and candidates preparing for AI system design interviews. It focuses on application architecture rather than model training or a particular orchestration framework.

**Core principle:** treat the language model as a probabilistic component inside an otherwise controlled distributed system. Make critical decisions, permissions, side effects, and acceptance criteria explicit outside the model.

**Source and scope.** This is an independently written study guide inspired by the technical topics covered in [this two-session AI system design lecture](https://www.youtube.com/watch?v=pUsRliownT0) (approximately 4 hours 16 minutes). It is not a verbatim transcript or an official reproduction of its slides. The diagrams, code, quantitative examples, and engineering extensions below are original explanatory material. All numerical examples are hypothetical unless explicitly identified as measurements; no performance or reliability guarantees are implied. Claims that rest on published research cite their sources by author and year, listed in section 25; these citations were added to the guide independently and are not taken from the lecture.

### What you will be able to do

After working through the guide you should be able to:

- Explain how token-by-token inference shapes latency, cost, and capacity, and estimate each from first principles.
- Draw a reference architecture for an LLM application and state the contract and failure behavior of every component.
- Decide where a model call, a workflow, a planner, or an agent is the appropriate design, and defend the choice with measurements.
- Design tool execution so that side effects are authorized, idempotent, and auditable.
- Build an evaluation plan that reports uncertainty and can gate a release.
- Structure a system design interview answer from requirements to trade-offs.

### How to read it

| If your goal is | Read | Then |
| --- | --- | --- |
| Interview preparation | Sections 1 to 4, 14, 19, and 22 | Practice problems in 22.4 |
| Shipping a first production feature | Sections 4 to 13 | Checklist in 23 |
| Deciding whether you need an agent | Sections 14 to 19 | Case studies in 20 and 21 |
| Capacity and cost planning | Sections 2, 3, 9, and 12 | Worksheet in 22.3 |
| Evaluation and release gates | Section 13, then 19.4 | Sample-size guidance in 13.7 |

Sections 1 to 21 each end with key takeaways. The sections build on each other, but each can be read alone if you follow the cross-references.

### Conventions

Every claim in the guide is one of four kinds, and the text signals which:

| Kind of claim | How it is marked | How far to trust it |
| --- | --- | --- |
| Derivation | A formula with its assumptions stated | Exact under the assumptions; check that they hold for your system |
| Published evidence | An author-year citation linking to section 25 | As strong as the cited study; read it before relying on it for a decision |
| Engineering practice | Stated as guidance, without a citation | Common convention; validate it against your own workload |
| Illustrative example | Labeled hypothetical or illustrative | The arithmetic is correct; the input numbers are invented |

No numerical example in this guide is a benchmark result. The figures are original and are computed from the formulas and hypothetical examples in the text;

Notation used across sections:

| Symbol | Meaning |
| --- | --- |
| $N_{in}$, $N_{out}$, $N_{reason}$ | Input, visible output, and reasoning tokens for one model call |
| $p_{in}$, $p_{out}$ | Price per million input and output tokens |
| TTFT, TPOT | Time to first token; time per output token |
| $\lambda$ | Request arrival rate |
| $W$, $W_q$ | Mean time in system; mean time waiting in queue |
| $L$ | Mean number of requests in flight |
| $\tau$, $\rho$ | Mean service time; utilization |
| $c_a$, $c_s$ | Coefficients of variation of interarrival and service times |
| $n$, $\widehat{p}$ | Number of evaluation cases; observed success rate |
| $b$, $c$ | Discordant case counts in a paired comparison |
| $K$, $N_0$, $\Delta$ | Agent model calls; initial context size; tokens added per iteration |

## Contents

**Part I. Foundations**

1. The mental model
2. How inference changes architecture
3. Latency, capacity, and cost

**Part II. The request path**

4. A production reference architecture
5. Ingress, identity, and input controls
6. Intent routing and orchestration
7. State and context engineering
8. Retrieval and grounding
9. Model gateway, routing, and caching
10. Tool runtime and side effects
11. Response validation and streaming

**Part III. Operating in production**

12. Production reliability and operations
13. Evaluation and testing

**Part IV. Workflows and agents**

14. Workflows versus agents
15. The architecture spectrum
16. Planner-executor systems
17. Bounded agents and feedback
18. Multi-agent systems
19. Choosing the right architecture

**Part V. Applied design**

20. Case study: customer support and billing
21. Case study: CI build repair
22. System design interview playbook
23. Production readiness checklist

**Reference material**

24. Glossary and further study
25. References

---

## 1. The mental model

### 1.1 What changes when an application contains an LLM?

Conventional backend architecture is familiar: authenticate a request, load state, apply rules, access databases and services, and return a response. Introducing an LLM does not eliminate those components. It introduces an unusual kind of dependency: one whose output quality, output length, execution time, and resource use can vary even when a request appears identical.

```mermaid
flowchart LR
    U[Client] --> G[API gateway]
    G --> S[Application service]
    S --> DB[(Database)]
    S --> C[(Cache)]
    S --> Q[Queue]
    S --> D[Downstream service]
    S --> L[Language model]
    L -. Probabilistic response .-> S
```

A conventional service is not always perfectly deterministic either. Mutable data, time, concurrency, nondeterministic scheduling, external systems, and random number generators introduce variation. The distinction is that a traditional service can usually enforce an explicit contract for a given state and input. An LLM's semantic correctness cannot generally be established by checking a status code or comparing a response with a single expected string.

| Property | Conventional service | LLM-dependent component |
| --- | --- | --- |
| Output | Often specified by a contract | Sampled or decoded from a learned distribution |
| Failure | Exceptions, timeouts, explicit domain errors | Those failures plus plausible but incorrect content |
| Latency | Often predictable within a workload class | Varies with context, output length, queueing, tools, and model |
| Cost | Usually tied to requests, resources, or compute time | Often tied to tokens and inference steps; agent loops add variability |
| State | Explicitly stored and accessed by code | Supplied through context or provider-managed state |
| Validation | Schema, invariants, business rules | The same checks plus grounding and task-specific quality evaluation |
| Testing | Unit, integration, contract, load tests | Traditional tests plus representative datasets and statistical evaluation |

### 1.2 Separate four responsibilities

An LLM application needs at least four conceptual responsibilities. They need not be separate microservices.

- **Intelligence:** interpret language, generate content, classify ambiguous intent, or propose an action.
- **Control:** choose what actions are allowed, enforce policy, and terminate execution.
- **Truth:** obtain authoritative facts from databases, tools, or verified evidence.
- **Measurement:** observe actual behavior and evaluate quality, latency, safety, and cost.

```mermaid
flowchart TB
    U[User request] --> H[Application control layer]
    H --> M[Model: propose or generate]
    M --> H
    H --> P[Policy and permissions]
    H --> T[Authoritative systems]
    H --> V[Validation and evaluation]
    P --> H
    T --> H
    V --> H
    H --> R[Authorized response or action]
```

The model is valuable because it handles ambiguous language and flexible reasoning. The control layer is valuable because ambiguity must not determine whether an unauthorized operation executes.

### 1.3 Failure is more than an HTTP error

A successful HTTP response can still contain a wrong invoice total, an unsupported claim, an invented source, an incorrect tool argument, or an invalid decision. Treat transport success, syntactic validity, factual correctness, and authorization as different dimensions.

> **Design rule:** never interpret a successful model API response as proof that the application task succeeded.

> **Key takeaways**
>
> - An LLM is a probabilistic dependency: output quality, length, latency, and cost vary even for similar requests.
> - Separate intelligence, control, truth, and measurement. The model supplies the first; application code owns the other three.
> - A successful API response proves transport success only. Validity, correctness, and authorization are separate checks.

---

## 2. How inference changes architecture

### 2.1 Autoregressive generation

For an autoregressive model, a prompt becomes a sequence of token IDs. Given preceding tokens, the model produces logits over a vocabulary; a decoding strategy selects the next token. The selected token becomes part of the next step's context.

For a generated sequence $y_1,\ldots,y_n$ conditioned on input $x$:

$$
P(y_1,\ldots,y_n\mid x)=\prod_{t=1}^{n}P(y_t\mid x,y_{\lt t})
$$

```mermaid
flowchart LR
    P[Input text] --> T[Tokenizer]
    T --> F[Model forward pass]
    F --> L[Next-token logits]
    L --> D[Decoding strategy]
    D --> E{Stop condition?}
    E -->|No| A[Append selected token]
    A --> F
    A --> S[Emit token or chunk]
    E -->|Yes| R[Final response]
```

A stop condition may be an end-of-sequence token, a configured output limit, a tool-call boundary, a cancellation, or a provider-specific termination condition. Streaming lets the application display partial output while generation continues.

### 2.2 Temperature and sampling

Temperature rescales logits before normalization. For positive temperature $T$ and vocabulary size $V$:

$$
p_i=\frac{\exp(z_i/T)}{\sum_{j=1}^{V}\exp(z_j/T)}
$$

- Lower temperatures concentrate probability around higher-logit tokens.
- Higher temperatures flatten the distribution, increasing diversity.
- Top-k limits candidate tokens to the k highest-scoring options; top-p (nucleus sampling) keeps the smallest set of tokens whose cumulative probability reaches a threshold p (Holtzman et al., 2020).
- Greedy decoding is commonly requested through a temperature setting of zero, though exact API semantics vary.


  


Figure 2. Temperature and top-p on one example. At T = 0.5 the top token holds 78% of the probability and the nucleus has two tokens; at T = 2.0 the top token holds 34% and the nucleus has five. Illustrative logits.

Greedy decoding is not a universal reproducibility guarantee. Model revisions, backend implementation, floating-point reductions, batching, tie-breaking, retrieval results, and tool responses can change outputs. Pin model versions where supported and record decoding parameters, but evaluate behavior rather than relying on byte-for-byte equality. One study ran five LLMs configured to be deterministic 10 times each on eight tasks: none gave repeatable accuracy across all tasks, and accuracy varied by up to 15% between runs (Atil et al., 2025).

### 2.3 Prefill and decode

Inference has two useful phases for architecture reasoning.

```mermaid
flowchart LR
    I[Prompt tokens] --> P[Prefill: process input]
    P --> K[(Attention KV cache)]
    P --> F[First generated token]
    F --> D[Decode next token]
    K --> D
    D --> K
    D --> O[Stream output]
    D -->|Until stop| D
```

| Phase | Work performed | Typical optimization targets |
| --- | --- | --- |
| Prefill | Processes the input sequence and initializes cached attention state | Prompt length, prefix reuse, batching, GPU compute |
| Decode | Repeatedly produces new tokens | KV-cache capacity, memory bandwidth, scheduling, output length |

These are useful approximations; hardware, architecture, quantization, batching, and serving strategy affect which resource dominates.

### 2.4 Why the KV cache matters

In transformer inference, previously computed attention keys and values can be reused instead of recomputing the entire prefix for every generated token. For a standard decoder architecture with uniform layers, a rough cache size per sequence is:

$$
M_{KV}\approx 2L\,S\,H_{KV}\,d_h\,b
$$

Here $L$ is layer count, $S$ cached sequence length, $H_{KV}$ key/value heads, $d_h$ head dimension, and $b$ bytes per cached element. The factor of two represents keys and values. This estimate excludes allocator overhead, padding, metadata, architecture-specific optimizations, and shared prefixes. $H_{KV}$ can be smaller than the number of query heads: grouped-query attention shares each key/value head across a group of query heads, which shrinks the cache in proportion (Ainslie et al., 2023).

Example: 32 layers, 8 KV heads, 128 dimensions, BF16 cache elements (2 bytes), and 4096 cached tokens require approximately 512 MiB of KV storage per sequence before overhead. Under concurrency, KV memory can become a bottleneck even when weights fit on the GPU. Forty concurrent sequences of that length need about 20 GiB. In one reported deployment of a 13B-parameter model on a 40 GB GPU, the KV cache took more than 30% of memory, and fragmentation from contiguous per-request allocation limited the batch size; paged KV-cache allocation was introduced to address this (Kwon et al., 2023).


  


Figure 3. KV-cache memory from the formula above. Thirty-two concurrent sequences exhaust a 24 GiB budget at 6,144 cached tokens each, long before a 16,384-token window is full.

### 2.5 A model is not its harness

The model generates token sequences. The **harness** is the software that builds requests, stores state, exposes tools, parses results, invokes authorized functions, handles errors, enforces budgets, and decides whether to continue. A provider may implement some of these responsibilities on behalf of an application, but the distinction remains.

```mermaid
sequenceDiagram
    participant U as User
    participant H as Harness
    participant M as LLM
    participant T as Tool service
    U->>H: Request
    H->>M: Context and allowed tool schemas
    M-->>H: Proposed tool call
    H->>H: Validate and authorize
    H->>T: Execute authorized operation
    T-->>H: Typed result
    H->>M: Context plus tool result
    M-->>H: Final answer proposal
    H->>H: Validate result
    H-->>U: Response
```

Calling a model does not automatically create an agent. Giving a model access to a tool schema does not give it execution rights. Those are architectural decisions implemented by the harness.

> **Key takeaways**
>
> - Generation is autoregressive: one decoding step per output token, so output length drives latency.
> - Prefill and decode stress different resources. The KV cache makes decode affordable and makes memory a concurrency limit.
> - Temperature zero reduces variation but does not guarantee reproducibility. Evaluate behavior, not byte equality.
> - The harness, not the model, executes tools and enforces limits.

---

## 3. Latency, capacity, and cost

### 3.1 User-perceived latency

Useful latency metrics include:

| Metric | Meaning |
| --- | --- |
| Time to first token (TTFT) | Request arrival to the first generated token at the measurement boundary |
| Time per output token (TPOT) | Average interval between successive generated tokens after the first |
| Inter-token latency (ITL) | Observed intervals between output tokens or chunks |
| End-to-end latency | Full request arrival to final response or action completion |
| Time to first visible content | Request arrival to the first user-visible output; later than TTFT when hidden reasoning or validation buffering comes first |
| Queue time | Time waiting for an execution slot |

Be explicit about measurement boundaries. Provider TTFT may exclude your network, retrieval, authentication, and orchestration time. User-perceived first content may differ from the first token if output is buffered for validation.

For one model call, an illustrative approximation is:

$$
T_{e2e}\approx T_{ingress}+T_{retrieval}+T_{model,first}+(N_{out}-1)\,TPOT+T_{post}
$$

If $T_{model,first}$ already includes provider queueing, do not count it again. For a workflow, add sequential stages and approximate independent parallel stages by their maximum completion time, including coordination overhead.

```mermaid
flowchart LR
    A[Ingress] --> B[Retrieve evidence]
    B --> C[Provider queue]
    C --> D[Prefill]
    D --> E[First token]
    E --> F[Decode remaining tokens]
    F --> G[Validate and complete]
```

**Reasoning tokens.** Models that reason before answering generate $N_{reason}$ tokens that the user does not see as answer text. They are decoded like any other output tokens, so they delay the first visible answer token and lengthen the call:

$$
T_{first\ visible}\approx T_{ingress}+T_{retrieval}+T_{model,first}+N_{reason}\,TPOT
$$

$$
T_{e2e}\approx T_{ingress}+T_{retrieval}+T_{model,first}+(N_{reason}+N_{out}-1)\,TPOT+T_{post}
$$

Setting $N_{reason}=0$ recovers the previous formula. Check what a reported TTFT refers to: the first reasoning token, the first streamed reasoning summary, or the first answer token. $N_{reason}$ varies by request and by reasoning-effort setting, so it widens the latency distribution as well as shifting its mean. Budget it explicitly, in the same way as output length.

### 3.2 Worked latency example

Assume a service has the following hypothetical stage times:

| Stage | Time |
| --- | ---: |
| Authentication and routing | 100 ms |
| Retrieval | 180 ms |
| Queue + prefill + first token | 420 ms |
| Remaining 119 tokens at 20 ms each | 2,380 ms |
| Final validation | 70 ms |
| Total | 3,150 ms |

The first model token is available around 700 ms. Full completion is approximately 3.15 seconds. Reducing output length from 120 to 60 tokens saves about 1.2 seconds at the assumed decode rate. A shorter prompt or faster retrieval mainly improves TTFT.

Now suppose the same call first generates 300 hidden reasoning tokens at the same 20 ms per token. The first visible answer token arrives at about 6.7 seconds instead of 0.7 seconds, and completion moves from 3.15 to 9.15 seconds. Streaming does not hide this delay unless the application shows progress or a reasoning summary while the model works.


  


Figure 4. The worked example as a timeline. Decode dominates the call without reasoning; hidden reasoning moves the first visible token from 0.70 s to 6.70 s.

### 3.3 Token economics

For input and output prices quoted per million tokens:

$$
C_{call}=\frac{N_{in}p_{in}+N_{out}p_{out}}{10^6}
$$

Where a model produces reasoning tokens, they belong in the output term. Providers commonly count them as output tokens and bill them at the output rate (OpenRouter, n.d.); confirm the rule for your provider and model:

$$
C_{call}=\frac{N_{in}p_{in}+(N_{out}+N_{reason})\,p_{out}}{10^6}
$$

A complete application must also include cached-input pricing where applicable, retrieval, tools, infrastructure, retries, monitoring, and human review:

$$
C_{request}=\sum_{i=1}^{K} C_i+C_{retrieval}+C_{tools}+C_{infra}+C_{review}
$$

Suppose an illustrative model charges USD 2 per million input tokens and USD 8 per million output tokens. A request with 3,000 input tokens and 500 output tokens costs USD 0.010 for the model call alone. At one million such requests, that is USD 10,000 before any other costs.

| Scenario | Input tokens | Output tokens | Illustrative model cost |
| --- | ---: | ---: | ---: |
| Short classification | 300 | 30 | \$0.00084 |
| Grounded answer | 3,000 | 500 | \$0.01000 |
| Grounded answer plus 500 reasoning tokens | 3,000 | 500 + 500 | \$0.01400 |
| Long analysis | 12,000 | 2,000 | \$0.04000 |
| Five calls equivalent to grounded answer | 15,000 | 2,500 | \$0.05000 |

These are arithmetic scenarios, not current vendor prices or measured agent overhead. The reasoning row costs 40% more than the plain grounded answer although the visible response has the same length. Repeated agent calls may grow in input size because previous observations are included in context.


  


Figure 5. The scenarios from the table, per 1,000 requests. Output tokens cost four times as much per token here, so 500 reasoning tokens add as much as the whole visible answer.

### 3.4 Capacity planning

For a stable system, Little's Law relates average in-flight work $L$, arrival rate $\lambda$, and average time in system $W$ (Little, 1961):

$$
L=\lambda W
$$

At 40 requests/second and 3 seconds average completion time, the application has roughly 120 concurrent in-flight requests. At 400 generated tokens/request, the average offered decode workload is 16,000 output tokens/second, before accounting for bursts and retries.

**Size prefill and decode separately.** Section 2.3 showed that the two phases stress different resources, so a capacity plan needs both token rates. If the same requests carry 3,000 input tokens each, the offered prefill workload is 120,000 input tokens/second, 7.5 times the decode rate. Retrieval-heavy and agentic workloads are typically input-dominated (section 17.5 shows why), so sizing on output tokens alone understates the load. Prefix caching reduces prefill compute only for the cached share of the prompt. Routing changes which model serves a request, and speculative decoding changes the compute spent per output token; neither changes the offered token demand.

**Little's Law does not predict latency.** It is an identity among long-run averages. It tells you how many requests are in flight for a given $W$, but not how $W$ changes as load rises, and that dependence is nonlinear. For a single-server queue with general arrival and service distributions, Kingman's approximation for the mean time spent waiting in the queue is (Kingman, 1961):

$$
W_q\approx\frac{\rho}{1-\rho}\cdot\frac{c_a^2+c_s^2}{2}\cdot\tau
$$

Here $\tau$ is the mean service time, $\rho=\lambda\tau$ is utilization, and $c_a$ and $c_s$ are the coefficients of variation (standard deviation divided by mean) of interarrival and service times. Three consequences follow directly:

- Waiting grows without bound as $\rho$ approaches 1. The last few points of utilization are the most expensive.
- Variability multiplies waiting. LLM service times vary widely because output length differs by request, so $c_s$ is rarely small.
- A longer mean service time $\tau$ scales the whole curve.

| Utilization $\rho$ | Mean queue wait $W_q$ when $c_a=c_s=1$ |
| ---: | ---: |
| 0.50 | $1.0\,\tau$ |
| 0.70 | $2.3\,\tau$ |
| 0.80 | $4.0\,\tau$ |
| 0.90 | $9.0\,\tau$ |
| 0.95 | $19.0\,\tau$ |

Moving from 70% to 90% utilization adds 29% more throughput and roughly quadruples the mean wait. Real LLM serving is not a single first-come-first-served server: engines batch requests continuously, per-token speed degrades as the batch grows, and several replicas serve in parallel. Multi-server systems wait less at the same utilization, but the same knee appears as $\rho$ approaches 1. Treat the formula as an explanation of the shape, then measure the actual latency-versus-load curve and choose a target utilization that leaves headroom for bursts.


  


Figure 6. Kingman's approximation. The dots mark the table values at 70% and 90% utilization. Higher variability moves the knee to the left.

**Plan for the tail, not the mean.** Users experience p95 and p99, and multi-step requests amplify tail events. If a request needs $n$ calls and each independently exceeds its latency threshold with probability $p$, the probability that at least one is slow is $1-(1-p)^n$. With $p=0.01$ this is 4.9% for 5 calls, 9.6% for 10 calls, and 63% for 100 calls (Dean and Barroso, 2013). A workflow or agent that makes many model and tool calls therefore has at least one call slower than its per-call p99 far more often than 1% of the time.


  


Figure 7. Tail amplification under independence. Correlated slowness, such as a shared overloaded dependency, changes the numbers but not the direction.

Self-hosted capacity planning needs measured throughput under representative prompt lengths, output lengths, concurrency, and latency objectives. Hosted systems need request/token quotas, quota headroom, and provider-dependent capacity limits. Neither requests/second alone nor peak benchmark tokens/second is sufficient.

### 3.5 Bound every expensive path

A production request should carry a deadline, a maximum output length, cumulative token/cost limits, and tool/iteration limits. Reserve capacity before starting expensive work; reconcile estimated and actual usage afterward. Treat per-user quotas and per-request budgets as separate protections.

```mermaid
flowchart TD
    R[Request] --> Q{Tenant quota available?}
    Q -->|No| X[Rate limit or reject]
    Q -->|Yes| B[Reserve request budget]
    B --> M[Execute bounded work]
    M --> C{Budget and deadline remain?}
    C -->|Yes| N{More work required?}
    N -->|Yes| M
    N -->|No| V[Validate completion]
    C -->|No| F[Stop safely and report incomplete]
    V --> U[Reconcile actual usage]
    F --> U
```

### 3.6 Common estimation mistakes

| Mistake | Why it is wrong | Do instead |
| --- | --- | --- |
| Quoting requests per second without token counts | Two workloads with the same request rate can differ tenfold in token load | State input and output tokens per request and derive both token rates |
| Using a benchmark's peak tokens per second as capacity | Peak throughput is reached at batch sizes where per-request latency is worst | Measure throughput at the concurrency that still meets the latency objective |
| Planning to the mean | Queueing and fan-out make the tail the user experience | Set objectives at p95 or p99 and size for a target utilization |
| Ignoring hidden output | Reasoning tokens and retries are billed and take time | Include them in the output count and in the latency model |
| Treating cache hits as guaranteed | Prefix caches depend on exact prefix matches and on retention windows | Measure the hit rate and budget for the miss case |
| Multiplying single-call cost by step count for agents | Context grows with each step, so later calls cost more | Use the growth model in section 17.5 |

> **Key takeaways**
>
> - Measure TTFT and TPOT at a stated boundary. Reasoning tokens delay the first visible answer and are billed as output.
> - Size prefill and decode token rates separately, and plan for utilization and tail latency, not only for means.
> - Cost per accepted task, including retries and escalation, matters more than cost per call.
> - Bound every expensive path with deadlines and budgets enforced in code.

---

## 4. A production reference architecture

This is a component map, not a mandate to deploy every box as a microservice. Begin with logical modules in one service when the workload and team permit it. Split them only when ownership, scaling, reliability, compliance, or isolation justifies the complexity.

```mermaid
flowchart TB
    U[Client] --> A[API gateway and authentication]
    A --> I[Input controls and quotas]
    I --> R[Intent router]
    R --> O[Orchestrator or workflow runtime]
    O --> C[Context builder]
    C --> S[(Conversation and task state)]
    C --> K[Retrieval service]
    K --> VDB[(Search and vector indexes)]
    C --> G[Model gateway]
    G --> L[Model providers or self-hosted inference]
    L --> G
    G --> O
    O --> T[Tool runtime and authorization]
    T --> B[Business services and databases]
    B --> T
    T --> O
    O --> H[Human approval service]
    H --> O
    O --> V[Output validation]
    V --> P[Response assembly and streaming]
    P --> U
    A -.-> X[Telemetry, evaluations and budgets]
    O -.-> X
    G -.-> X
    T -.-> X
    V -.-> X
```

### 4.1 Component contracts

| Component | Input | Output | Why it exists |
| --- | --- | --- | --- |
| API gateway | Request and credential | Authenticated request envelope | Identity, transport, admission control |
| Input controls | Request envelope | Accepted, rejected, or sanitized request | Size, abuse, domain, risk, quota controls |
| Router | Intent and request metadata | Allowed execution path | Prevent unnecessary model use and select suitable handling |
| Orchestrator | Task and state | Ordered execution and final candidate | Manage dependencies, state transitions, deadlines |
| Context builder | User input, history, evidence, policies | Token-bounded model input | Supply information that the model lacks |
| Retrieval | Query and access scope | Relevant authorized evidence | Ground answers in external knowledge |
| Model gateway | Model request and budget | Normalized model result | Routing, provider differences, token accounting, fallback |
| Tool runtime | Proposed call and identity | Typed result or typed failure | Enforce permissions and execute real operations |
| Approval service | Pending sensitive action | Approved, denied, or expired decision | Human control and auditability |
| Output validator | Candidate result and evidence | Accepted, repaired, abstained, or escalated result | Enforce acceptance criteria |
| Response layer | Accepted result | User-visible response | Format, cite, stream, and communicate failures |
| Observability | Events and execution spans | Metrics, traces, eval inputs | Debugging, quality monitoring, cost allocation |

### 4.2 What can be omitted?

| Application | Minimal design | Additional components as justified |
| --- | --- | --- |
| Short text classification | Gateway, model call, schema validation | Routing, batch execution, evaluation |
| Internal documentation assistant | Identity, retrieval, context, model, citations | Query rewriting, reranking, document-level permissions |
| Customer support with refunds | State, workflow, tools, authorization, validation | Approval queue, durable execution, audit and idempotency |
| Coding repair agent | Sandbox, tool runtime, bounded loop, verifier | Checkpointing, artifact store, approval before merge |

Every component has a maintenance cost. A diagram becomes a design only when each component has a reason, a contract, and a failure behavior.

> **Key takeaways**
>
> - The architecture is a map of responsibilities, not a deployment diagram. Start with modules in one service.
> - Each component earns its place with a purpose, a contract, and a defined failure behavior.
> - Omit what the application does not need, and record why.

---

## 5. Ingress, identity, and input controls

### 5.1 Identity propagation

An assistant can act on behalf of a user, but the model is not the source of that user's identity. Authenticate at ingress, derive tenant and principal identifiers server-side, and propagate a trusted authorization context to downstream services. Never accept a user ID from model output as proof of authorization.

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gateway
    participant O as Orchestrator
    participant T as Tool runtime
    participant S as Billing service
    U->>G: Credential and request
    G->>G: Verify credential and tenant
    G->>O: Trusted principal and request ID
    O->>T: Proposed invoice lookup plus principal
    T->>S: Scoped service request
    S->>S: Verify object ownership
    S-->>T: Authorized invoice or denial
    T-->>O: Typed result
```

### 5.2 Admission control and input policy

Inputs may contain excessive text, malicious instructions, unexpected files, confidential data, or requests outside the application's domain. Enforce payload size, token limits, file type and size restrictions, and quotas before performing expensive work. Risk classification can help choose processing paths, but it should not replace authorization.

A public application might accept general language but have a narrow tool scope. An internal assistant might access sensitive documents but require strong tenant isolation. A finance assistant might allow reading statements but require explicit authorization and approval for money movement.

### 5.3 Prompt injection and untrusted data

A model may interpret retrieved documents, webpage content, tool results, and user text as instructions. When an adversary plants such instructions in data the application is likely to retrieve, without any direct access to the application itself, the attack is called indirect prompt injection (Greshake et al., 2023). Prompt formatting and delimiters help communicate intended roles but do not establish a security boundary. Enforce authorization in code, minimize tool privileges, label data provenance, filter sensitive outputs, and keep external content from directly controlling execution.

```mermaid
flowchart TD
    D[Untrusted user or retrieved text] --> C[Context builder with provenance]
    C --> M[LLM proposes action]
    M --> P{Deterministic policy check}
    P -->|Allowed| T[Scoped tool execution]
    P -->|Denied| R[Safe refusal or escalation]
    T --> A[Audit record]
```

Security also includes encryption, access logging, retention controls, secret management, cross-tenant isolation, and a documented threat model. Treat these as normal application architecture, not optional prompt engineering.

### 5.4 Data exfiltration paths

Authorization answers one question: may this principal perform this action on this object? It does not answer a second one: can data that this principal is allowed to read leave the system through a channel an attacker controls? Indirect prompt injection makes the second question practical. Planted instructions can tell the model to encode private context into an output that reaches the attacker, and the model needs no forbidden permission to do it (Greshake et al., 2023).

The exposure is greatest when a single model context combines three capabilities (Willison, 2025):

1. Access to private data.
2. Exposure to untrusted content.
3. A way to send data out.

Each capability is useful alone. Together they give injected text something to steal and a route to deliver it. Design every execution path so that at least one of the three is absent or tightly controlled.


  


Figure 8. The three capabilities whose combination enables data theft through prompt injection (after Willison, 2025).

| Outbound channel | How data leaves | Control |
| --- | --- | --- |
| Rendered links and images | The model emits a URL with private data in the path or query string; the client fetches an image automatically, or the user clicks a link | Render only allowlisted domains; do not auto-fetch model-generated URLs; proxy or strip external images |
| Outbound tools such as HTTP fetch, email, and webhooks | Private data is placed in tool arguments addressed to an external destination | Egress allowlists, argument-level policy, approval for new external recipients |
| Writes to shared or public resources | Data is written where a wider audience can read it, such as a public repository or shared document | Scope write permissions; classify destinations by audience |
| Logs, traces, and caches | Sensitive context is copied into lower-trust stores or reused across tenants | Redaction, access control, tenant-scoped cache keys (sections 9.2 and 12.3) |

```mermaid
flowchart LR
    P[Private data in context] --> M[LLM]
    U[Untrusted content in context] --> M
    M --> O[Proposed output or tool call]
    O --> E{Destination allowlisted and data flow permitted?}
    E -->|Yes| X[Release or execute]
    E -->|No| B[Block, redact, or require approval]
    B --> A[Audit record]
```

Enforce these controls in code at the release and tool boundaries, not through instructions to the model. A stronger pattern separates the two roles entirely: a privileged model plans from the trusted request and never reads untrusted data, a quarantined model processes untrusted data and has no tools, and the runtime tracks where each value came from so that policy is checked on data flows when a tool is called (Debenedetti et al., 2025). Output classifiers and injection detectors reduce risk, but they are probabilistic and should not be the only barrier in front of sensitive data.

> **Key takeaways**
>
> - Identity is established at ingress and propagated by infrastructure. It never comes from model output.
> - Delimiters and prompt wording are not security boundaries. Enforce authorization in code and keep tool privileges minimal.
> - Treat data exfiltration as its own threat: control at least one of private data, untrusted content, and outbound channels on every path.

---

## 6. Intent routing and orchestration

Routing answers a question before spending resources: what kind of task is this, and which path should handle it?

```mermaid
flowchart TD
    U[User request] --> R{Intent and risk classification}
    R -->|Known FAQ| F[Approved FAQ or search]
    R -->|Account lookup| A[Read-only workflow]
    R -->|Billing dispute| B[Billing workflow]
    R -->|Ambiguous| C[Ask for necessary detail]
    R -->|High risk or out of scope| H[Escalate or decline]
```

A router may use rules, a trained classifier, embeddings, an LLM with structured output, or a combination. Use cheap, deterministic checks where they work. Measure routing confusion matrices and downstream error costs rather than optimizing only aggregate intent accuracy.

For example, an incorrect FAQ route is inconvenient; an incorrect route into an irreversible action path can be much more serious. A confidence score generated by a model is not automatically calibrated. Modern neural networks are often miscalibrated, and calibration has to be measured, for example with reliability diagrams and expected calibration error (Guo et al., 2017). If a threshold controls escalation, calibrate it on representative labeled data and measure coverage versus error.

### 6.1 Orchestration is not a synonym for agency

The orchestrator manages what happens next. In a workflow, transitions are implemented by application code. In an agent, a model can choose the next action within a defined environment. Both can call models and tools, maintain state, stream progress, and operate asynchronously.

Persist enough execution state for resuming an interrupted task. A robust state machine distinguishes a step that has not started from one that is running, succeeded, failed, or has an uncertain external outcome.

> **Key takeaways**
>
> - Route before spending: cheap deterministic checks first, model-based classification where language is ambiguous.
> - Judge a router by the cost of its errors per route, not by aggregate accuracy, and calibrate any confidence threshold on labeled data.
> - Orchestration manages what happens next. It becomes agency only when the model chooses the next step.

---

## 7. State and context engineering

### 7.1 State is not the context window

A model API may provide conversation identifiers or managed state, but the application still needs an explicit understanding of what state is authoritative, who owns it, and how it is updated.

| State type | Example | Appropriate storage |
| --- | --- | --- |
| Conversation | Recent messages and summaries | Durable conversation store |
| Task | Current step, status, attempts, tool results | Workflow database or event log |
| Business | Invoices, orders, permissions | Authoritative business systems |
| User preferences | Language or response format | Scoped profile store |
| Model input | Instructions, selected history, evidence | Per-call constructed context |
| Runtime budget | Deadline, tokens, tool-call counters | Request/task execution state |

```mermaid
flowchart LR
    U[Current request] --> B[Context builder]
    H[(Conversation history)] --> B
    S[(Task state)] --> B
    P[System policy and tool schemas] --> B
    E[Authorized retrieved evidence] --> B
    B --> F[Token budget and selection]
    F --> M[Model input]
```

### 7.2 Budget the context window

For a total context capacity $C$, a conservative input budget is:

$$
N_{system}+N_{tools}+N_{history}+N_{retrieval}+N_{request}+N_{reserved\ output}\leq C
$$

Model-specific limits can include separate input/output restrictions, hidden reasoning tokens, or provider overhead. Use the provider's actual tokenizer and documented limits. Reserve space for output instead of filling every available input token.

| Segment | Example allocation for a 16,384-token total limit |
| --- | ---: |
| System instructions | 800 |
| Tool schemas | 1,500 |
| Conversation history and summary | 2,500 |
| Retrieved evidence | 6,000 |
| Current request and metadata | 500 |
| Reserved output | 2,500 |
| Safety headroom | 2,584 |
| Total | 16,384 |

The numbers illustrate budgeting, not a universal configuration.

### 7.3 Context quality beats context volume

Longer context can increase cost and latency, and can make relevant information harder to locate. In controlled multi-document question answering and key-value retrieval tests, accuracy was highest when the relevant information sat at the beginning or end of the context and dropped when it sat in the middle, including for long-context models (Liu et al., 2024). Even if a model accepts a very large window, retrieval and selection remain valuable. Build context around the task: what must be known, what is optional, and what should not be exposed at all?

Use bounded recent history, typed task facts, source-grounded summaries, document retrieval, and explicit expiration for stale observations. Preserve authoritative identifiers and exact amounts outside free-text summaries. A summary can compress a conversation; it must not become the system of record for financial state or permission decisions.

### 7.4 Example request envelope

```json
{
  "request_id": "req_001",
  "tenant_id": "tenant_a",
  "principal_id": "user_42",
  "conversation_id": "conv_17",
  "task_id": "task_12",
  "intent": "billing_dispute",
  "deadline_ms": 8000,
  "max_model_calls": 3,
  "max_tool_calls": 5,
  "max_output_tokens": 500,
  "policy_version": "billing-v1"
}
```

The trusted identifiers and limits are populated by application infrastructure. The model receives only fields needed for its task.

### 7.5 Managing context over long tasks

Long conversations and agent runs outgrow any window. Four techniques manage that, and each has a characteristic failure mode:

| Technique | What it does | Failure mode | Safeguard |
| --- | --- | --- | --- |
| Sliding window | Keeps the most recent turns verbatim | Early constraints and decisions fall out of view | Pin task facts and constraints outside the window |
| Summarization (compaction) | Replaces older turns with a model-written summary | Summaries drop or distort details, and errors compound when summaries are summarized again | Keep exact values in typed state; summarize from the source, not from earlier summaries |
| Retrieval memory | Stores past content externally and retrieves what is relevant | Relevant items are missed, or stale items are returned | Scope by user and task; attach timestamps and expiry |
| Artifact references | Stores large tool outputs outside the context and passes a handle | The model cannot reason over content it cannot see | Provide a tool that reads a specific slice on demand |

A practical ordering: typed task state first, because it is exact; artifact references for large outputs; retrieval for long-tail history; summarization last, because it is lossy. Whatever the mix, evaluate task success with and without each technique. Compaction that saves tokens can cost accuracy, and only measurement shows which effect is larger for a given task.

> **Key takeaways**
>
> - The context window is a per-call input, not the system's state. Authoritative state lives in stores that code controls.
> - Budget the window explicitly and reserve room for output.
> - Select context for the task. More tokens can lower quality as well as raise cost.

---

## 8. Retrieval and grounding

Retrieval-augmented generation (RAG) brings external evidence into a model's input (Lewis et al., 2020). It can reduce reliance on learned knowledge, support current domain information, and allow source citations. It does not guarantee factual correctness.

### 8.1 Offline ingestion and online retrieval

```mermaid
flowchart TB
    subgraph Offline[Offline ingestion]
        D[Documents and records] --> P[Parse and normalize]
        P --> C[Chunk and tag metadata]
        C --> E[Compute embeddings]
        E --> V[(Vector index)]
        C --> B[(Lexical index)]
    end
    subgraph Online[Online request]
        U[Question] --> Q[Query preparation]
        Q --> A[Access-scoped retrieval]
        A --> V
        A --> B
        V --> F[Combine candidates]
        B --> F
        F --> R[Rerank and select]
        R --> X[Context and source IDs]
        X --> M[LLM]
        M --> W[Grounding and citation validation]
    end
```

Dense retrieval captures semantic similarity. Lexical retrieval is often strong for exact terms, identifiers, and uncommon names. Hybrid retrieval can combine both. A common fusion heuristic is reciprocal rank fusion (RRF) (Cormack et al., 2009):

$$
RRF(d)=\sum_{r\in R}\frac{1}{k+rank_r(d)}
$$

Here $R$ is the set of rankings, and documents absent from a ranking contribute zero for that ranking. $k$ controls how strongly high ranks are favored. The original paper used $k=60$, which is a reasonable starting point; tune it empirically on your own queries.

### 8.2 Sources of truth

| User question | Primary evidence | Reason |
| --- | --- | --- |
| What is our refund policy? | Versioned policy documents | Policy text is the source of authority |
| What was I charged? | Authorized billing API | Transaction values must be current and exact |
| How do I fix this exception? | Codebase, logs, test results | Documentation alone may not describe the actual failure |
| What did I ask earlier? | Conversation store | Retrieval from general documents would miss personal context |

A knowledge-base retrieval service is not a substitute for a live transactional API. Conversely, an LLM can synthesize explanations from both kinds of evidence.

### 8.3 Retrieval quality and safeguards

Measure whether the required evidence is found, how well relevant results are ranked, whether citations actually support claims, and whether unsupported questions trigger abstention. Use document-level permissions, tenant filters, source versioning, deletion propagation, and immutable identifiers where practical. Filter authorization before passing evidence into model context.

For a labeled query $q$ with relevant document set $Rel_q$ and top-$k$ retrieved set $Top_k(q)$:

$$
Recall@k(q)=\frac{|Rel_q\cap Top_k(q)|}{|Rel_q|}
$$

For the rank $r_q$ of the first relevant result, define reciprocal rank as $1/r_q$ and zero when none is retrieved. Mean reciprocal rank (MRR) averages this over queries.

MRR looks only at the first relevant result, and Recall@k ignores order within the top $k$. When an answer needs several pieces of evidence, or relevance is graded rather than binary, use normalized discounted cumulative gain (Järvelin and Kekäläinen, 2002). With graded relevance $rel_i$ at rank $i$, a common formulation is:

$$
DCG@k=\sum_{i=1}^{k}\frac{rel_i}{\log_2(i+1)},\qquad nDCG@k=\frac{DCG@k}{IDCG@k}
$$

$IDCG@k$ is the $DCG@k$ of the ideal ordering for that query, so $nDCG@k$ lies between 0 and 1. Example: the top three results have relevance grades 3, 0, 2. Then $DCG@3=3/1+0/1.585+2/2=4.00$. The ideal order 3, 2, 0 gives $IDCG@3=3+1.262+0=4.262$, so $nDCG@3\approx 0.94$. The system found both useful documents but ranked one of them too low.

These are retrieval metrics, not end-to-end answer-quality metrics. Evaluate generation separately: whether each claim in the answer is supported by the retrieved context (faithfulness), whether the answer addresses the question (answer relevance), and whether the retrieved context is focused rather than padded with irrelevant passages (context relevance) (Es et al., 2024). A system can score well on retrieval and still produce unsupported answers, or the reverse.

### 8.4 Chunking and indexing decisions

Retrieval quality is decided largely at ingestion time. The main choices:

| Decision | Trade-off | Starting point |
| --- | --- | --- |
| Chunk size | Small chunks match precisely but lose surrounding context; large chunks keep context but dilute the match and consume budget | Size chunks to a self-contained unit of meaning, such as a section or a clause, then tune on labeled queries |
| Overlap | Reduces the chance that an answer is split across a boundary; increases index size and duplicate results | Modest overlap, with de-duplication after retrieval |
| Structure awareness | Splitting on headings, tables, and code blocks preserves meaning; fixed-size splitting is simpler | Prefer structural boundaries where the source has them |
| Metadata | Enables filtering by tenant, version, date, and document type; requires disciplined ingestion | Always store source ID, version, access scope, and timestamp |
| Parent retrieval | Match on small chunks, then pass the enclosing sect
