# Prompt Library

> Appendix B of *The Practical Guide to AI-Powered Observability with Datadog*. [Back to the repo overview](../README.md)

Good/bad prompt pairs from throughout the book, plus MCP-era prompts, in copy-ready form. Each entry includes the context (when to use it), what makes the good version better, and the expected tools the agent will use.

Bits also provides suggested prompts in-product. In Bits Chat, the three suggested prompts shown on each page are optimized by the product team around common questions users ask in that context. Start there when one matches what you need. The examples below are meant to show how to make a prompt more specific when your question needs additional service, symptom, time-window, or workflow context.

---

## Bits Chat Prompts

### General Investigation

| Bad | Good |
|---|---|
| "Why is the dashboard red?" | "The error rate on checkout-service spiked from 0.1% to 5% starting around 14:30 UTC. What changed? Check deployments, config changes, and upstream dependencies." |
| "What's wrong?" | "Which services have the most errors right now? Focus on production environment." |
| "Show me logs" | "Show me error logs for payments-service in prod from the last hour, grouped by error type." |

**Why the good versions work:** They name the service, name the symptom, give a time window, and tell the agent where to look first. Vague prompts force the agent to guess scope, which wastes tokens and returns broad, unhelpful answers.

### Configuration

| Bad | Good |
|---|---|
| "Make me a monitor" | "Create a monitor that alerts when p95 latency on checkout-service exceeds 500ms for 5 consecutive minutes. Tag it with team:payments and tier:critical." |
| "Build a dashboard" | "Build a service health dashboard for payments-service with four layers: request RED metrics, dependency latency, resource utilization (CPU/memory), and payment success rate." |

**Why the good versions work:** They specify the resource type, the signal, the thresholds, and the metadata. Configuration prompts should read like a spec, not a wish.

### During Incidents

During an active incident, ask narrow questions that help you make the next decision. For retrospective work, broaden the scope and ask Bits to assemble the full story.

| For Triage (Keep Tight) | For Retros (Go Broad) |
|---|---|
| "What's the current error rate for auth-service?" | "Summarize the key findings from the Kubernetes overview dashboard for last Tuesday between 14:00 and 16:00 UTC." |
| "Are there any ongoing incidents related to Redis?" | "Create an investigation notebook for the checkout outage on September 3rd." |

---

## MCP Agent Prompts

These prompts are written for agents connected to the Datadog MCP server. They describe the task; the agent selects the appropriate MCP tools.

### Instrumentation

**Add custom spans to a service:**
> "This service is auto-instrumented with ddtrace but I want better visibility into the checkout flow. Check existing traces for checkout-api to see what's already covered, identify the gaps in the business logic, and add custom spans with appropriate tags. Use domain.operation naming. Verify the new spans appear in traces after adding them."

**Verify instrumentation is working:**
> "Check whether traces are flowing for checkout-api. If they are, pull a representative trace and tell me what's instrumented and what the coverage gaps are. If they're not flowing, help me debug why."

### Investigation

**Latency root cause:**
> "The p99 latency on checkout-api's POST /api/checkout endpoint has been elevated for the last 2 hours. Quantify the problem first — p50 through max — then pull slow and fast exemplar traces, gap-analyze them, and tell me which code is responsible. Don't guess — show me the trace evidence."

**Error spike:**
> "Error rate on payments-service jumped from 0.2% to 8% about 30 minutes ago. Search the error logs, check for related incidents, look at the service's dependencies for upstream problems, and tell me whether this is a payments-service bug or an upstream issue."

**Service health check:**
> "Give me a complete health check on auth-service: current error rate and latency percentiles, monitoring coverage (which signals are monitored and which aren't), any active alerts, and recent deployments or changes."

### Resource Creation

**Dashboard:**
> "Create a service health dashboard for checkout-api. Include: request rate/error rate/latency percentiles over time, latency and error rate for each downstream dependency (database, payment gateway, notification service), CPU and memory utilization, and a business metric widget for order completion rate. Use the widget schema reference to build the widgets correctly."

**Monitor from data:**
> "Check the monitoring coverage for checkout-api. For any gaps, pull 14 days of baseline data for the relevant signals and propose monitors with thresholds derived from the actual data — not guesses. Create them as drafts."

**SLO proposal:**
> "Pull 30 days of latency and error data for checkout-api. Based on the actual performance, propose SLO targets for latency (% of requests under a threshold) and availability (% of successful requests). Give me options at 99.5%, 99.9%, and 99.95% and tell me what the error budget burn would have looked like at each level over the past month."

### Maintenance and Hygiene

**Monitor audit:**
> "List all monitors tagged with team:payments. For each, check: is it in a healthy state or perpetually alerting? Does the monitored metric have data flowing? Does the monitor message include a runbook link? Produce a table with keep/fix/delete recommendations."

**Service catalog coverage:**
> "For every service in the Service Catalog, check whether it has at least one latency monitor, one error rate monitor, and one SLO. Produce a coverage report showing which services are fully covered, partially covered, and uncovered."

### Cross-System (MCP + Local)

**Telemetry-aware code review:**
> "For the functions changed in this PR, check their production error rate, whether they're on a profiling hot path, their test coverage, and whether any associated tests are flaky. Flag anything a human reviewer should know."

**Investigation to PR:**
> "There's an Error Tracking issue on checkout-api — look it up, read the root cause, find the relevant code in this repo, and open a fix PR. Link the PR back to the Error Tracking issue."

---

## Prompt Patterns

### The Scoping Pattern
Always include: **service name + signal + time window + where to look**.

> "[service] has [symptom] starting [time]. Check [specific area] first."

### The Verification Pattern
End investigation prompts with an instruction to verify:

> "...and verify your conclusion by checking [alternative explanation]."

### The Comparison Pattern
Ask for both sides of a comparison to avoid confirmation bias:

> "Pull slow AND fast traces for this endpoint and diff them."

### The Draft-Then-Review Pattern
For resource creation, separate creation from activation:

> "Create the monitors as drafts. Show me the definitions before I publish them."
