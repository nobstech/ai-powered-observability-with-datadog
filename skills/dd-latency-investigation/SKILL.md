---
name: dd-latency-investigation
description: >-
  Run the FULL closed-loop latency investigation from one command: find the
  slowdown, prove it live, and confirm the root cause — end to end, no redeploy.
  Use this whenever someone wants a slowdown not just explained but PROVEN on a
  running service: "figure out why checkout is slow and prove it", "run the full
  latency investigation on payments-api", "find the bottleneck, instrument it
  live, and tell me if the theory holds", "root-cause the p99 and verify it with
  dynamic instrumentation". It orchestrates dd-trace-rca (find, read-only) →
  dd-dynamic-instrumentation (live probes via browser automation) → a wait for
  the probes to catch traffic → dd-hypothesis-verdict (rule the hypothesis
  confirmed/refuted), and closes with one self-contained report. It creates real
  probes and involves a browser step and a multi-minute wait, so it is
  semi-interactive. Trigger it even when the user never names the sub-skills or
  says "pipeline". (For a read-only "just tell me why it's slow", use
  dd-trace-rca alone.)
---

# End-to-end latency investigation (find → prove → confirm)

This is the conductor for a three-skill loop that turns a latency complaint into
a proven root cause without a redeploy:

```
  dd-trace-rca            →  dd-dynamic-instrumentation  →  wait  →  dd-hypothesis-verdict
  (find where/why,           (make the suspect code                  (read the fresh telemetry
   read-only; forms a         observable with live probes             back; rule the hypothesis
   falsifiable hypothesis)    over remote config)                     CONFIRMED / REFUTED)
```

Each stage already does its job well on its own; your value here is *sequencing*
them, carrying the hypothesis and its falsifiable prediction cleanly from one to
the next, managing the wait, and delivering a single consolidated result. You
are the glue, not a fourth analyst — lean on each sub-skill to do its own work.

**Set expectations up front with the user**, because this loop is not a silent
one-shot: it will (1) **create live probes** on a running service — a write
action, reversible but real; (2) drive a **browser automation tool**, which may need the
user to be logged into Datadog and to approve browser actions; and (3) **wait
several minutes** for probes to activate and catch traffic. Say this before you
start so the pauses aren't a surprise.

## Ground rules

- **Persist artifacts to a run directory** so the investigation survives the
  multi-minute wait (and any context summarization). Everything downstream reads
  from these files, not from memory.
- **One hypothesis at a time.** RCA may surface more than one candidate; carry
  the top one through the loop, and note the rest for a follow-up pass.
- **Invoke each sub-skill the way your harness invokes skills** (by name, slash
  command, or skill tool) and let it run its own workflow — don't reimplement
  RCA's gap analysis or DI's browser flow here.
- **Pause for the human at the browser step.** If DI needs a Datadog login or
  action approval, stop and ask; don't try to authenticate on their behalf.
- **Offer teardown at the end; never auto-delete.** Probes persist and
  reactivate on restart — the final report lists them and offers removal.
- **The deliverable is one consolidated report.** The loop ends with a single
  self-contained report (`investigation-report.md`, Phase 6) that carries the RCA,
  the hypothesis, and the verdict on one page, so a teammate can act on it without
  opening the other run-directory files.

## The run directory and its artifacts

At the start, create a working directory (default: `dd-investigation-<service>-<ts>/`
in the current working directory; use a temporary directory if the cwd isn't a
good home). Get a timestamp with `date -u +%Y%m%d-%H%M%S`. Write, in order:

- `01-rca-report.md` — dd-trace-rca's full output.
- `02-probe-manifest.json` — the contract between DI and the verdict skill (schema
  below). dd-dynamic-instrumentation writes this.
- `03-verdict.md` — dd-hypothesis-verdict's adjudication.
- `investigation-summary.md` — your consolidated narrative (the internal record the
  final report is written from).
- `investigation-report.md` — the self-contained report you hand to the user
  (Phase 6).

### Probe manifest schema (`02-probe-manifest.json`)

This is the load-bearing hand-off. Keep it exactly this shape so DI (writer) and
dd-hypothesis-verdict (reader) agree:

```json
{
  "service": "checkout-service",
  "env": "demo",
  "version": "1.0.0",
  "base_url": "https://app.datadoghq.com",
  "resource": "POST /checkout/checkout",
  "hypothesis": "compute_pricing owns the ~900ms self-time gap; input-dependent on coupon_count",
  "predicted": {
    "where": "a compute_pricing span ≈ the ~900ms gap, between the two sqlite spans",
    "why": "p95 grouped by pricing.rules_evaluated is flat for small values and explodes for large ones"
  },
  "measured_gap_ms": 900,
  "probes": [
    {"name": "di-pricing-span", "type": "span", "location": "app/pricing.py:compute_pricing",
     "expression": null, "condition": null, "tag_name": null, "proves": "where", "status": "active"},
    {"name": "di-pricing-rulecount", "type": "span_tag", "location": "app/pricing.py:compute_pricing",
     "expression": "len(discount_rules)", "condition": null, "tag_name": "pricing.rules_evaluated",
     "proves": "why", "status": "active"}
  ],
  "created_at": "2026-07-02T13:21:00Z",
  "notes": "keep traffic flowing; heavy bucket reads ~4000 rules"
}
```

`type` ∈ `span | span_tag | log | metric`; `proves` ∈ `where | why | forensics | rate`.

## Phase 0 — Setup

Confirm the pieces are present: the Datadog MCP is available (all three stages
use it), a browser automation tool is available (DI needs it), and you have a target — a
service/endpoint or a plain "why is X slow." Create the run directory. Tell the
user the plan and the three caveats above.

## Phase 1 — Find (dd-trace-rca)

Invoke **dd-trace-rca** for the target and save its report to `01-rca-report.md`.
From it, extract for the manifest: `service`/`env`/`version`, `resource`, the
suspect `function` + `file`(:line), the `measured_gap_ms`, the driver variable,
and the **falsifiable `predicted` result** (RCA's report ends with a "Suggested
confirmation" — that names the probe(s) to add). 

**Branch on what RCA found:**
- *Un-instrumented gap with a named function* (the common case) → proceed to
  Phase 2 with that as the hypothesis.
- *The bottleneck is an already-instrumented span* (a slow query / downstream —
  no gap) → DI has little to add for the WHERE; consider proving only the WHY
  (a Span Tag correlating the input), or stop and report the RCA finding as
  already-proven. Say which and why.
- *No function identified* (repo unavailable, or the gap couldn't be bounded) →
  DI can't place a probe precisely. Surface this and pause for the user rather
  than guessing a location.

## Phase 2 — Prove (dd-dynamic-instrumentation)

Invoke **dd-dynamic-instrumentation** with the RCA hypothesis (service/env,
file+function, what to prove, the driver variable). In this orchestrated context,
DI's job ends when the probes are **confirmed active**: it creates the probes via
browser automation and writes `02-probe-manifest.json` — it **skips its own
read-back**, because Phase 4 (the verdict skill) owns that after the wait.

Handle the browser human-in-the-loop: if DI reports a login screen or a
greyed-out control (missing `debugger_write`), relay that to the user and wait.
If DI can't get a probe to activate, don't proceed to the wait — surface it.

## Phase 3 — Wait for activation and accumulation

Probes activate over Remote Config in seconds-to-~a-minute, and then need
post-activation traffic to accumulate before there's anything to read. **Wait
until the new telemetry actually appears, with a floor and a ceiling:**

- Poll the matching read-back (the WHERE span in a fresh trace, or the WHY tag
  via `aggregate_spans`) every ~60s, starting after a ~60–120s floor, up to a
  ~8–10 min ceiling. Stop as soon as the new telemetry shows up.
- **Keep traffic flowing** the whole time — for a demo or test stack, ensure its
  load generator is running; for a real service, confirm live traffic or trigger
  the endpoint.
- Mechanism: use whatever your harness offers for waiting without blocking — a
  background timer or `sleep` between polls, or a watch loop on the read-back
  condition; a fixed few-minute wait is the fallback. Don't advance to Phase 4
  on an empty read-back before the ceiling — that produces a false "inconclusive."

## Phase 4 — Adjudicate (dd-hypothesis-verdict)

Once telemetry is present, invoke **dd-hypothesis-verdict**, pointing it at
`02-probe-manifest.json`. It reads the telemetry back, compares observed vs. the
`predicted` result, and writes `03-verdict.md` with a CONFIRMED / REFUTED /
PARTIAL / INCONCLUSIVE call and the numbers behind it.

If the verdict is **inconclusive** (no post-activation data), loop back to
Phase 3's wait/traffic — don't treat it as an answer. If **refuted/partial**,
the loop can re-aim: hand what you now know (this function/attribute is not the
cause) back to dd-trace-rca for another pass.

## Phase 5 — Consolidate the narrative

Write `investigation-summary.md`: the gap RCA measured → the probes DI added →
the verdict, as one narrative a teammate can act on, linking the three run-dir
files. This file is the internal record the final report is written from, so
keep it structured (links, tables, bullets) rather than trying to make it flow —
the readable narrative goes in the report you write next.

```
# Latency investigation: <service> — <endpoint>
## Outcome
One paragraph: RCA found <gap> in <function>; DI proved it with <probes>; the
verdict is <CONFIRMED/…> because <numbers>. State the fix if confirmed, or the
re-aim if not.
## The loop, stage by stage
- Find (dd-trace-rca): <gap, function, prediction> — 01-rca-report.md
- Prove (dd-dynamic-instrumentation): <probes created + active> — 02-probe-manifest.json
- Confirm (dd-hypothesis-verdict): <verdict + key numbers> — 03-verdict.md
## Probes still active — teardown
<names> — offer to disable/delete.
```

## Phase 6 — Write the consolidated report

The loop's deliverable is a single self-contained report, `investigation-report.md`
in the run directory, written for the teammate who has to act on it. Commit to the
verdict near the top and earn it with the real numbers (the measured span duration
next to the gap it fills, the p95 jump across buckets of the driver tag), name the
fix and its owner, and state the one honest caveat plainly.

The report must stand on its own: put the substance (numbers, tables) inline.
Datadog trace deep-links are fine, but don't make the reader open
`01-…`/`02-…`/`03-…` to follow the argument.

Sections, top to bottom — this is the RCA report, the hypothesis, and the verdict on
one page:

1. **Header + verdict** — `<service> — <endpoint>`, and the verdict as a status
   label on its own line: CONFIRMED, REFUTED, PARTIAL, or INCONCLUSIVE.
2. **The outcome** — one paragraph: the gap RCA measured, the probes that
   proved it, the verdict and the numbers behind it, and the fix (or the re-aim).
3. **The hypothesis** — what we thought was slow and the *falsifiable* prediction we
   set out to test (the manifest's `predicted` block).
4. **Find → Prove → Confirm** — the three stages, each with its key numbers: RCA's
   gap and suspect function; the probes DI created and that they went active; the
   verdict skill's read-back.
5. **Evidence** — the tables that carry the proof (the span breakdown, latency grouped
   by the driver tag), with the Datadog trace deep-links.
6. **The fix** — the code change and its owner if confirmed; the next hypothesis if not.
7. **Probes still active** — list them by name/id and status, which feeds the teardown ask.

Then present the report to the user as the deliverable: its path, plus the verdict
and outcome paragraph inline. If your harness can publish or share documents (a
gist, a wiki page, a ticket comment), offer to; don't do it unasked.

## Phase 7 — Offer teardown

Finally, **offer teardown** of the probes (disable is safe and reversible; deleting
can raise a browser dialog) — list them by name and let the user decide; don't
auto-delete.

## Failure handling quick-reference

| Situation | What it means | Do |
|---|---|---|
| RCA finds no gap (slow span is visible) | DI can't add a WHERE | prove only the WHY, or report the already-instrumented finding |
| RCA names no function (no repo) | DI has no probe location | pause; ask the user for the source or a location |
| Browser needs login / control greyed out | not authenticated / missing `debugger_write` | relay to user, wait; don't authenticate for them |
| Probe won't activate | Remote Config off, stale `DD_VERSION`, wrong env | surface it; don't start the wait against a dead probe |
| Wait ceiling hit, still no telemetry | no traffic, or probe not really active | keep traffic flowing; re-check probe status; report INCONCLUSIVE, not refuted |
| Verdict = refuted / partial | the theory (partly) misses | re-aim: hand the new info back to dd-trace-rca for another pass |
