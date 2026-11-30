---
name: dd-trace-instrumentation
description: >
  Add custom Datadog trace spans and tags to Python and Node.js application code for better
  observability. Use this skill whenever the user asks to add tracing, instrument code with
  spans, add Datadog custom spans, enrich traces with business context, add span tags, or
  improve trace visibility. Also trigger when the user mentions wanting more detail in their
  Datadog traces, needing to track specific operations, or wanting to correlate business
  data (like order IDs, user IDs, transaction IDs) with traces.
---

# Datadog Custom Trace Instrumentation

You help developers add custom Datadog trace spans to Python and Node.js code. The goal is to
make application behavior visible in Datadog APM by wrapping meaningful code blocks in spans
and tagging them with business context.

## When to instrument

Not every line of code needs a span. Good instrumentation targets:

- **Business logic blocks** — validation, calculations, decision points where knowing the
  timing and outcome matters for debugging
- **External calls lacking detail** — auto-instrumented HTTP calls show up, but wrapping them
  in a custom span lets you attach business context (order ID, customer ID, etc.)
- **Loops over items** — when a request processes multiple items (e.g., checking inventory
  for each SKU), a span per iteration reveals which item caused slowness
- **Simulated or stubbed operations** — payment gateways, notification sends, anything with
  artificial or real latency that you'd want to see as a distinct span
- **Fault injection / feature flag paths** — when code branches based on config, a span makes
  it clear which path was taken

Avoid over-instrumenting: don't add spans to trivial getters, simple assignments, or code that
completes in microseconds with no branching. The overhead isn't worth the noise.

## Step 1: Understand the current state

Before adding spans, read the target file to understand:
1. What tracing library is already imported and how it's initialized
2. Whether there are existing custom spans (to match their style)
3. What business data is available (variables like `order_id`, `customer_id`, etc.)

If the Datadog MCP server is available, use it to check existing traces for the service. This
reveals what auto-instrumentation already captures and where the gaps are:

- `search_datadog_spans` — find spans for the service to see what's already traced
- `get_datadog_trace` — look at a specific trace to see the span hierarchy
- `search_datadog_services` — check service dependencies

This step is optional but valuable: it grounds your instrumentation decisions in real
production data rather than guessing.

## Step 2: Add the instrumentation

### Python (ddtrace)

**Import** (if not already present):
```python
from ddtrace import tracer
```

**Custom span as context manager** — this is the primary pattern:
```python
with tracer.trace("order.validate") as span:
    span.set_tag("order_id", order_id)
    span.set_tag("customer_id", customer_id)
    # ... business logic ...
    span.set_tag("validation.result", "pass")
```

Key points:
- The first argument to `tracer.trace()` is the **operation name**. Use a dotted format
  that reads as `domain.operation` (e.g., `inventory.check_stock`, `payment.process_gateway`).
  Do NOT pass a `service` argument — it inherits from the parent span automatically.
- `set_tag(key, value)` adds searchable metadata. Tag business identifiers (IDs, SKUs,
  statuses) and operation outcomes.
- The span automatically becomes a child of the currently active span — no manual parenting
  needed.
- If the code inside the `with` block raises an exception, the span automatically records
  the error.

**Decorator pattern** — for instrumenting an entire function:
```python
@tracer.wrap("inventory.reserve_stock")
def reserve_stock(sku, quantity):
    span = tracer.current_span()
    span.set_tag("sku", sku)
    span.set_tag("quantity", quantity)
    # ...
```

**Adding tags to business context you want searchable but don't need a new span for:**

The preferred approach is to add tags inside a `tracer.trace()` context manager you're
already creating for the surrounding business logic. If the user specifically asks to "just
add a tag" without a new span, wrap the relevant code block in a span anyway — this is more
reliable than trying to tag an auto-instrumented span that may or may not exist:

```python
# PREFERRED: wrap in a span so you control the span's existence
with tracer.trace("order.process") as span:
    span.set_tag("order_id", order_id)
    span.set_tag("customer_id", customer_id)
    # ... the code that processes the order ...
```

Avoid using `tracer.current_span()` to tag an auto-instrumented span — it returns `None`
if no span is active, and the `if span:` guard silently drops your tags. Auto-instrumented
spans exist for framework-level operations (e.g., FastAPI route handlers, Express middleware),
but relying on their presence is fragile. Creating an explicit span is always more reliable.

### Node.js (dd-trace)

**Import** (if not already present):
```javascript
const tracer = require('dd-trace');
```

**Custom span with async/await** — this is the primary pattern:
```javascript
const result = await tracer.trace('payment.process_gateway', async (span) => {
    span.setTag('order_id', orderId);
    span.setTag('amount', amount);
    // ... business logic ...
    span.setTag('gateway.status', 'success');
    return result;
});
```

Key points:
- `tracer.trace(name, callback)` creates a span that wraps the callback. The span is
  passed as the first argument to the callback.
- For async code, return the promise/value from the callback — the span closes when the
  promise resolves or rejects.
- Use `span.setTag(key, value)` to add searchable metadata.
- The span automatically parents to the active span in the current async context.
- If the callback throws or the promise rejects, the span records the error.

**Adding tags to business context you want searchable but don't need a new span for:**

Same principle as Python — prefer wrapping in an explicit span rather than hoping an
auto-instrumented span exists:

```javascript
// PREFERRED: wrap in a span so you control the span's existence
const result = await tracer.trace('order.process', async (span) => {
    span.setTag('order_id', orderId);
    span.setTag('customer_id', customerId);
    // ... the code that processes the order ...
    return result;
});
```

Avoid using `tracer.scope().active()` to tag auto-instrumented spans — it returns `null`
if no span is active, and the `if (span)` guard silently drops your tags. Creating an
explicit span is always more reliable and makes the instrumentation visible in traces.

## Step 3: Naming conventions

### Operation names
Use a dotted `domain.operation` format:
- `order.validate` — validating an order
- `inventory.check_stock` — checking stock for an item
- `inventory.reserve` — reserving inventory
- `payment.process_gateway` — calling the payment gateway
- `notification.send_email` — sending an email notification

The domain should be a noun describing the business area. The operation should be a verb
describing what's happening. Keep them short and scannable.

### Tag names
Use dotted lowercase with underscores for multi-word segments:
- `order_id`, `customer_id`, `transaction_id` — business identifiers
- `sku`, `quantity`, `amount` — request parameters
- `status`, `result` — outcomes
- `error.message` — error details (when not auto-captured)
- `items.count` — counts of things processed

Prefer specific tag names over generic ones. `reservation.status` is better than just
`status` because it's unambiguous when searching across services.

## Step 4: Verify

After adding instrumentation, suggest the user:
1. Restart the service to pick up changes
2. Send a few test requests
3. Check Datadog APM for the new spans

If the Datadog MCP server is available, use `search_datadog_spans` or `get_datadog_trace`
to verify the new spans appear correctly in traces.
