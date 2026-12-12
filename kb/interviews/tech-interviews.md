## Answering habits

### Prepare a 60-second "my stack" pitch

Never say *"I don't really know what to tell you about my stack. Do you have specific questions?"*

- Have a ready answer: languages, frameworks, data, testing, observability, AI tools, years of each.
- **Map it to their stack**, item by item, as soon as they describe it.
- For tools I haven't used, point to the closest equivalent ("No NestJS yet, but Express/Next.js API routes, same concepts").

### Answer the question they actually asked

- They said *validating AI output and judging when a change is too big* was **critical**. I talked about team velocity instead.
- **Rule:** when the interviewer stresses something ("this is a must", "this is critical"), answer that point directly, with my personal practices.

### Don't hide behind "it happens upstream"

- Even if another team owns it, **explain the concept**.
- Example: auth → "It's standard OAuth 2.0 / OpenID Connect SSO: one identity provider issues tokens, each product trusts that issuer, APIs check token claims like issuer and scopes. My side is the user flows and token handling."
- Shows understanding without needing internal details.

### Turn "no experience" into a bridge

**Honest → Closest related experience → Key concepts I know → How I'd ramp up**

- ❌ "No, sir."
- ✅ "Not in production. I understand the model: key concepts. I'd ramp up quickly." Then name 3–4 real concepts.

### Cut the hedging

- Avoid stacking "I would say", "I guess", "I'm not really sure", "kind of".
- State the fact first, then name the limitation **once**.

### Never stop at "I'm blocked"

- In scenario questions they're evaluating **the approach**, not the one right answer.
- When stuck: **ask a clarifying question** or **go back to a [framework](#frameworks-to-have-ready)** and think out loud.
- Listen for **hints**: the interviewer often gives the answer away in the details.

## Experience stories

### Use STAR for experience questions

**S**ituation → **T**ask → **A**ction → **R**esult. Have these ready:

- [ ] A feature I **owned end to end** (with impact/metrics)
- [ ] **Cross-team communication**: representing my team in syncs
- [ ] A **bug or incident** I debugged under pressure
- [ ] A **disagreement or trade-off** decision
- [ ] How I **use AI tools safely** (concrete guardrails)

An illustrative answer to "Tell me about a bug you debugged under pressure":

| Step | Answer |
| --- | --- |
| **S**ituation | Right after a release, the export page started timing out for customers |
| **T**ask | I was on call and had to restore it fast, then find the cause |
| **A**ction | Rolled back first, then used the APM traces to find one query per row (an N+1) and fixed it with a batched query |
| **R**esult | Latency went back from 4 s to 800 ms, and I added a p95 alert and a load test so it can't regress silently |

## Frameworks to have ready

### Incident / performance debugging

Impact → Scope → Correlate → Drill down → Hypothesize → Mitigate → Fix → Prevent. The steps, the clarifying questions and a worked example are in [debugging-and-performance.md](../general-software-topics/debugging-and-performance.md).

### Evaluating a new tool or library

**Problem it solves → Benefits → Costs (learning curve, buy-in, lock-in) → Incremental adoption path → POC + team decision**

An illustrative example: a team proposes a type-safe query builder.

| Step | Answer |
| --- | --- |
| Problem it solves | Raw SQL strings are scattered through the code and break silently when a column changes |
| Benefits | Queries are checked at compile time |
| Costs | Learning curve, buy-in from the team, lock-in to the builder's API |
| Incremental adoption path | Use it only in new code first, leave existing queries alone |
| POC + team decision | Rebuild one endpoint with it, then decide together in a review |

