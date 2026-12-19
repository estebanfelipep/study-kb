# AI app lifecycle

This file is the step-by-step map for developing an AI-powered application with Claude, from the first requirements to a live system that keeps improving. It is an index: it orders the steps, says what each one is for and hands on, and points to the file for each, and the facts stay in those files.

The diagram and the eight steps are this KB's own. Google's development lifecycle and the Langfuse AI engineering loop shaped them, and [Where this lifecycle comes from](#Where%20this%20lifecycle%20comes%20from) names them.


## How to use this file

Find the step you are in, then open the files listed under it. A step's section gives its goal, what it takes in, what it produces and where it goes next. It never repeats what a linked file says, so a change to a topic file needs no change here.

The lifecycle has two loops. The inner loop is offline and runs many times per release: change the system, evaluate it, and check whether it is good enough to ship. The outer loop runs through production: deploy, monitor, then either fix the requirements or extend the datasets.

```mermaid
flowchart TD
    R["1 Requirements"]
    subgraph OFF["Offline"]
        U["2 Build or update the datasets"]
        DB["3 Design and build"]
        X["4 Experiment"]
        E["5 Evaluate"]
        H["6 Hill climb / optimize<br/>compare with the baseline"]
        Q{"Beats the baseline and<br/>covers the eval sets?"}
        U --> DB --> X --> E --> H --> Q
    end
    D["7 Deploy"]
    M["8 Monitor"]
    F{"What did production show?"}

    R --> U
    Q -- "no: change the system" --> DB
    Q -- "yes" --> D
    D --> M --> F
    F -- "a requirement was missed or wrong" --> R
    F -- "cases the sets didn't cover" --> U
```

| #   | Step                           | Runs           | Hands on                                                     |
| --- | ------------------------------ | -------------- | ------------------------------------------------------------ |
| 1   | Requirements                   | Before a build | Written requirements and success criteria                    |
| 2   | Build or update the datasets   | Offline        | The datasets, and a new baseline when a version is live      |
| 3   | Design and build               | Offline        | A design document and a candidate version                    |
| 4   | Experiment                     | Offline        | A candidate worth measuring                                  |
| 5   | Evaluate                       | Offline        | Scores against the success criteria                          |
| 6   | Hill climb / optimize          | Offline        | The scores compared with the baseline and the eval sets      |
| 7   | Deploy                         | Live           | A version serving users                                      |
| 8   | Monitor                        | Live           | A finding: a requirement gap, or a coverage gap              |

## Where the PoC fits

A generative AI proof of concept is not one step. It runs steps 1 to 6 in miniature and ends in a go/no-go before the team commits to the full-scale build and deployment.

- [genai-poc.md](genai-poc.md): the PoC method, from scoping to value calculation, and packaging a successful build for reuse.
- [design-document.md](design-document.md#How%20it%20relates%20to%20the%20PoC): the same job at the level of one feature, and how its parts line up with the PoC's.

## 1. Requirements

- **Goal:** know what to build and under what constraints, in the stakeholder's terms.
- **Takes in:** a stakeholder's request, or a finding from step 8 that a requirement was missed or wrong.
- **Produces:** written requirements and constraints, and the success criteria the system will be judged by.
- **Done when:** the stakeholder agrees the written requirements capture what they asked for.
- **Next:** step 2. After a finding from step 8, only what changed flows through the later steps.

Read:

- [stakeholder-discovery.md](stakeholder-discovery.md): turning a stakeholder's request into requirements and constraints.
- [genai-poc.md](genai-poc.md#1.%20Scoping): scoping a PoC and setting its go/no-go criteria.
- [evaluation-plan.md](evals/evaluation-plan.md#The%20nine-step%20roadmap): step 1, translating organizational KPIs into metrics.

## 2. Build or update the datasets

- **Goal:** have the golden and eval sets the system is checked against, built from the requirements, and kept in step with what production shows.
- **Takes in:** the requirements and success criteria from step 1, or the cases from step 8 that the sets didn't cover.
- **Produces:** the datasets. The first time, a starter set built from the hypotheses in the requirements. Later, the extended sets, and a new baseline: the live version's scores on them.
- **Done when:** the cases are in the sets with the grading they need, and, if a version is live, it has been scored on them.
- **Next:** step 3. After a re-baseline, the new baseline is likely lower than the old one, and the next version has to beat it.

Read:

- [evaluation-plan.md](evals/evaluation-plan.md#The%20nine-step%20roadmap): where datasets and human annotation come in the evaluation roadmap.
- [evaluation-plan.md](evals/evaluation-plan.md#Simulating%20data%20%28step%208%29): filling gaps in the data with simulated cases.
- [evaluation-plan.md](evals/evaluation-plan.md#Keeping%20simulated%20data%20trustworthy): keeping the test data trustworthy as it grows.
- [google-lifecycle.md](google-lifecycle.md#6.%20Deploy%20and%20monitor): how failures feed back into the evaluation data.

## 3. Design and build

- **Goal:** decide how it will be built and how to know it is right, then make it work.
- **Takes in:** the requirements and the datasets. On later passes, also the comparison from step 6 that shows where the last candidate fell short, or the failures the extended datasets exposed.
- **Produces:** a design document, which records the success criteria from step 1 alongside the design decisions, and a working candidate version. Each later pass produces a changed candidate: a different prompt, model, tool or architecture.
- **Done when:** the candidate runs end to end.
- **Next:** step 4.

Read:

- [design-document.md](design-document.md): what to write down before building.
- [claude-api-foundations.md](claude-api-foundations.md): choosing the model and the reasoning mode, making the API calls, and the settings that change the response.
- [agent-orchestration.md](agent-orchestration.md#Choosing%20between%20them): choosing between a workflow and an agent.
- [agent-orchestration.md](agent-orchestration.md): wiring calls into workflows and agents.
- [prompt-and-context-engineering.md](prompt-and-context-engineering.md): writing the prompt and managing the context.
- [tool-use.md](tool-use.md): giving Claude tools, including MCP servers.

## 4. Experiment

- **Goal:** try the candidate and its variants cheaply, offline, to see which look promising before measuring formally.
- **Takes in:** a candidate version from step 3.
- **Produces:** a candidate worth measuring, early observations about how it fails, and cases worth adding to the starter datasets.
- **Done when:** you can name what you want step 5 to measure.
- **Next:** step 5. Nothing here touches user traffic.

Read:

- [evaluation-plan.md](evals/evaluation-plan.md#The%20nine-step%20roadmap): step 2, prototyping and reviewing early behavior.
- [genai-poc.md](genai-poc.md#2.%20Model%20selection%20and%20evaluation): comparing candidate models.

## 5. Evaluate

- **Goal:** score the candidate against the success criteria, offline, with the golden and eval sets.
- **Takes in:** the candidate, the datasets, and the rubrics that grade the output.
- **Plan:** the evaluation plan ([evaluation-plan.md](evals/evaluation-plan.md)) holds the metrics, rubrics and launch thresholds the scores are judged against. This step runs it.
- **Produces:** scores for each success criterion.
- **Done when:** every criterion has a score you trust.
- **Next:** step 6.

Read:

- [evals.md](evals/evals.md): the evals folder, with its own reading order.
- [evaluation-plan.md](evals/evaluation-plan.md#The%20nine-step%20roadmap): steps 4 to 7, building the graders: deterministic metrics, rubrics, autorater calibration and system internals.
- [rubrics-and-llm-judge.md](evals/rubrics-and-llm-judge.md): grading subjective output at scale.

## 6. Hill climb / optimize

- **Goal:** find out whether the change improved the system and still covers what the eval sets require, and where it fell short.
- **Takes in:** the scores from step 5, the eval sets, and the baseline: the scores of the version currently live. For the first release there is no baseline, so the eval sets are the bar.
- **Produces:** the comparison: the change in scores against the baseline, and the criteria and cases the candidate still misses. It feeds the decision block.
- **Done when:** you can say whether the candidate beats the baseline and covers the eval sets.
- **Next:** the decision block. **No:** go back to step 3 with the comparison showing where it fell short. **Yes:** go to step 7, and the new scores become the baseline.

Read:

- [hill-climb-loop.md](hill-climbing/hill-climb-loop.md): the eight-step loop that produces the candidate this step compares, and the layers a change can land in.
- [google-lifecycle.md](google-lifecycle.md#5.%20Optimize%20and%20hill%20climb): improving the system against measurements until the thresholds are met.
- [google-lifecycle.md](google-lifecycle.md#Diagnose%20before%20re-prompting): finding what to change before changing it.

## 7. Deploy

- **Goal:** get the version that passed the step 6 decision to users, on the platform the design chose.
- **Takes in:** the version that passed.
- **Produces:** that version serving live traffic.
- **Done when:** users reach it and it is the version you evaluated.
- **Next:** step 8.

Read:

- [design-document.md](design-document.md#Deployment%20platform%20in%20detail): choosing the platform.
- [design-document.md](design-document.md#Pin%20what%20ships): fixing the version that ships.
- [evaluation-plan.md](evals/evaluation-plan.md#The%20nine-step%20roadmap): step 9, launching.

Gap: release mechanics such as CI/CD, rollback and environment setup aren't in the KB.

## 8. Monitor

- **Goal:** keep the live system within the budget and trust boundary set in the design, and learn what the tests missed.
- **Takes in:** live traffic, and the budget and criteria from steps 1 and 3.
- **Produces:** a finding: a requirement was missed or wrong, or cases the sets didn't cover. If neither, monitoring continues.
- **Done when:** it never is. Monitoring runs for as long as the version is live.
- **Next:** step 1 for a requirement gap, step 2 for a coverage gap.

The requirements branch out of Monitor is this file's own framing. The linked files cover the data loop (failures become test data) but not a requirements update.

Read:

- [design-document.md](design-document.md#Cost%20and%20latency%20budget%20in%20detail): measuring cost and latency.
- [design-document.md](design-document.md#Security%20is%20layered): defending the live system.
- [google-lifecycle.md](google-lifecycle.md#6.%20Deploy%20and%20monitor): monitoring quality after launch.

Gap: alerting, dashboards and on-call for an AI app aren't in the KB.

## Where this lifecycle comes from

The diagram is this KB's own. It is based on Google's development lifecycle ([google-lifecycle.md](google-lifecycle.md)) and on the Langfuse [AI engineering loop](https://langfuse.com/academy/ai-engineering-loop), whose five steps are:

- **Trace:** no step of its own here. Monitor reads [traces](google-lifecycle.md#What%20an%20agent%20leaves%20behind%20span,%20trace,%20session).
- **Monitor:** step 8.
- **Build datasets:** step 2.
- **Experiment:** step 4.
- **Evaluate:** steps 5 and 6.

## Related

- [genai-poc.md](genai-poc.md): the AWS-sourced PoC method, which runs the first steps in miniature.
- [design-document.md](design-document.md): Anthropic's method for the design half of step 3 at the level of one feature.
- [google-lifecycle.md](google-lifecycle.md): Google's six-stage lifecycle, which starts from organizational KPIs. This lifecycle is built on it.
- [hill-climbing.md](hill-climbing/hill-climbing.md): Google's hill climb loop and its toolbox by layer, which fill in how step 6 and the return to step 3 are carried out.
- [ai-engineering.md](ai-engineering.md): the folder index, which lists the same files by topic rather than by lifecycle stage.
