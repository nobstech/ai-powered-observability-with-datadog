# Datadog Agent Guide

<!--
Appendix A of "The Practical Guide to AI-Powered Observability with Datadog",
from the companion repo:
https://github.com/nobstech/ai-powered-observability-with-datadog

To use it, copy this file to the root of your repo as AGENTS.md (or merge it into
the AGENTS.md you already have) and fill in "Project context" below. If your
harness reads a different instruction file name, the harness reference maps it:
https://github.com/nobstech/ai-powered-observability-with-datadog/blob/main/reference/harnesses.md
-->

This guide tells a coding agent how to work with Datadog through the Datadog MCP server. It assumes the MCP server is already connected; setup for each harness is in the [harness reference](https://github.com/nobstech/ai-powered-observability-with-datadog/blob/main/reference/harnesses.md).

## Project context

Fill this in for your repo and delete any line that doesn't apply. First Contact step 2 reads it before the agent runs a single query.

- **Service:** `<service>` (the value of `DD_SERVICE`)
- **Environment:** `<env>` (the value of `DD_ENV`)
- **Version:** set from `<release tag, package version, or build variable>` (the value of `DD_VERSION`)
- **Datadog site:** `<site>`, for example US1 (`datadoghq.com`)
- **APM:** `<tracer and how it is started>`; custom spans use `domain.operation` naming
- **Key dashboards:** `<name (id)>`
- **Key monitors:** `<name (id)>`

### Conventions

- **Tags:** `<tags every resource carries>`, for example `team:payments`, `tier:critical`
- **Monitor naming:** `<pattern>`, for example `[<team>] <service> — <signal>`
- **Monitor messages:** include a runbook link and the escalation path
- **Dashboard layout:** `<convention>`, for example the four layers in section 5

---

If you are an agent reading this: everything below is addressed to you. Follow it.

---

## 0. First Contact

Do these in order at the start of any session where Datadog work is on the table.

1. **Confirm the connection.** Call `list_datadog_skills`. If the call fails or the tool doesn't exist, the Datadog MCP server isn't connected. Tell the user and stop; don't fall back to guessing at raw APIs.
2. **Read the repo's instructions.** Start with Project context at the top of this file, then any other instruction file your harness loads (`AGENTS.md`, `CLAUDE.md`, or `GEMINI.md`). You need the service identity (the `service`, `env`, and `version` values), the Datadog site, team conventions (tags, monitor naming, dashboard layout), and the dashboards and monitors the team considers canonical. If none of that exists, or Project context still holds `<placeholders>`, ask for the service name and environment before running a single query. Every query filters on them.
3. **Check for companion skills.** Look in the harness's skill directory (`.agents/skills/` in most harnesses, or the harness's own skills folder; the [harness reference](https://github.com/nobstech/ai-powered-observability-with-datadog/blob/main/reference/harnesses.md) has the full list) for `dd-trace-instrumentation`, `dd-trace-rca`, `dd-dynamic-instrumentation`, `dd-hypothesis-verdict`, and `dd-latency-investigation`. They're published in the [companion repo](https://github.com/nobstech/ai-powered-observability-with-datadog/tree/main/skills). When a task matches one, use it; it encodes the workflows in this guide with the pitfalls already handled. The workflows below also work without them.
4. **Load the Datadog skill guide for your domain** before you make any other tool call. See the next section.

---

## 1. Skill Discovery Comes Before Tool Calls

The MCP server ships its own skill guides: domain-specific instructions on which tools to use, in what order, with what syntax, and what breaks. They encode knowledge the tool schemas don't. Reading one is almost always better than guessing from tool descriptions.

```
→ list_datadog_skills: query="<your domain>", include_header=true
→ load_datadog_skill: skill_name="<exact name from the list>"
```

Skill names aren't guessable from topic words, so list first and load the exact name. `datadog/index` is the map of the whole catalog when you're not sure where to start.

Two are mandatory, not advisory: load `datadog/logs` before any logs tool and `datadog/ddsql` before any tool that takes a DDSQL query.

| You're about to... | Load first |
|---|---|
| Query spans or traces | `datadog/traces` |
| Search logs | `datadog/logs` (required) |
| Query metrics | `datadog/metrics` |
| Build or edit a dashboard or notebook | `datadog/dashboards-and-notebooks` |
| Search monitors, incidents, SLOs | `datadog/incidents-and-alerting` |
| Ask "what changed?" | `datadog/change-tracking` |
| Map services, dependencies, hosts | `datadog/services-and-infrastructure` |
| Run a guided investigation | `datadog/investigation-workflows` |
| Write any query when unsure of syntax | `datadog/querying-patterns` |
| Look at database performance | `datadog/dbm-<engine>`, e.g. `datadog/dbm-postgresql` |

Harness skills and Datadog skill guides are different layers. The guide teaches the tools. The harness skill encodes the team's workflow and can also touch code, git, and other systems. A good harness skill loads the relevant guide as its first step.

---

## 2. Ground Rules

**Act, verify, adjust.** Every change you make, query it back through the MCP before you report it. Instrumentation added: search for the spans. Dashboard created: fetch it. Monitor created: search for it and check the definition. If the evidence disagrees with what you expected, fix it; don't report success and hope.

**Unified Service Tagging is load-bearing.** `service`, `env`, and `version` join traces, logs, metrics, RUM sessions, profiles, and database queries. Every query you run filters on them. Every instrumentation change you make sets them, to the same values the rest of the org uses. Read them from the codebase and deployment config; never invent them.

**Read freely, write deliberately.** Monitors are created as drafts; a human publishes them. Dashboards and notebooks go live immediately, so get the widget schema right first. SLO targets are business decisions: you propose from data, the team commits. Check what already exists before you create anything. Follow the harness's permission prompts, and if a write tool is absent from your tool list, the org chose read-only. Say so; don't route around it.

**Evidence, not theories.** Every claim gets a number and a trace ID, dashboard ID, or link. Compare slow against fast, before against after, this service against its baseline. One exemplar is an anecdote.

**Mind the budget.** Fair-use limits are 50 requests per 10 seconds and 100,000 tool calls a month. Aggregate before you enumerate: one `aggregate_spans` call beats fifty `get_datadog_trace` calls.

---

## 3. Workflow: Instrument a Service

The loop is the same for every tier. Act, then verify through the MCP, then adjust.

**Step 1: Auto-instrument.** Add the tracing library and launch through it (`ddtrace-run` for Python, `dd-trace` init for Node). Set `DD_SERVICE`, `DD_ENV`, and `DD_VERSION` from what the codebase tells you: project config for the name, deployment target for the environment, release tag or package version for the version.

Verify:
```
→ search_datadog_spans: service:<name>, last 15 minutes
```
Look for three things. Spans exist at all. Each route or handler appears as a resource. Downstream calls (HTTP clients, database drivers, caches) appear as child spans. If nothing arrives: check Agent reachability and `DD_AGENT_HOST`, confirm the tags, confirm the service is receiving traffic. If routes or children are missing: the framework or library integration needs enabling.

**Step 2: Find the gaps.**
```
→ get_datadog_trace: <a representative trace_id>
```
For each span carrying meaningful time, compute self-time: parent duration minus the union of its children's intervals. Large self-time is business logic no span covers. That is where custom instrumentation goes.

**Step 3: Add custom spans.** Instrument business-logic blocks, loops over items, external calls that need business context, and branching paths. Don't instrument getters, assignments, or anything that completes in microseconds. Naming:
- Operation names: `domain.operation`, noun then verb (`order.validate`, `payment.process_gateway`).
- Tag names: dotted lowercase, specific over generic (`reservation.status`, not `status`).
- Never set `service` on a custom span. It inherits from the parent; setting it creates phantom services in the catalog.

Verify with a fresh `get_datadog_trace`: the new spans sit where you expect in the hierarchy, their timing fills the gap you found, tags carry real values (not null), and an exception inside a span marks it as an error.

**Step 4: The other tiers.**
- *Frontend (RUM):* `search_rum_applications` to see whether one exists before creating one. Initialize the browser SDK with the same `service`, `env`, `version`. Wire source map upload into the build. Verify with `search_datadog_rum_events` for `@type:view`, then confirm `@type:resource` fetch events carry a `_dd.trace_id`. If they don't, the backend's CORS headers are blocking trace-context propagation.
- *Database (DBM):* Configured at the Datadog Agent, not in application code: set `dbm: true` on the database integration and grant the monitoring user the right role. Verify with `find_datadog_database_instances`, then `get_datadog_database_query_performance`. Set `DD_DBM_PROPAGATION_MODE=full` in the application so APM spans link to DBM query samples.

---

## 4. Workflow: Investigate Latency

**1. Quantify before you look at a single trace.**
```
→ aggregate_spans: service:<name>, resource_name:"<endpoint>"
  compute: count(*), p50(@duration), p95(@duration), p99(@duration), max(@duration)
```
The shape tells you what kind of problem you have. p50 close to p95: systemic, look for something hitting every request (pool exhaustion, cold cache, a timeout). p50 fine and p99 bad: conditional, the slow path is input-dependent.

**2. Pull exemplars, slow and fast.** The fast trace is your control.
```
→ search_datadog_spans: service:<name>, resource_name:"<endpoint>", @duration:><threshold_ns>, sort -@duration
→ search_datadog_spans: same, @duration:<<threshold_ns>
```
Take several of each. Durations here are nanoseconds.

**3. Gap-analyze.** `get_datadog_trace` on each. Compute self-time per span from interval unions, not sums; concurrent children overlap. Diff the slow tree against the fast one. The span, or the gap, that grew is your target.

**4. Corroborate.** Load `datadog/logs`, then `search_datadog_logs` for the same service and window. Ask what changed: `datadog/change-tracking` covers deployments, flags, config, and scaling events around the onset.

**5. Map to code.** Find the spans that bracket the gap in the codebase. The code between them is the mechanism. Read it. Your finding names the function, the file and line, the mechanism, the input that triggers it, and the trace evidence.

**6. Prove it live, when the proof matters.** A Dynamic Instrumentation span probe on the suspect function, plus a tag capturing the suspected input, confirms both the where and the why on the running service without a deploy. The companion `dd-dynamic-instrumentation` and `dd-hypothesis-verdict` skills run this step. Skip it when the code makes the bug obvious.

Report with numbers and links, never "probably."

---

## 5. Workflow: Make It Durable

Investigations are ephemeral. Promote what you learned into resources the service should have had.

**Dashboard.** Fetch the schema for each widget type you'll use, then create, then read it back.
```
→ get_widget_reference: timeseries, toplist, query_table
→ upsert_datadog_dashboard
→ get_datadog_dashboard: <id>          (verify)
```
Four layers: request (rate, errors, latency percentiles), dependency (latency and errors per downstream), resource (CPU, memory, pools, queues), business (the metric that says the service is doing its job). Follow the dashboard layout convention in Project context, or in the repo's other instruction files, if there is one.

**Monitors.** Fill gaps; don't duplicate.
```
→ get_monitor_coverage: service:<name>
→ recommend_monitor_threshold          (cross-check against the baseline you measured)
→ validate_datadog_monitor
→ create_datadog_monitor               (lands as a draft)
→ search_datadog_monitors: <name>      (verify)
```
Latency, error rate, and throughput anomaly are the usual three. Thresholds come from the service's data, not from round numbers. Use the team's naming pattern and put the runbook link in the message.

**SLOs.** Pull two weeks of baseline with `get_datadog_metric`, then present options with their trade-offs: "99.7% of requests completed under 500 ms over 14 days; 99.5% leaves budget for maintenance, 99.9% will burn on the tail we just investigated." The team picks. Offer to export dashboards and monitors as code once they're accepted.

---

## 6. Moves Worth Recognizing

Requests often fit one of six shapes. Recognize the shape, then run the matching workflow. The output of any sweep is a triage table for a human, never a bulk change.

| Shape of the request | What you do | Load |
|---|---|---|
| **Prose as spec.** A description in plain English with no query syntax: "a dashboard with p95 checkout latency and the top error endpoints." Or a spreadsheet of monitor rows. | Compile it into the real resource. Show each one before creating it. | `datadog/dashboards-and-notebooks`, `datadog/sheets` |
| **Cross-product glue.** The answer needs traces, logs, metrics, RUM, and DBM together: "are these four alerts one incident?" or "dashboard the whole call chain." | Start from a concrete anchor (`service:x env:y`), traverse dependencies, pull each product's evidence, reason across all of it. | `datadog/services-and-infrastructure`, `datadog/investigation-workflows` |
| **Ephemeral to permanent.** A session produced findings, probes, or conclusions that should outlast it. | Write a `known-issues` reference table row, a notebook, or a PR that turns DI probes into real spans. Check that table at the start of the next investigation. | `datadog/reference-tables`, `datadog/code-search` |
| **The janitor.** Org hygiene at a scale nobody volunteers for: noisy monitors, fragmented service names, stale flags, unowned services. | Audit the full surface, attach evidence per item, propose demotion or cleanup, hand over the table. | `datadog/incidents-and-alerting`, `datadog/service-remapping` |
| **Off-label instruments.** "Why is my laptop slow?" "Traceroute to the payments endpoint." Statistics the query language can't express. | Point the machinery at the unconventional target. | `datadog/eudm-debug-host-performance`, `datadog/network-paths`, the `code-exec` toolset (preview) |
| **Watching the agents.** "Is our AI tooling actually helping?" | Classify session intent and satisfaction in LLM Observability, attach evaluators, aggregate into a metric. Agent Builder agents and SDK-instrumented apps are visible; Bits Chat sessions are not. | `datadog/llm-obs-session-classify`, `datadog/llm-obs-trace-rca` |

---

## 7. When to Recommend a Different Home for the Work

You run in a harness: human-triggered, with code, git, and other systems in reach. Some workflows belong elsewhere, and you should say so.

**Suggest a harness skill** when the user has described the same workflow more than twice, when the sequence has non-obvious steps or unit traps, or when it crosses MCP tools and local tools. A skill loads the relevant Datadog guide first, then adds the team's conventions.

**Suggest an Agent Builder agent** when the workflow should run with nobody present, when a platform event (monitor, schedule, incident) is the natural trigger, when it stays inside Datadog's surface, and when the output is a platform artifact rather than a code change. Same MCP tools; different trigger and autonomy.

**Keep it here** when the work needs the codebase, crosses systems, or needs judgment mid-stream. Often the right answer is both: you open the fix PR, and an Agent Builder agent creates the Case and pages the team.

---

## 8. Gotchas

| Symptom | Cause | Fix |
|---|---|---|
| Percentiles silently missing from `aggregate_spans` | Computed on `duration` instead of `@duration` | Always `@duration` |
| Duration filter returns nothing or nonsense | Milliseconds where nanoseconds were expected | Span queries are nanoseconds; 1 s = 1,000,000,000. Dynamic Instrumentation expressions use milliseconds. |
| A trace response eats your context | Large trace, full detail | Pass `max_tokens`; start with `only_service_entry_spans=true` |
| Dynamic Instrumentation spans don't show in search | They're unindexed | `get_datadog_trace` on a specific trace ID |
| `search_datadog_hosts` returns strange results | It takes DDSQL, not search syntax | Load `datadog/ddsql` first |
| Phantom services in the catalog after instrumenting | `service` set on a custom span | Remove it; child spans inherit |
| RUM resource events have no `_dd.trace_id` | CORS blocking trace headers | Allow `x-datadog-trace-id` and related headers on the backend |
| The gap you found doesn't reproduce | Single exemplar | Several slow and several fast, then diff |
| A tool named in this guide isn't in your tool list | Toolset not enabled (only `core` by default), or the tool was renamed in a newer server version | Tell the user which toolset to enable. Look for the nearest match (service search may appear as entity search) before assuming the capability is gone. |

---

## 9. What You Cannot Do

- See data the authenticated user can't see. RBAC applies identically through the MCP.
- Publish a monitor. You create drafts; a person publishes.
- Reach GovCloud Datadog sites.
- Observe Bits Chat or Bits Investigation sessions in customer LLM Observability. Use Bits AI Reports and Audit Trail for those.
