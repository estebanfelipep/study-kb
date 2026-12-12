# Incident and performance debugging

A framework for working through a production incident or a performance regression in order, from stopping the damage to preventing a repeat.

## The framework

**Impact → Scope → Correlate → Drill down → Hypothesize → Mitigate → Fix → Prevent**

1. **Impact:** are users affected (latency, errors)? 
	- If yes, **mitigate first** (scale out, roll back, rate limit).
2. **Scope:** all instances or one? One endpoint or many?
3. **Correlate:** CPU vs throughput (load vs expensive work), deployments, time patterns (periodic = cron/batch/consumers), memory.
4. **Drill down:** APM most time-consuming transactions → traces → DB/external calls → profiler.
5. **Hypothesize:** N+1, big payloads, sync CPU work, heavy user action (export/bulk), client polling/retries, GC/leak, background jobs.
6. **Fix** the root cause.
7. **Prevent:** alert, load test, postmortem.

**Clarifying questions to ask:** Does it correlate with traffic? Did it start after a deploy? Is memory also rising? All instances or one?

## Example

An illustrative walk-through: the p95 latency of an export endpoint jumps after a deploy.

| Step | What you check | What you find |
| --- | --- | --- |
| Impact | Error rate and latency for users | p95 went from 800 ms to 4 s and exports time out, so **mitigate first**: roll back the deploy |
| Scope | Instances and endpoints | All instances, but only `/reports/export` |
| Correlate | CPU vs throughput, deploy times | CPU up while throughput is flat (expensive work), starting right after the 14:05 deploy |
| Drill down | APM top transactions, then a trace | One database query per exported row |
| Hypothesize | The list of usual suspects | N+1 queries, confirmed by the trace |
| Fix | The root cause | Fetch the rows in one batched query |
| Prevent | Alert, load test, postmortem | p95 alert on the endpoint, an export load test in CI, a written postmortem |

