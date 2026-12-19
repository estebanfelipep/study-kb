# Hill climbing latency and cost

This file covers the two metrics that sit beside quality when hill climbing: the quality, cost and latency triangle, how to measure latency (percentiles, time to first and last token), the groups of levers that cut it, and why cost is a technical metric from day one.

Both cut across all six layers in [hill-climb-loop.md](hill-climb-loop.md#Where%20the%20change%20goes%20six%20layers), so a change in any layer is judged on all three metrics.

## The quality, cost and latency triangle

The three metrics pull against each other:

```
                          QUALITY
                            /\
                           /  \
      better quality      /    \      lower cost often
      often adds         /      \     adds latency
      latency           /        \
                       /__________\
                    COST        LATENCY

           lower cost often reduces quality
```

| Edge | The pull | Example |
|---|---|---|
| Quality and latency | Improving quality often increases latency | More retrieval context, larger models |
| Cost and quality | Lowering cost often reduces quality | A cheaper model tier, less context |
| Cost and latency | Lowering cost often increases latency | A batch processing tier |

This is why the first step of the loop folds cost and latency into the objectives, possibly as one combined score. See [hill-climb-loop.md](hill-climb-loop.md#The%20loop).

## Latency

The best output quality usually means high latency and cost.

Measure latency in percentiles, not averages, because averages hide the slow tail. The **p99** (the latency the slowest 1% of requests are at or beyond) is where users feel latency problems most acutely.

The levers fall into groups:

| Lever group | What to do | Notes |
|---|---|---|
| UX and interface | Stream and disclose progressively, to improve the perceived time to first token (TTFT) even when the time to last token (TTLT) is unchanged | Often the easiest win when the system is user-facing |
| Model size | Use a smaller model | Smaller runs faster: in Google's family, Flash-Lite is faster than Flash, which is faster than Pro. See [model-and-prompt-layers.md](model-and-prompt-layers.md#Swapping%20the%20model) |
| Generation parameters | Reduce thinking to keep internal thoughts short, or cap the output length | Reduce thinking first, then add a cap. A hard cap can truncate responses and change quality unpredictably |
| Caching | Track the cache hit ratio and the latency gain a hit brings | [prompt-and-context-engineering.md](../prompt-and-context-engineering.md#Prompt%20caching%20and%20token%20counting) |
| Prompt engineering | Require concise responses, use short few-shot examples and token-efficient data formats for tools | |
| Rearchitecting workflows | Combine sequential calls, parallelize independent steps, route simple subtasks to smaller models | [context-agent-and-system-layers.md](context-agent-and-system-layers.md#Splitting%20and%20fusing%20steps) |
| PEFT | Use parameter-efficient fine-tuning to drop few-shot examples and shrink the instructions | Complex and expensive, so a late-stage lever. See [model-and-prompt-layers.md](model-and-prompt-layers.md#Fine-tuning) |

[claude-api-foundations.md](../claude-api-foundations.md#Streaming) covers streaming and [claude-api-foundations.md](../claude-api-foundations.md#Extended%20thinking) the thinking cost.

## Cost

Cost belongs in the evaluation plan from day one. Many quality improvements raise cost, while many latency fixes lower it. Cost is not a finance issue to address afterward. It is a technical metric you optimize from the start.

The per-call instrumentation that makes cost measurable and the budget it is checked against are in [design-document.md](../design-document.md#Cost%20and%20latency%20budget%20in%20detail).

## Related

- [hill-climb-loop.md](hill-climb-loop.md): the loop that compares each iteration's quality, cost and latency with the baseline.
- [design-document.md](../design-document.md): sets the cost and latency budget before the build. Its lever table is the budgeting view of the same levers this file climbs.
- [model-and-prompt-layers.md](model-and-prompt-layers.md): the model swap, generation parameters and PEFT levers that appear in the latency table.
- [context-agent-and-system-layers.md](context-agent-and-system-layers.md): the agent redesign levers, where splitting adds latency and tokens and fusing removes them.
- [evaluation-plan.md](../evals/evaluation-plan.md): the plan that holds cost and latency among its metrics from the start.
