# Probe types — what each proves, and where the answer shows up

Four probe types. Choosing the right one *is* the translation from hypothesis
to evidence, so pick by the question you're answering, not by habit.

| Probe | What it does | What it emits | Answers the question |
|---|---|---|---|
| **Span** (Dynamic Span) | Wraps the target **method** in a new APM span for its whole execution; if it throws, the exception lands on the span's `error` tag. | A new span inside the trace. | **WHERE** is the time going? Puts a name and a duration on invisible self-time. |
| **Span Tag** (Span Decoration) | Adds tag(s) to an **existing** span — the active span or the service entry span. Each tag = name + value expression + optional condition. | Tags on an existing span (no new span). | **WHY / for which inputs?** Correlate latency with a captured value (rule count, batch size, tenant). |
| **Log** (Dynamic Log) | Runs a log statement at a `file:line` or method; message is a template with `{expr}` slots; can capture params + locals; optional condition. | A **dynamic log** in Log Management, tagged `source:dd_debugger`. | **What were the actual values?** Forensic snapshot of one pathological execution. |
| **Metric** | Emits a custom metric each time the line/method runs; value is an expression. | Metric `dynamic.instrumentation.metric.probe.<name>` (count / gauge / histogram). | **How often / how big, in aggregate?** Rate of a branch, distribution of a size. |

## The canonical two-probe RCA sequence

Most latency hypotheses are proven by two probes in order — a good default for
most services:

1. **Span probe first — prove the WHERE.** A `dd-trace-rca` hypothesis usually
   names a function sitting in an un-instrumented self-time gap (e.g.
   "`compute_pricing` accounts for ~900ms"). A Span probe on that function
   turns the gap into a named, timed span. If the new span's duration ≈ the
   gap, the WHERE is proven: the time really is in that function.

2. **Span Tag probe second — prove the WHY.** A span says the function is slow;
   it doesn't say *for which requests*. Add a Span Tag whose value is the
   suspected driver (e.g. `len(discount_rules)`), then group the function's
   spans by that tag and look at p95 per bucket. Flat-then-explodes = the
   input dependence is proven, and you can name the threshold where it bites.

**Log/snapshot** is the optional third beat — a conditional capture
(`len(discount_rules) > 500`) that shows the actual argument and local values
for one bad request, execution-level detail with no debugger attached.
**Metric** is for a different shape of question (how often does the slow branch
run, across all traffic) and is rarely the primary proof for a single-endpoint
latency hypothesis.

## Which expression goes where (per probe type)

- **Span:** location only (method). No expression — the proof is the duration.
- **Span Tag:** a **value** expression per tag (any type), plus an optional
  **condition**. Target = active span (default) or service entry span.
- **Log:** a **message template** with `{expr}` slots, an optional
  variable/param **capture** toggle, and an optional **condition**.
- **Metric:** a **metric name**, a type (count / gauge / histogram), and a
  numeric **value** expression.

See `expression-language.md` for the syntax of every expression field.

## Where results appear (this is how you VERIFY)

| Probe | Product view | How to read it back |
|---|---|---|
| **Span** | APM Trace Explorer | The new span appears inside the method's trace. Dynamic spans are **internal and may not be indexed** by default — via the MCP, `get_datadog_trace` on a fresh trace shows it in the tree; `search_datadog_spans`/`aggregate_spans` may need the span indexed to filter on it. |
| **Span Tag** | APM Trace Explorer | The tag becomes a span facet. Via the MCP, `aggregate_spans` grouped by the new `@tag` gives p95-per-bucket — the quantified WHY. |
| **Log** | Log Explorer | Filter `source:dd_debugger` (plus service/env). Via the MCP, `search_datadog_logs`. Retention may require a logs index for `dd_debugger`. |
| **Metric** | Metrics Explorer | Metric `dynamic.instrumentation.metric.probe.<name>`, broken down by service/env/version. Via the MCP, `search_datadog_metrics` / `get_datadog_metric`. |

## Limits that shape how you design a probe

- **Log probe rate limit:** ≤ 5,000 executions/sec per instance normally, but
  **1 hit/sec when variable/param capture is enabled** — so a capture log is a
  *sampling* tool, not a firehose. Don't expect to catch every bad request;
  use a tight condition so the one hit you get is a pathological one.
- **Metric probes are NOT rate limited** — they fire on every invocation.
  Fine for counters; be deliberate on very hot paths.
- **Capture depth (when capturing variables):** references followed 3 levels
  deep; first 100 collection items; first 255 string chars; 20 fields per
  object; static fields not collected. If the value you need is deeper than
  that, capture something shallower that still proves the point (e.g.
  `len(x)` rather than the whole of `x`).
- **PII redaction is on by default** — values for sensitive identifier names
  (`password`, `accessToken`, …) are scrubbed in your infra before upload.
  Prefer capturing sizes/counts/flags over raw payloads; you rarely need the
  sensitive value to prove a latency hypothesis. Full redaction config is in
  `prerequisites.md`.

## Language support caveat

Not every language supports every probe type. Python/Java/.NET support all
four. **Node.js** currently supports **only file/line dynamic logs with
capture** — no metrics/spans/span tags. Ruby and PHP also drop capabilities.
Before promising a Span or Span Tag probe on a non-Python/Java/.NET service,
check the support matrix in `prerequisites.md`.
