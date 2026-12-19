# hill-climbing — index

This folder covers hill climbing as Google proposes it: improving a generative or agentic system step by step against measurable metrics, through an eight-step loop and a toolbox of changes organized by the layer of the system they land in.

## Sources

- [Agent Evaluation and Hill Climbing (Google Cloud Skills)](https://partner.skills.google/paths/4306): Google's learning path on establishing baseline metrics and improving agents iteratively. The loop and the toolbox in this folder follow it.

## How to read this folder

- **Before:** [google-lifecycle.md](../google-lifecycle.md), whose stage 5 is where hill climbing sits and which defines evals, traces and baselines, and [evaluation-plan.md](../evals/evaluation-plan.md), the plan the loop re-runs on every iteration.
- **Order:** the loop first, since it says when and how to change anything and names the six layers. Then the layers from the model outward (model and prompt, tools, then context, agent design and the system around it). Latency and cost come last because they cut across every layer.
- **After:** [ai-app-lifecycle.md](../ai-app-lifecycle.md#6.%20Hill%20climb%20/%20optimize), for the decision that follows a climb: whether the result beats the baseline and covers the eval sets.

## Files (in reading order)

**The process**

- [hill-climb-loop.md](hill-climb-loop.md): the eight-step loop (two setup steps, six that repeat), the hypothesis template, one change at a time and measuring against run-to-run noise, why to diagnose before changing anything, automated hill climbing, what to suspect when the climb stalls, and the six layers where a change can land. Read when: you need how to run a hill climb, how to write and prioritize a hypothesis, how to tell a real improvement from noise, or which layer a change belongs to.

**The toolbox, by layer**

- [model-and-prompt-layers.md](model-and-prompt-layers.md): swapping the model across capability tiers, generation parameters, full fine-tuning vs parameter-efficient fine-tuning (PEFT, LoRA), and the prompt layer with its two self-improving techniques, in-distribution prompting and prompt refinement. Read when: you need whether to swap, tune or re-prompt, or how to have a model improve its own instructions from a real failure.
- [tool-layer.md](tool-layer.md): the D.U.M.B. principles for a tool a model can't misuse, the three tool errors (selection, calling, understanding) and the fixes for each, the tool ablation study, dynamic tool loading, why a raw enterprise API makes a poor tool, and the risk of third-party tool servers. Read when: an agent picks the wrong tool, calls one badly or misreads its result, or you have too many tools.
- [context-agent-and-system-layers.md](context-agent-and-system-layers.md): context management and framework settings as levers, the four ways RAG fails and the levers that fix them, splitting and fusing agent steps, four structural patterns (parallelization, loop boundaries, supervisor-worker, verification), and the interface or human gate around the system. Read when: a RAG system returns wrong context, an agent is slow, stuck or too broad, or the fix is outside the agent.

**Beside quality**

- [latency-and-cost.md](latency-and-cost.md): the quality, cost and latency triangle, percentiles and the p99, time to first and last token, the groups of latency levers, and why cost is a technical metric from the start. Read when: you need to cut latency or cost without losing quality, or how to measure latency.
