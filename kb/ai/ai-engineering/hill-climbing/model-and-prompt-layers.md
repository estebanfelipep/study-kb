# The model and prompt layers

This file covers the two layers of the hill climbing toolbox closest to the model: the model layer (swapping the model, generation parameters, fine-tuning) and the prompt layer (system instructions, few-shot examples, output schemas, and two techniques that let the model improve its own prompt).

Each is one of the six layers listed in [hill-climb-loop.md](hill-climb-loop.md#Where%20the%20change%20goes%20six%20layers). Change one thing at a time, whichever layer it is in.

## The model layer

The model layer covers swapping and tuning models and adjusting generation parameters.

### Swapping the model

The most direct change is swapping the model. Models come in capability tiers, and moving between tiers is often one of the first hypotheses to test. The tiers trade quality against latency and cost:

| Model tier | Quality | Latency and cost |
|---|---|---|
| Flagship (large) | Highest | Highest |
| Balanced or mid-size | Medium | Medium |
| Small or lightweight | Lower | Lowest |

[claude-api-foundations.md](../claude-api-foundations.md#The%20Claude%20model%20family) maps the tiers to Claude's four models and gives the rule for moving: start with the balanced one and move only when your eval says so.

### Generation parameters

Generation parameters, such as the output cap and how much the model thinks, are also model-layer changes. Their effect on latency is in [latency-and-cost.md](latency-and-cost.md#Latency). The API side is in [claude-api-foundations.md](../claude-api-foundations.md#Settings%20that%20change%20the%20response).

### Fine-tuning

Fine-tuning is far more complex than swapping between foundation models. There are two broad approaches, and a high-level distinction is all you need:

| | Full fine-tuning | Parameter-efficient fine-tuning (PEFT) |
|---|---|---|
| What changes | All of the model's weights, updated with your training data | A small set of added parameters is tuned, and the original model's parameters stay unchanged |
| Cost and speed | The most expensive and slowest option | Cheaper and faster than full fine-tuning, though still a major undertaking |
| Common technique | | Low-Rank Adaptation (LoRA) |

Treat fine-tuning as a late-stage lever, **after the cheaper layers are exhausted**. The definition of fine-tuning and how it compares with prompting, CPT and RAG is in [core-concepts.md](../../core-concepts.md#Model%20customization%20approaches).

## The prompt layer

The prompt layer covers refining the system instructions and few-shot examples, or using automated prompt optimization. For an agent, prompt engineering means refining system instructions, adding few-shot examples and specifying output schema constraints, which make the model return structured data in the right format.

Prompts are easy to change, which makes them a natural place to climb. But as models mature, the gains from prompt engineering are shrinking, so don't stay in this layer once the failures point elsewhere. The basics (structure, system prompts, few-shot) are in [prompt-and-context-engineering.md](../prompt-and-context-engineering.md#Prompt%20engineering), and schema constraints in [claude-api-foundations.md](../claude-api-foundations.md#Structured%20outputs).

Two techniques still stand out because they often give good results quickly. Both share one theme: let the model help improve its own prompt.

| Technique | Idea | Prompt to give the model |
|---|---|---|
| In-distribution prompting | A model has a preferred way of being prompted: prompts written in a style that matches its training data work better | "Rewrite the following instructions in the clearest form you would prefer to receive them, preserving every requirement:" followed by your instructions |
| Prompt refinement | When you find a specific error in the output, ask the model to update its own instructions to prevent it. This targets a real failure instead of guessing at improvements | Show it the instruction, the input and the wrong output, then: "Revise the instruction so this error does not happen again." |

The second technique is the hypothesis template of [hill-climb-loop.md](hill-climb-loop.md#A%20hypothesis%20predicts%20a%20change%20in%20metrics) with a real failure as the evidence. Re-run the evaluation after the revised instruction, as for any other change, because a revision that fixes one error can break another.

## Related

- [hill-climb-loop.md](hill-climb-loop.md): the loop these two layers are changed within, and the rule to diagnose first and change one thing at a time.
- [claude-api-foundations.md](../claude-api-foundations.md): Claude's four tiers (the model swap), extended thinking and sampling (generation parameters) and structured outputs (schema constraints).
- [prompt-and-context-engineering.md](../prompt-and-context-engineering.md): the prompt-writing techniques this layer tunes, and a failure-type table to diagnose a prompt before editing it. Its "invert roles" and "self-evaluate" tips are close cousins of the two self-improvement techniques here.
- [core-concepts.md](../../core-concepts.md): fine-tuning, CPT and prompt engineering as the ways to customize a model, of which PEFT is the cheaper form of fine-tuning.
- [latency-and-cost.md](latency-and-cost.md): a model swap and generation parameters move latency and cost as well as quality, so a change here is judged on all three.
