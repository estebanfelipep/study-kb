# The hill climb loop

This file covers the eight-step loop Google proposes for hill climbing a generative or agentic system (two setup steps, six that repeat), how to write and prioritize a hypothesis, why to diagnose before changing anything, automated hill climbing, what to check when the climb stalls, and the six layers where a change can land.

It expands stage 5 of [google-lifecycle.md](../google-lifecycle.md#5.%20Optimize%20and%20hill%20climb), which shows the loop on the refund chatbot, and step 6 of [ai-app-lifecycle.md](../ai-app-lifecycle.md#6.%20Hill%20climb%20/%20optimize), which decides from its result whether to ship.

## The loop

```mermaid
flowchart TD
    subgraph PRE["Pre-hill climbing (run once)"]
        S1["1 Formalize evaluation<br/>and objectives"]
        S2["2 Establish a baseline"]
        S1 --> S2
    end
    subgraph LOOP["The hill climbing loop (repeat)"]
        S3["3 Analyze failure patterns"]
        S4["4 Formulate hypotheses"]
        S5["5 Prioritize hypotheses"]
        S6["6 Implement one change"]
        S7["7 Measure and compare"]
        S8["8 Iterate"]
        S3 --> S4 --> S5 --> S6 --> S7 --> S8
    end
    S2 --> S3
    S8 -- "next iteration" --> S3
    S8 -. "revisit objectives" .-> S1
```

| # | Step | What you do | The trap it guards against |
|---|---|---|---|
| 1 | Formalize evaluation and objectives | Write the evaluation plan and a definition of "good enough" tied to organizational priorities. Decide which metrics matter and how much | Treating quality as the only metric. Fold cost and latency into the objectives, even combining them with quality into a single score to climb |
| 2 | Establish a baseline | Run the evaluation on the current system and record quality, cost, latency and any other metric that matters | A wrong or incomplete baseline corrupts every later decision. A metric the baseline misses can be broken without anyone noticing |
| 3 | Analyze failure patterns | Read the metrics and the trajectories to find where the system fails | Fixing too early. This step locates failures and does not yet fix them |
| 4 | Formulate hypotheses | Write each candidate change as a prediction (below) | A hypothesis with no mechanism teaches nothing when it fails |
| 5 | Prioritize hypotheses | Weigh effort and time to test, likelihood of success and value of the predicted gain. Take the cheap, easy, high-payoff ones first | Testing everything at once |
| 6 | Implement one change | Make the smallest change that tests the idea | Changing two things at once, so a moved score can't be attributed |
| 7 | Measure and compare | Run some or all of the evaluation plan and compare with the baseline and earlier iterations | Judging a change against run-to-run noise |
| 8 | Iterate | Go back to step 3 with the next hypothesis, or revisit the objectives | Slow loops. Favor small, quick experiments over slow, exhaustive ones |

## Setup: steps 1 and 2

Steps 1 and 2 run once, before the first climb. The evaluation plan is built in [evaluation-plan.md](../evals/evaluation-plan.md), and the baseline is the live version's scores, defined in [ai-app-lifecycle.md](../ai-app-lifecycle.md#6.%20Hill%20climb%20/%20optimize).

Step 8 can send the loop back to step 1 instead of step 3. That happens when the loop shows the team was measuring the wrong thing, so the metrics change and a new baseline follows.

## Each iteration: steps 3 to 8

### A hypothesis predicts a change in metrics

A good hypothesis predicts a specific change in metrics from a specific change to the system. This template keeps it precise:

```
If I change X in the system,
then metric A improves while metrics B and C hold,
because <mechanism>.
```

Naming the mechanism forces you to explain why the change should work, so a failed experiment is informative and not just disappointing. Naming B and C as metrics that must hold is the guard against improving a tracked metric while quietly breaking another.

The X in the template should imply the [layer](#Where%20the%20change%20goes%20six%20layers) where the fix can or should take place: 
- "the escalation triggers in the routing agent's prompt" is a prompt-layer change, 
- while "swap to a smaller model" is a model-layer one. 

If X doesn't point to a layer, the diagnosis in step 3 isn't finished.

The layer also prices the test for step 5, since layers differ in effort and risk. A prompt edit is cheap, and fine-tuning is a late-stage lever ([model-and-prompt-layers.md](model-and-prompt-layers.md#Fine-tuning)). A hypothesis whose X spans two layers is two hypotheses, tested one after the other.

### One change at a time

If you rewrite the prompt and swap the model and the score moves, you don't know which edit did it. One change per iteration is the only way to attribute a metric change to a system change.

### Measure against noise

A generative model is non-deterministic, so a single run can mislead you. Repeat the evaluation enough that a change is judged against run-to-run noise.

| Result of the comparison | What happens |
|---|---|
| The change clearly rises above the noise | It becomes the new baseline |
| It doesn't | Revert it |

## Diagnose before you adjust anything

Blind tweaks cause regressions because a generative or agentic system has many interacting parts:

- A prompt edit that fixes one failure can break something else.
- A model swap that raises quality can exceed the latency budget.
- Changing a system without a diagnosis tends to trade a visible problem for an invisible one. The fix may treat a symptom while the root cause sits in a different layer and shows up later in a different form.

Diagnosis is finding the "why": locating where the system fails and understanding the mechanism behind it. The hypothesis template's "because" is what diagnosis supplies. Without it the hypothesis is a wish, not an educated guess.

[google-lifecycle.md](../google-lifecycle.md#Diagnose%20before%20re-prompting) shows the same rule as a contrast with re-prompting by instinct, on the chatbot's baseline failures.

## Automated hill climbing

Automated hill climbing hands the loop to an agent: you ask one agent to test and improve the agent you are climbing. It speeds the loop up but doesn't replace your judgment. The faster the machine iterates, the more important human supervision becomes.

## When hill climbing stalls

When the climb stalls, suspect the measurement before the system.

| Suspect | Why it stalls the climb | Where to fix it |
|---|---|---|
| The rubric | A vague or contradictory rubric gives noisy scores, and with noisy scores you can't tell a real change from random fluctuation | [rubrics-and-llm-judge.md](../evals/rubrics-and-llm-judge.md) |
| The evaluation dataset | Its quality is paramount. An agent can't be expected to reach high quality against a dataset with significant mistakes | [evaluation-plan.md](../evals/evaluation-plan.md) |

## Where the change goes: six layers

A change to a generative or agentic system lands in one specific layer. The toolbox is organized around the six layers that commonly appear in these systems, and each has its own file.

| Layer | What you change there | Read |
|---|---|---|
| Model | The model itself (swap, fine-tune) and generation parameters | [model-and-prompt-layers.md](model-and-prompt-layers.md#The%20model%20layer) |
| Prompt | System instructions, few-shot examples, output schema constraints, automated prompt optimization | [model-and-prompt-layers.md](model-and-prompt-layers.md#The%20prompt%20layer) |
| Tool and skill | Tool designs and descriptions, grouping tools into skills, removing tools and skills | [tool-layer.md](tool-layer.md) |
| Framework and context | Context management, RAG, framework configuration | [context-agent-and-system-layers.md](context-agent-and-system-layers.md#The%20framework%20and%20context%20layer) |
| Agent design | Splitting or fusing tasks, the structure of a multi-agent system | [context-agent-and-system-layers.md](context-agent-and-system-layers.md#The%20agent%20design%20layer) |
| System and UX | Dependencies outside the agent, how users interact with the output | [context-agent-and-system-layers.md](context-agent-and-system-layers.md#The%20system%20and%20UX%20layer) |

Latency and cost, the two metrics beside quality, cut across all six layers and have their own file: [latency-and-cost.md](latency-and-cost.md).

## Related

- [google-lifecycle.md](../google-lifecycle.md): this loop is the working of its stage 5, and its chatbot example runs one pass of it from baseline to launch.
- [ai-app-lifecycle.md](../ai-app-lifecycle.md): step 6 runs this loop's compare-with-baseline step and then decides whether to ship. A change that clears the noise becomes the new baseline there too.
- [evaluation-plan.md](../evals/evaluation-plan.md): steps 1 and 2 of the loop use the plan, and its metrics are what each iteration re-runs.
- [rubrics-and-llm-judge.md](../evals/rubrics-and-llm-judge.md): the rubric behind a subjective score, and the first suspect when the scores are noisy.
- [prompt-and-context-engineering.md](../prompt-and-context-engineering.md): its failure-type table is a diagnosis for prompt failures, the same rule applied to one layer.
- [agent-orchestration.md](../agent-orchestration.md): the evaluator-optimizer pattern puts a judge inside a loop, while this loop has the engineer deciding the change, or an agent standing in for the engineer when automated.
