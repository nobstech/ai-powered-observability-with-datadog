---
name: dd-hypothesis-verdict
description: >-
  Read freshly-added Datadog Dynamic Instrumentation telemetry back and rule a
  latency/RCA hypothesis CONFIRMED, REFUTED, or PARTIAL — with numbers and trace
  links, never vibes. Use this after probes have been created (by
  dd-dynamic-instrumentation) and post-activation traffic has accumulated,
  whenever someone asks "did the probe confirm it?", "was compute_pricing
  actually the bottleneck?", "check whether the hypothesis held", "read back the
  DI telemetry and give a verdict", or "is the slow path really
  input-dependent?". It is the final step of the dd-latency-investigation loop
  and also works standalone when probes already exist. Strictly read-only on the
  telemetry: it never creates or edits probes (it offers teardown at the end).
  Trigger it even when the user never says "verdict" or "hypothesis". (To CREATE
  the probes, use dd-dynamic-instrumentation first; to FIND the slowdown from
  scratch, use dd-trace-rca.)
---

# Adjudicate a latency hypothesis against live DI telemetry

Someone formed a hypothesis about why a service is slow (`dd-trace-rca`:
"`compute_pricing` owns the ~900ms gap, and it's input-dependent on
`coupon_count`"), then made it observable by adding Dynamic Instrumentation
probes (`dd-dynamic-instrumentation`). The probes have now been live long enough
to catch real traffic. Your job is the closing move: **pull the fresh telemetry,
hold it against the hypothesis's own prediction, and commit to a verdict** —
confirmed, refuted, or partial — backed by numbers and links.

The discipline that matters here is falsifiability. A good hypothesis came with a
*predicted result* ("the new span will be ≈900ms"; "p95 grouped by the tag will
be flat then explode"). You are checking observed-vs-predicted, not looking for
anything that vaguely agrees. A probe that fired is not proof; the *measurement*
against the prediction is.

## Ground rules

- **Read-only on the telemetry.** You query via the Datadog MCP; you do not
  create, edit, or (until the teardown offer) delete probes. Like `dd-trace-rca`,
  you observe and conclude.
- **Every verdict gets numbers and a link.** Span durations, p95-per-bucket
  tables, captured snapshot values, trace deep links. A conclusion without
  telemetry is not a verdict.
- **Only the post-activation window counts.** Probes emit only on code that ran
  *after* they activated. Query a recent window (the probes were just created);
  telemetry from before activation is irrelevant and misleading.
- **Distinguish "refuted" from "inconclusive."** No telemetry because the theory
  is wrong is a *refutation*; no telemetry because there was no traffic, the
  probe hasn't activated, or you queried too early is *inconclusive* — a
  data-collection problem, not an answer. Never report refuted when you actually
  have no data. Say which one it is and, if inconclusive, what to fix.

## Phase 0 — Intake: what was hypothesized, what was probed

Establish two things: the **hypothesis + its prediction**, and the **probes** to
read back. In priority order:

1. **A probe manifest from the pipeline.** If invoked by
   `dd-latency-investigation`, read `02-probe-manifest.json` from the
   investigation run directory. It carries the service/env/version, the
   resource, the one-line hypothesis, the **falsifiable `predicted` result**,
   the `measured_gap_ms`, and the list of probes (each with `type`, `location`,
   `expression`/`tag_name`, and what it `proves`). This is the cleanest input.
2. **From context / the prior report.** If the RCA report and DI's "Probes
   created" table are already in the conversation, use those.
3. **Ask.** If neither exists, ask the user: which service/env, which probes
   (names + types), and what the hypothesis + expected result were. You cannot
   adjudicate a prediction you don't have.

Then load Datadog guidance once: `load_datadog_skill` for `datadog/traces`,
`datadog/logs`, and `datadog/visualizations`. Set your query window to a recent
span that starts at (or just before) probe activation — a relative window like
`now-15m` is usually right since the probes were just created; widen if traffic
is sparse. **Confirm traffic actually flowed in that window** (`aggregate_spans`
COUNT) before concluding anything — no traffic means inconclusive, not refuted.

## Phase 1 — Read back the telemetry, per probe

Match each probe to its read-back (mirrors `dd-dynamic-instrumentation`'s
verification):

- **Span probe (proves WHERE)** → `get_datadog_trace` on a fresh slow trace for
  the resource; the dynamic span for the target function now appears in the tree.
  Record its duration and its position (between the bracketing operations). Grab
  the deep link. *(Dynamic spans are internal and may be unindexed, so a trace
  fetch is more reliable than `search_datadog_spans` for the new span itself.)*
- **Span Tag probe (proves WHY)** → `aggregate_spans` computing **P95 on
  `@duration`**, grouped by the new `@<tag>` (e.g. `@pricing.rules_evaluated`),
  over the window. This yields p95-per-bucket — the input-dependence curve.
- **Log/snapshot probe (forensics)** → `search_datadog_logs` filtered
  `source:dd_debugger` (+ service/env); open a snapshot and read the captured
  argument/local values for a pathological request.
- **Metric probe** → `search_datadog_metrics` / `get_datadog_metric` for
  `dynamic.instrumentation.metric.probe.<name>`.

**`@duration` units trap:** in a probe expression `@duration` is **milliseconds**,
but in `search_datadog_spans` filters and `aggregate_spans` computes it is
**nanoseconds** (500 ms = `500000000`). Don't carry one unit into the other, or a
filter returns nothing/everything and you'll misread it as refuted.

If a read-back is empty: before calling anything refuted, check (a) traffic in
the window, (b) the probe's status is actually active, (c) you're not querying a
pre-activation window, and (d) for dynamic spans, that you fetched a full fresh
trace rather than relying on an unindexed span search. Empty-after-those-checks
on the WHY probe (the tag exists but doesn't split latency) *is* evidence toward
refutation; empty because of (a)–(d) is inconclusive.

## Phase 2 — Adjudicate: observed vs. predicted

Compare each observed number to the Phase-0 prediction and commit:

- **WHERE — confirmed** when the new span's duration ≈ the `measured_gap_ms`
  (same order of magnitude, accounting for it being a fraction of the request)
  and it sits between the expected bracketing operations. **Refuted** when the
  span comes back small relative to the gap — the invisible time is elsewhere.
- **WHY — confirmed** when p95 grouped by the tag is flat/low for small values
  and explodes for large ones, and the heavy bucket's p95 ≈ the gap; name the
  threshold where it turns. **Refuted** when p95 is flat across all buckets — the
  latency is not driven by that variable.
- **Overall:** **confirmed** if both the where and the why hold; **partial** if
  one holds and the other doesn't (e.g. the function is the hot spot, but not for
  the reason predicted); **refuted** if the where fails; **inconclusive** if you
  lack post-activation data (loop back to waiting / traffic, not to a verdict).

State the numbers that drove the call. "Confirmed" is a `compute_pricing` span
≈ the 900ms gap **and** a flat-then-explodes p95-by-rule-count split; anything
less gets the weaker label, explicitly.

## Phase 3 — Verdict report

Deliver in this shape:

```
# Hypothesis verdict: <service> — <function / endpoint>
## Verdict
CONFIRMED / REFUTED / PARTIAL / INCONCLUSIVE — one paragraph: the hypothesis was
<X> (predicted <Y>); the probes measured <numbers>; therefore <verdict>. Include
the before→after ("the ~900ms gap now resolves to a 912ms compute_pricing span").
## Evidence
Per-probe read-back with numbers and links: span duration vs. the measured gap;
p95-per-bucket table for the tag; captured snapshot values; trace deep links
(<base>/apm/trace/<trace_id>?spanID=<span_id>).
## Hypothesis check
A small table: Prediction (from Phase 0) | Observed | Holds? — one row per claim
(WHERE, WHY). Make the falsification explicit where it applies.
## Next step
- CONFIRMED → name the fix the evidence points to (e.g. the O(n²) rule scan) and
  who owns it; the loop is closed.
- REFUTED / PARTIAL → the time is (partly) elsewhere; hand back to dd-trace-rca
  with what you now know (this window/attribute is NOT the cause) to re-aim.
- INCONCLUSIVE → what to fix (ensure traffic, wait longer, re-check probe status)
  and that the read-back should be retried, not concluded.
## Probes still active — teardown
List each probe by name. They persist and reactivate on restart; offer to
disable (safe, reversible) or delete them. Default: leave them and let the user
decide — do not auto-delete.
```

State findings objectively ("the `di-pricing-rulecount` split shows p95 of 7ms
at 5 rules vs 840ms at 4000") and format Datadog entities as inline backtick
tags.

## Pitfall quick-reference

| Pitfall | Symptom | Fix |
|---|---|---|
| Refuted vs inconclusive confusion | calling it "refuted" on empty data | verify traffic + probe-active + post-activation window first; empty-because-no-data is INCONCLUSIVE |
| `@duration` unit mixup | p95 query returns nothing/absurd values | expression `@duration` = ms; span-query/`aggregate_spans` `@duration` = ns (500ms = `500000000`) |
| Dynamic span not searchable | span-search misses the new span | it's internal/unindexed — use `get_datadog_trace` on a fresh slow trace |
| Querying too early | probe active but no telemetry | probes need seconds-to-~a-minute to activate AND post-activation traffic; widen/retry the window |
| Reading a stale window | numbers look unchanged | query only the window AFTER activation, not the whole day |
| Tag not yet on spans | group-by returns one bucket | give traffic time to carry the new tag; confirm the Span Tag probe is active |
