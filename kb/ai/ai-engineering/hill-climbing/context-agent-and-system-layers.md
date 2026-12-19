# The framework and context, agent design, and system layers

This file covers the last three layers of the hill climbing toolbox: the framework and context layer (context management, the four ways RAG fails and the levers to fix it, framework settings), the agent design layer (the order of model calls, splitting and fusing steps, four structural patterns) and the system and UX layer (changes outside the agent, and the human-in-the-loop gate).

They are three of the six layers in [hill-climb-loop.md](hill-climb-loop.md#Where%20the%20change%20goes%20six%20layers).

## The framework and context layer

This layer covers managing context, improving Retrieval-Augmented Generation (RAG) and tuning the framework's configuration.

One of the most important functions of an agent framework (or a library such as the AI SDK) is **context management**: how the framework decides what the model sees on each call. Its settings aren't defaults to accept. Compaction thresholds, buffer sizes and the system instructions used to summarize history are levers you can climb to improve quality, cost or latency. The strategies behind them are in [prompt-and-context-engineering.md](../prompt-and-context-engineering.md#Compaction%20strategies).

### RAG

What RAG is, its five components and the classical and agentic forms are in [core-concepts.md](../../core-concepts.md#Retrieval-augmented%20generation%20%28RAG%29). This section covers how to improve one that underperforms.

Get retrieval wrong and even a strong model generates wrong answers grounded in the wrong context. When RAG underperforms, the failure usually falls into one of four modes:

| Failure mode | What happens |
|---|---|
| Low retrieval recall | The search doesn't return the chunks that contain the answer, so the model never sees the context it needs |
| Context window pollution | Too many or too-long chunks crowd the context and distract the model with irrelevant detail |
| Lost in the middle | The model misses a key detail because it sits in the middle of a long retrieved context |
| Out-of-date vector index | The index holds stale or duplicate records, so retrieval returns wrong or redundant content |

The levers to fix them. Change one at a time, as anywhere in the loop, and watch retrieval recall and answer quality together:

| Lever | What to change | Watch out for |
|---|---|---|
| Search parameters | Chunk size, chunk overlap and the number of items retrieved (K). K can also be adjusted per query, from the similarity of the returned chunks to each other or to the query | Raising K improves recall but costs latency and tokens and can pollute the context, so tune it deliberately |
| Reranking | Add a reranking step, or swap in a better reranker | A better reranker often beats simply retrieving more chunks |
| Query rewriting | Add a rewriting step, or have it decompose the query into several specific searches | It almost always outperforms RAG done only with query-to-chunk embeddings |
| Response structure | Give the returned chunks clear boundaries, such as numbered XML tags or markdown headers | It helps the model reason over the chunks, and helps against lost-in-the-middle |

What chunking, query rewriting and reranking are, and how each works, is in [core-concepts.md](../../core-concepts.md#Chunking), [core-concepts.md](../../core-concepts.md#Query%20rewriting) and [core-concepts.md](../../core-concepts.md#Reranking). This table only says what to tune.

## The agent design layer

This layer covers decomposing and fusing tasks and changing the structure of a multi-agent system.

The order of an agent's model calls is itself a powerful lever. What calls happen, in what order and under what conditions shapes output quality and the other metrics. For example, a task that compares summaries of several large documents is limited by the context window, but it can be managed by loading and summarizing the documents one at a time and then comparing the summaries.

### Splitting and fusing steps

The basic unit of agent redesign is splitting steps apart or fusing them together.

| | Step decomposition | Step fusing |
|---|---|---|
| What it does | Breaks one complex step into explicit sequential phases, each its own model call. Parsing, retrieval, planning, drafting and verification can each be a step | Combines several distinct steps into one. Extraction, verification, format validation and XML conversion can become one step |
| Gain | Less reasoning load per step, so fewer hallucinations and errors | Less latency and token overhead |
| Cost | More steps, so more latency and tokens | More reasoning burden in a single call, which can reduce output quality |

### Four structural patterns

Each pattern targets a specific failure mode:

| Pattern | What it is | The failure it targets |
|---|---|---|
| Parallelization | Run independent subtasks on concurrent subagents | Latency |
| Explicit loop boundaries | Add a loop counter, state trackers and error fallbacks | An agent stuck in a loop |
| Supervisor-worker | Split a monolithic agent that holds many tools and does many things into a top-level orchestrator that delegates to narrow, specialized subagents | Poor tool selection and context bloat |
| Verification | Add a critic or validation model call, or deterministic checks, to catch issues before the response goes out. It can run every turn of a looping agent and can be an autorater applying a rubric | Errors reaching the user |

These match the workflow patterns in [agent-orchestration.md](../agent-orchestration.md#Workflow%20patterns): parallelization, orchestrator-workers (supervisor-worker) and evaluator-optimizer (verification). The token multiplier of fanning out is in [agent-orchestration.md](../agent-orchestration.md#What%20orchestrator-workers%20costs), so judge a parallelization or supervisor-worker change on cost as well as latency.

## The system and UX layer

This layer covers changing things outside the agent or system, such as altering system dependencies and revisiting how users interact with the output.

The most effective redesign for an issue is often a better interface or a human-in-the-loop gate. The more damage an unchecked error can do, the more the system needs either near-perfect quality or a human in the path. [agent-orchestration.md](../agent-orchestration.md#Human-in-the-loop%20checkpoints) lists where a checkpoint belongs, and [google-lifecycle.md](../google-lifecycle.md#3.%20Design%20and%20build) shows a chatbot redesigned from fully automated to a human confirming each refund.

## Related

- [hill-climb-loop.md](hill-climb-loop.md): the loop these layers are changed within.
- [core-concepts.md](../../core-concepts.md): chunking, query rewriting and reranking, the mechanics behind the RAG levers.
- [prompt-and-context-engineering.md](../prompt-and-context-engineering.md): compaction and the four strategies for staying in budget are the context-management settings that can be climbed.
- [agent-orchestration.md](../agent-orchestration.md): the workflow patterns behind the four structural patterns, and the human-in-the-loop checkpoints behind the system layer.
- [tool-layer.md](tool-layer.md): splitting an agent into subagents with a subset of the tools each is also a fix for tool-selection errors.
- [latency-and-cost.md](latency-and-cost.md): splitting steps adds latency and tokens and fusing removes them, so the structure of the agent is also a latency and cost lever.
