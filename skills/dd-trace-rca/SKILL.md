---
name: dd-trace-rca
description: >-
  Trace-driven latency root-cause analysis using the Datadog MCP server. Use
  this whenever the user asks why a service or endpoint is slow, where traces
  or requests are "slowing down", why p95/p99/tail latency spiked, where the
  time is going in a trace, or which code is responsible for a slowdown — even
  if they never say "trace", "RCA", or "Datadog" (any latency "why/where"
  question counts when Datadog MCP tools are available). Quantifies the
  slowdown from live APM data, hunts for unaccounted self-time GAPS between
  spans (e.g. a 1s request whose only child span is a 100ms query has 900ms of
  invisible work), and maps each gap to the specific source function(s) in the
  codebase. Strictly read-only: identifies code, never modifies it.
---

# Datadog Trace Latency RCA (gap hunting)

Find where a service's requests are slowing down, prove it with trace
evidence, and name the code responsible — without changing a line.

The central idea: **instrumentation only shows you what it covers.** When a
request span lasts 1,000ms but its child spans (queries, HTTP calls) account
for 100ms, the other 900ms is *un-instrumented work* — plain application code
running between the visible operations. Auto-instrumentation can't see it, so
it appears in the flame graph as empty space inside the parent span. Your job
is to measure that empty space, bound it precisely with the spans on either
side, and then walk the codebase to identify which function(s) execute in
that window. The bottleneck is just as often IN a visible span (a slow query,
a slow downstream call) — the gap analysis tells you which world you're in,
so do it before theorizing.

## Ground rules

- **Read-only.** You are identifying code, not fixing it. Do not edit, add
  spans, or add probes. If the user wants instrumentation added afterwards,
  that's a separate request (the `dd-trace-instrumentation` skill covers it).
- **Every claim gets a number and a link.** Durations, percentiles, gap
  sizes, trace deep-link URLs, `file:line` references. A conclusion without
  trace evidence is a hypothesis — label it as one.
- **Real data only.** All timings come from live Datadog queries. Never
  estimate or invent durations, trace IDs, or percentiles.

## Phase 0 — Setup

Load the Datadog guidance first (once per session): call
`load_datadog_skill` with `skill_name="datadog/traces"`, and load its
`references/trace-analysis.md` resource. It documents query syntax and trace
retrieval modes this skill builds on. If the exact service name is uncertain,
find it with `search_datadog_services` (query `name:foo*`).

Default time window: `now-1h`. Widen if traffic is sparse — tail-latency
exemplars are sampled, so a thin window may have none retained.

## Phase 1 — Quantify the slowdown

Establish *what "slow" means here* before touching a single trace, using
`aggregate_spans`:

1. Percentiles for the service's entry point, grouped by `resource_name`:
   computes `COUNT` on `*` plus `P50`/`P95`/`P99`/`MAX` on **`@duration`**.
   ⚠️ In `aggregate_spans` computes, the field must be `@duration` — plain
   `duration` is silently dropped by the backend (you'll see a
   `dropped_computes` warning and get counts only).
2. Read the shape, not just the size. p50 ≈ p95 ≫ fast → everything is slow
   (systemic: pool exhaustion, cold resource, config). p50 fast but p95/p99
   blow up → **only some requests hit the slow path**, which usually means
   the latency is input-dependent (payload size, a particular parameter,
   a particular tenant). This shape determines what you compare in Phase 3.
3. Optionally group by a time `interval` to check whether the slowdown is
   constant, growing, or started at a specific moment (if it *started*, also
   ask what deployed/changed then).

Results are in nanoseconds — convert before reporting (1ms = 1,000,000ns).

## Phase 2 — Pull exemplar traces (slow AND fast)

Use `search_datadog_spans` to collect trace IDs:

- Slow exemplars: `service:<svc> resource_name:"<entry resource>"
  @duration:><threshold>` sorted `-@duration`. Duration filters are in
  **nanoseconds** (2s = `2000000000`).
- Fast exemplars: same query with `@duration:<` around the p50. The fast
  trace is your control — the slow-minus-fast diff is the cleanest possible
  signal for *which segment grew*.
- These responses are verbose (container tags, infra tags). Cap `max_tokens`
  (~4000) when you only need trace IDs and durations.

Grab 2–3 slow trace IDs, not one: you'll check the gap is consistent, not a
one-off (GC pause, noisy neighbor).

## Phase 3 — Gap analysis (the heart of the skill)

Retrieve the full span tree with `get_datadog_trace`. For small or
single-service traces use flat mode (the default); for large multi-service
traces start with `only_service_entry_spans=true` to find which service owns
the time, then expand that service. Always pass `extra_fields` (at minimum
`["error.*", "http.*", "span.kind", "db.*", "peer.*"]`) and
`max_tokens >= 15000`.

For each span that carries significant time, starting at the root:

1. **Compute self-time**: `parent.duration − union(child intervals)`. Use
   the interval *union*, clipped to the parent's window — concurrent/async
   children overlap, and summing them double-counts.
2. **Locate the uncovered windows**: sort children by start time, walk the
   timeline, record every stretch not covered by any child. Ignore noise;
   care about windows that are a meaningful fraction of the request (>10% or
   >50ms, whichever is larger).
3. **Bound each gap with its bracketing spans**: the last span to end before
   the gap and the first to start after it. These two operations are your
   anchors into the code — the invisible work runs between their call sites.
4. **Repeat on the slow vs fast exemplar** and diff: which window grew? A
   gap that's 5ms in fast traces and 3,000ms in slow ones is your target.

Two timestamp pitfalls, learned the hard way:

- `get_datadog_trace` truncates `start_time`/`end_time` to whole seconds;
  `duration_ms` is precise. For millisecond-precision span boundaries, query
  `search_datadog_spans` with `trace_id:<id>` — its
  `starttimestamp`/`endtimestamp` carry milliseconds.
- Trace IDs for `get_datadog_trace` must be the 32-char lowercase hex form
  (as returned in span results), no dashes.

For traces with more than a dozen children, don't eyeball the interval math —
write a few lines of Python in a scratch file to compute the union and the
uncovered windows from the span list. Precision here is what makes the report
credible.

**If there is no meaningful gap** — children account for the parent — the
bottleneck is an instrumented operation. Say so explicitly, identify the slow
span instead (slow query, slow downstream, N+1 pattern: many sequential
similar spans), and continue to Phase 5 with *that* span as the anchor.

## Phase 4 — Corroborate

- Confirm the gap recurs across your other slow exemplars, in the same
  position (between the same bracketing operations).
- Look for what distinguishes slow requests from fast ones in span data:
  request attributes, URL params, payload/batch sizes, `db.row_count`,
  custom attributes (request them via `custom_attributes` on span search).
  Input-dependence is the "why" behind most tail-latency gaps.
- If spans are thin on attributes, search logs scoped to a slow
  `trace_id:<id>` — application logs inside the gap window often name the
  function doing the work.

## Phase 5 — Map the gap to code

Now leave Datadog and open the codebase (read-only):

1. **Find the repo.** Spans carry `git.repository_url` and `git.commit.sha`
   when source-code integration is on — use them to confirm you're reading
   the same code (and the same revision) that produced the traces. If the
   repo isn't available locally, report the repo URL + commit and the
   bracketing operations, and state that function-level identification needs
   the source.
2. **Anchor on the bracketing spans.** Grep for what they contain: the SQL
   fragment, the HTTP path, the queue/topic name. That locates the two call
   sites in the handler.
3. **The gap code is everything between the anchors**: the statements after
   call site A and before call site B, plus everything they call
   transitively. Read those functions.
4. **Look for a mechanism that matches the measurements**: nested loops over
   request-sized inputs (does the gap scale with an input the way O(n²)
   would?), per-item hashing/serialization/compression, synchronous
   sleeps/retries/backoff, chatty un-instrumented IO, lock waits. Naming a
   function is half the job — tie its mechanism to the observed numbers and
   to the slow-vs-fast difference found in Phase 4.
5. Cite candidates as `file:line` with the call path from the handler
   (`checkout() → compute_pricing() → _rule_matches()`), ranked by
   confidence if there's more than one.

## Report structure

Deliver findings in this shape (prose quality matters — a teammate should be
able to act on it without asking follow-ups):

```
# Latency RCA: <service> — <endpoint>
## Verdict
One paragraph: N ms of the M ms request is unaccounted self-time between
<op A> and <op B>; the code in that window is <function> (<file:line>),
slow because <mechanism>; it bites when <condition>.
## Latency profile
Window, request count, p50/p95/p99/max table (ms). What the shape implies.
## Trace evidence
Slow exemplar: deep link + timeline table (span, start offset, duration).
Gap boundaries and size. Fast exemplar contrast. Consistency across
exemplars.
## Code identification
file:line references, call path, the mechanism, and why it matches the
measurements. Alternatives considered and why they're ruled out (or ranked).
## Suggested confirmation (no changes made)
The cheapest next step that would prove it live — e.g. a Dynamic
Instrumentation span probe on the suspect function, or a custom span (see
dd-trace-instrumentation) — explicitly noted as NOT done by this
investigation.
```

Format Datadog entities as inline tags in backticks (`service:checkout-service`),
link spans as `<base_url>/apm/trace/<trace_id>?spanID=<span_id>`, and state
findings objectively ("`compute_pricing` accounts for ~3.1s") rather than
narrating yourself.

## Pitfall quick-reference

| Pitfall | Symptom | Fix |
|---|---|---|
| `duration` in aggregate computes | percentiles silently dropped | use `@duration` |
| duration filters in ms | empty/absurd results | query values are **nanoseconds** |
| second-truncated trace timestamps | gaps look aligned to whole seconds | `search_datadog_spans` with `trace_id:` for ms precision |
| summing overlapping children | negative/false gaps on async code | interval union, clipped to parent |
| one slow exemplar | chasing a GC pause or one-off | verify gap across 2–3 slow traces |
| default `now-1h`, sampled retention | "no slow traces found" | widen window; tail traces are diversity-sampled |
| truncated trace response | missing spans → phantom gaps | `max_tokens >= 15000`, expand hidden spans before concluding |
