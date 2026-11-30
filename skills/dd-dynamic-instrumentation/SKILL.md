---
name: dd-dynamic-instrumentation
description: >-
  Prove a latency hypothesis LIVE with Datadog Dynamic Instrumentation, driven
  through browser automation — no code change, no redeploy. Use this whenever
  someone has a hypothesis about which function or line is slow (or is throwing,
  or runs too often) and wants to confirm it on a running service: "prove that
  compute_pricing is the bottleneck", "add a span/log/metric probe without
  deploying", "instrument the running app to see why it's slow", "capture the
  actual variable values on the hot path in prod", "confirm the slow path is
  input-dependent". It executes the 'Suggested confirmation' that ends a
  dd-trace-rca report. DI probes can only be created in the Datadog UI, so this
  skill builds them with a browser automation tool and reads the telemetry back
  through the Datadog MCP to quantify the proof. Trigger it even when the user
  never says "Dynamic Instrumentation" or "probe". (To *find* what's slow from
  scratch, use dd-trace-rca first; this skill proves a hypothesis you already
  have.)
---

# Datadog Dynamic Instrumentation — proving a hypothesis live

Static instrumentation shows you only what someone thought to instrument at
deploy time. When a request is slow but the hot code carries no span, APM shows
an **unexplained self-time gap** and the usual move is to ship a redeploy that
adds logging — hours later, maybe. Dynamic Instrumentation (DI) collapses that
loop: you attach a probe to a running process over Remote Configuration, new
telemetry flows within seconds, and the hypothesis is confirmed or refuted on
live traffic **without touching the code or restarting anything**.

This skill is the **actuator**. Something upstream — usually `dd-trace-rca`, or
the user themselves — has already produced a *hypothesis*: "the time is in
`compute_pricing`", "it's slow only when `coupon_count` is large", "this branch
throws on tenant X". Your job is to turn that hypothesis into the smallest set
of probes that will prove or disprove it, create them through the browser (DI
is UI-only), let production traffic exercise them, and then read the telemetry
back and report a verdict backed by numbers.

## Ground rules

- **This skill writes — so be deliberate.** Unlike `dd-trace-rca` (strictly
  read-only), you create live probes on a running service. Probes are additive
  and removable, but they add data volume and overhead, so create the *fewest*
  that prove the point, confirm each one, and offer teardown at the end. Don't
  auto-delete — deleting is destructive and outward-facing (see teardown).
- **Prove with numbers, not vibes.** A probe that fired isn't proof; the
  *measurement* is. Every claim gets telemetry and a link: the new span's
  duration next to the gap it fills, p95-per-bucket for a tag, the captured
  values from a snapshot. A probe with no read-back is an unfinished job.
- **Real data only.** All confirming numbers come from live Datadog telemetry
  read back via the MCP. Never estimate or narrate what a probe "would" show.
- **Give the browser literals, not intent.** "Span probe on `compute_pricing`
  in `app/pricing.py`" beats "instrument the slow thing." Decide the exact
  strings in Phase 1 so Phase 2 is pure execution.
- **One probe at a time.** Create it, confirm it's active, read it back, *then*
  move to the next. Isolated steps keep failures diagnosable.

If you're handed no hypothesis at all — the user wants to *discover* what's slow
— that's `dd-trace-rca`'s job; do that first, then come back here to prove its
finding.

## Phase 0 — Intake the hypothesis and pre-flight

**Extract a testable hypothesis.** From the `dd-trace-rca` report's "Suggested
confirmation" line, or from the user, pin down:

- **Target:** `service`, `env`, `version`; the `file` + `function`/method (or
  `file:line`).
- **The claim, in one of these shapes** — this determines the probe type:
  - *WHERE* — "the time is in function F" → a **Span** probe.
  - *WHY / which inputs* — "it's slow when variable V is large" → a **Span Tag**
    probe capturing V (usually `len(V)`).
  - *Forensics* — "show me the actual values on a bad request" → a conditional
    **Log** (snapshot) probe.
  - *How often / how big* — "this branch runs too often" → a **Metric** probe.
- **The predicted result** — state what you expect to see if the hypothesis is
  true, so verification is a clean yes/no (e.g. "the Span will show ~900ms,
  matching the gap"; "p95 will be flat below ~1000 rules and explode above").

**Pre-flight (fail fast before opening the browser).** Confirm the target is
actually instrumentable, using the Datadog MCP so you don't drive the browser
against a dead service:

- Load Datadog guidance once: `load_datadog_skill` with
  `skill_name="datadog/traces"` (and `datadog/visualizations` for the read-back
  charts). If the service name is uncertain, `search_datadog_services`.
- **Confirm the service is receiving traffic *right now* — treat this as a hard
  gate, not a footnote** (`aggregate_spans` COUNT over `now-15m`). A probe emits
  only on code that runs *after* it activates, so against an idle service you'll
  create probes, read back nothing, and misread the silence as "refuted." This
  is the single most common reason a probe "didn't work." If the count is zero,
  get traffic flowing *before* creating anything: for a demo or test stack,
  start its load generator (they often sit idle between sessions); for a real
  service, confirm live traffic or line up a way to trigger the endpoint
  yourself.
- Essential enablement (full matrix in `references/prerequisites.md`): DI
  enabled + Remote Configuration on + Unified Service Tagging
  (`service`/`env`/`version`) + Symbol DB / Source Code Integration for inline
  source. The user's Datadog login needs `debugger_write`.
- **Language supports the probe type you're planning.** Python/Java/.NET support
  all four; **Node.js supports logs only**; Ruby/PHP are partial. If the target
  language can't do a Span/Span Tag, plan a conditional Log probe instead. See
  `references/prerequisites.md`.

## Phase 1 — Plan the probes

Translate the hypothesis into exact probe specs. Read `references/probe-types.md`
to choose the type and `references/expression-language.md` to write any
expression. The default RCA sequence is two probes:

1. **Span probe to prove the WHERE.** Attach it to the suspect function. If its
   duration ≈ the self-time gap `dd-trace-rca` measured, the time really is
   there.
2. **Span Tag probe to prove the WHY.** Add a tag whose value is the suspected
   driver (e.g. `len(discount_rules)`). Grouping the function's spans by that
   tag and reading p95-per-bucket shows whether latency is input-dependent and
   where the threshold is.

Write down the literals for each probe now — service/env/version, file +
function, type, tag name + value expression, condition, and a memorable **name**
(e.g. `di-pricing-span`, `di-pricing-rulecount`). Prefer capturing
**counts/sizes/flags over raw payloads** — it sidesteps PII redaction and the
capture-depth limits, and a size is usually what proves an input-dependence
claim anyway (see limits in `references/probe-types.md`).

## Phase 2 — Create the probes via browser automation

Follow `references/browser-flow.md` — it has the session setup, navigation,
the discovery-based per-field interaction loop, and the exact fields for each
probe type. Any browser automation tool or browser MCP server that can read the
page, fill fields, and click will do; if none is available, hand the user the
written probe specs from Phase 1 and let them create the probes by hand. The
essentials:

- Create **one probe per instruction**; confirm it reaches an active/received
  state before continuing (activation over Remote Config takes seconds to ~a
  minute).
- Read the live page (DOM or accessibility tree) rather than assuming labels or
  coordinates; verify each field took; if a control fails 2–3 times, stop and
  hand the user the written spec rather than thrashing.
- Don't log in on the user's behalf, and don't trigger native dialogs (they can
  freeze browser automation) — prefer **disable** over **delete** at teardown.

## Phase 3 — Exercise it with live traffic

A probe only emits when the instrumented code runs *after* activation. If you
cleared the Phase 0 traffic gate, traffic is already flowing — but **re-confirm
it's still flowing now**, because a demo load generator can go idle between sessions
and a service that was busy an hour ago may be quiet. For a real service, ensure
live traffic or trigger the endpoint yourself. Then look for results **only in
the window after the probe went active** — verifying too early is the most
common false "it didn't work."

## Phase 4 — Verify via the Datadog MCP (this is the proof)

The browser wrote the probe; the MCP reads back what it produced and quantifies
the verdict. (When `dd-latency-investigation` is orchestrating, **skip this
phase** — stop at probes-active, write the manifest per **Orchestration hand-off**
below, and let `dd-hypothesis-verdict` adjudicate after the wait; do this
read-back yourself only when run standalone.) Match the read to the probe type
(details and query hints in `references/probe-types.md`):

- **Span** → `get_datadog_trace` on a fresh slow trace; the new span now appears
  in the tree. Compare its duration to the gap. (Dynamic spans are internal and
  may be unindexed, so a trace fetch is more reliable than a span search.)
- **Span Tag** → `aggregate_spans` computing P95 on `@duration`, grouped by the
  new `@<tag>`. The flat-then-explodes shape *is* the input-dependence proof;
  read off the threshold.
- **Log** → `search_datadog_logs` filtered `source:dd_debugger` (+ service/env);
  open a snapshot to show the captured argument/local values.
- **Metric** → `search_datadog_metrics` / `get_datadog_metric` for
  `dynamic.instrumentation.metric.probe.<name>`.

**`@duration` units trap — the token means two different things.** In a *probe
expression* (a method probe's condition/tag/template) `@duration` is the method
time in **milliseconds** — `@duration > 500` gates on 500 ms. But in the *span
queries* you verify with, `search_datadog_spans` duration filters and
`aggregate_spans` computes treat `@duration` as **nanoseconds** — the same
500 ms is `@duration:>500000000`. Same name, different unit world; don't carry
one into the other, or you'll filter for absurd thresholds and see nothing (or
everything).

Then **compare observed to the predicted result from Phase 0** and commit to a
verdict: confirmed, refuted, or partial. If refuted — the span is small, the
tag doesn't split latency — say so plainly; the real cause is elsewhere, and the
right next move is usually another probe or handing back to `dd-trace-rca`.

## Phase 5 — Report and offer teardown

Deliver the verdict in this shape (a teammate should be able to act on it
without asking follow-ups):

```
# DI confirmation: <service> — <function / endpoint>
## Verdict
One paragraph: the hypothesis was <X>; the <type> probe on <function> showed
<number>; that <confirms/refutes> it; it bites when <condition>. Include the
before→after: gap was invisible, now it's a named <N>ms span.
## Probes created
Table — name | type | location | condition / expression | status — plus a deep
link to the Dynamic Instrumentation list.
## Evidence
The read-back, with numbers and links: span duration vs. the measured gap;
p95-per-bucket table for the tag; captured snapshot values; trace deep links
(<base>/apm/trace/<trace_id>?spanID=<span_id>).
## Hypothesis check
Predicted (Phase 0) vs. observed. Confirmed / refuted / partial, and why.
## Probes still active — teardown
List each probe by name/id. They persist and reactivate on restart, so offer to
disable or delete them now (default: leave them and let the user decide; disable
is the safe, reversible choice).
```

Format Datadog entities as inline backtick tags (`service:checkout-service`),
and state findings objectively ("the `di-pricing-span` probe measured 912ms")
rather than narrating yourself.

## Orchestration hand-off

When this skill runs as the middle stage of `dd-latency-investigation`, its
responsibility narrows to **create the probes and confirm they're active** —
verification moves to `dd-hypothesis-verdict` after a wait for telemetry to
accumulate. Instead of doing Phase 4/5 yourself:

1. Once each probe is confirmed active, write the probe manifest to
   `02-probe-manifest.json` in the investigation run directory (the orchestrator
   tells you where). Keep exactly this shape so the verdict skill can read it:

```json
{
  "service": "checkout-service", "env": "demo", "version": "1.0.0",
  "base_url": "https://app.datadoghq.com",
  "resource": "POST /checkout/checkout",
  "hypothesis": "compute_pricing owns the ~900ms gap; input-dependent on coupon_count",
  "predicted": {
    "where": "a compute_pricing span ≈ the ~900ms gap",
    "why": "p95 grouped by pricing.rules_evaluated flat for small, explodes for large"
  },
  "measured_gap_ms": 900,
  "probes": [
    {"name": "di-pricing-span", "type": "span", "location": "app/pricing.py:compute_pricing",
     "expression": null, "condition": null, "tag_name": null, "proves": "where", "status": "active"},
    {"name": "di-pricing-rulecount", "type": "span_tag", "location": "app/pricing.py:compute_pricing",
     "expression": "len(discount_rules)", "condition": null, "tag_name": "pricing.rules_evaluated",
     "proves": "why", "status": "active"}
  ],
  "created_at": "<date -u +%Y-%m-%dT%H:%M:%SZ>",
  "notes": "keep traffic flowing; heavy bucket reads ~4000 rules"
}
```
   `type` ∈ `span | span_tag | log | metric`; `proves` ∈ `where | why | forensics | rate`.

2. Report the probes created and their active status back to the orchestrator,
   and **don't offer teardown here** — `dd-hypothesis-verdict` does that at the
   end of the loop, once the hypothesis has been adjudicated.

Run standalone (no orchestrator), keep doing Phase 4/5 yourself as written above.

## Pitfall quick-reference

| Pitfall | Symptom | Fix |
|---|---|---|
| Probe never activates | status never reaches active/received | Remote Config off, wrong `env`, or stale `DD_VERSION` — check `prerequisites.md` |
| Line probe lands on wrong code | span/log at an unexpected location | `DD_VERSION` mismatch; use Source Code Integration or a method-level probe |
| New span not searchable in APM | can't filter/aggregate on it | dynamic spans are internal/unindexed — use `get_datadog_trace` on a fresh trace |
| Capture log catches nothing | no `source:dd_debugger` logs | capture logs throttle to ~1/s and need a logs index; widen the window, keep traffic flowing |
| Asked for span/tag on Node.js | the field isn't offered | Node.js = **logs only**; prove it with a conditional Log probe instead |
| `len(...)` value expression rejected | form error on the tag/metric | fall back to a Log probe capturing the raw argument |
| `@duration` unit confusion | probe fires at the wrong threshold, or a verify query returns nothing/everything | expression `@duration` = **ms** (`> 500` is 500 ms); span-query / `aggregate_spans` `@duration` = **ns** (500 ms = `500000000`) |
| No traffic after activation | probe active but zero telemetry; looks "refuted" | re-confirm the service is busy in the post-activation window (Phase 0 gate); restart the load generator or trigger the endpoint |
| Verifying too early | telemetry absent right after create | only read the window **after** activation; probes take up to ~a minute |
| Browser form thrash | repeated failed clicks on one control | stop after 2–3 tries; hand the user the written probe spec to finish by hand |

## Reference files

- `references/probe-types.md` — the four probe types, what each proves, where
  results appear, and the capture/rate limits that shape probe design. Read
  when choosing a probe.
- `references/expression-language.md` — syntax for conditions, log templates,
  metric values, and tag values. Read when writing any expression.
- `references/browser-flow.md` — the browser navigation and the
  discovery-based form interaction. Read before Phase 2.
- `references/prerequisites.md` — language/version support, RBAC, enablement env
  vars, why `version` matters, PII redaction. Read when adapting to a new
  service or when a probe won't install.
