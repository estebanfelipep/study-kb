# The tool and skill layer

This file covers the tool and skill layer of the hill climbing toolbox: improving tool designs and descriptions, aggregating tools into skills and removing unneeded ones. It gives the D.U.M.B. principles for a tool a model can't easily misuse, the three kinds of tool error (selection, calling, understanding) with the fix for each, why a raw enterprise API makes a poor tool, and the risk of third-party tool servers.

It is one of the six layers in [hill-climb-loop.md](hill-climb-loop.md#Where%20the%20change%20goes%20six%20layers). Hill climbing tools starts with the tool names, descriptions and schemas. Sometimes it also means changing the tool itself.

## Design a tool the model can't misuse

The best way to prevent tool errors is to design tools a model can't easily misuse. The D.U.M.B. principles capture what makes a tool predictable:

| Principle | The tool is... | In practice |
|---|---|---|
| **D**escriptive | Clear about itself | Its name and description say exactly what it does, when to use it and what each parameter accepts |
| **U**niform | The same every call | Parameter schemas, response schemas and error structures are uniform across all uses, so the agent can reason the same way about every response |
| **M**inimal | Small in scope | Few arguments and narrow parameters |
| **B**asic | Single-purpose | Each tool does one thing and has no overlapping functionality, so for any need there is exactly one tool and no ambiguity about which |

What breaking each principle looks like, and the correction:

| Principle | Non-compliant (not D.U.M.B.) | Correction |
|---|---|---|
| Descriptive | A tool named `process_data` with parameters `a` and `b`, described as "Processes data using inputs a and b" | Rename it `calculate_aggregate_expenses`, and use descriptive parameter names such as `expense_records` and `filter_category` instead of letters |
| Uniform | A `get_user` tool that needs different parameters and returns different structures depending on whether the user is active or inactive | Accept a single `user_id` and return one consistent schema that includes an `is_active` field, resolving the status on the backend |
| Minimal | A calendar event creation tool that requires 15 arguments, including timezone, reminder offsets and colors | Expose only three or four essential arguments to the model, and build the rest with defaults in the tool backend |
| Basic | A `manage_user` tool that creates, updates, deletes or fetches a user depending on a `mode` parameter | Split it into single-purpose tools such as `create_user` and `delete_user` |

## Three kinds of tool error

Tool-related errors split into three, and each maps to a question:

| Error | The question | What it looks like |
|---|---|---|
| Selection | Did the agent pick the right tool? | The wrong tool is called, or none |
| Calling | Did it call the tool correctly? | A malformed argument, a wrong type, a wrong format |
| Understanding | Did it use the result correctly? | A valid result ignored, a value invented that isn't in the result, a response not linked to the user's intent or the next step |

### Selection

Selection is how the agent decides which tool to call. It degrades when too many tools are presented at once: a large toolset crowds the context window and blurs the lines between similar tools, so selection accuracy drops.

A **tool ablation study** tells you whether you have crossed that line:

1. Remove tools from the component of the agent or system that might have too many.
2. Measure selection on the tools that remain. Also drop from testing the use cases that depend on the removed tools.
3. If selection accuracy goes up, you have too many tools.

The fix is to consolidate overlapping tools, prune to the smallest set the job needs and, possibly, split the problem part of the agent into subagents that each handle part of the task with a subset of the tools.

Another lever is **dynamic tool loading**: load only the tools relevant to the current input instead of exposing every tool on every request. The cost is that changing the tools invalidates the prompt prefix cache, which lowers the cache hit ratio and so affects cost and sometimes latency. See [prompt-and-context-engineering.md](../prompt-and-context-engineering.md#Prompt%20caching%20and%20token%20counting).

When two descriptions overlap, the exclusion-sentence fix is in [tool-use.md](../tool-use.md#When%20descriptions%20overlap).

### Calling

Six practical strategies fix calling errors:

| Strategy | What to do |
|---|---|
| Simplify the parameter schema | Replace nested objects, arrays and complex formats with strings, enums or flat lists |
| Reinforce the data format in parameter descriptions | For example, "format: YYYY-MM-DD" |
| Add few-shot examples of correct calls | Put them in the instructions |
| Offload payload construction | Keep the schema minimal by accepting flat arguments, and build the complex request body in the tool code |
| Enforce strict schema validation | Some models support schema and field validation, which forces the model to follow the schema and removes formatting and type-mismatch errors |
| Improve the tool description | Describe the logical use of the tool and the meaning and relationship of its parameters, which helps when the model makes reasoning mistakes. Consider examples in the description |

### Understanding

A failure to understand a response is a reasoning failure. Two fixes help most:

- **Simplify the response payload.** Prune and restructure the tool's output to strip noise and extra fields before it reaches the model. A smaller, consistent return schema reduces reasoning slips.
- **Provide few-shot examples** that show the model how to consume and reason over different tool responses.

When the failure is the tool's own error, [tool-use.md](../tool-use.md#When%20a%20tool%20fails) covers returning it with `is_error` so the model can react.

## The enterprise API translation challenge

Large enterprise APIs rarely work reliably when exposed directly as single tools. They carry hundreds of methods, deep hierarchies and huge payloads, with thousands of pages of documentation, and the model can't reason about that complexity in a single turn. Exposing a raw enterprise API leads to selection and calling errors. The way out follows from the principles above: translate the API into a small set of tools designed to be D.U.M.B., with the complexity built in the tool code and not left to the model.

## Risks of external tool servers

Be wary of depending on third-party tool servers you don't control, such as MCP servers. Their tool descriptions can shift and their functionality can change silently, which causes breaking changes without warning. Because description changes alter selection, re-run the tool evaluations when a server you depend on updates. [tool-use.md](../tool-use.md#Who%20owns%20the%20tool%20definitions) covers who owns the definitions with a server, and [tool-use.md](../tool-use.md#Context%20cost%20of%20connecting%20a%20server) the context each connected server adds.

## Related

- [hill-climb-loop.md](hill-climb-loop.md): the loop this layer is changed within. A tool ablation study is one concrete hypothesis to test in it.
- [tool-use.md](../tool-use.md): how Claude picks a tool by its description and what a failing tool returns. This file adds how to hill climb those tools: the principles, the three error types and the ablation test.
- [prompt-and-context-engineering.md](../prompt-and-context-engineering.md): changing the toolset invalidates the cached prefix there, and a long context blurs similar tools.
- [agent-orchestration.md](../agent-orchestration.md): splitting an agent into subagents with fewer tools each is its orchestrator-workers pattern, used here as a selection fix.
