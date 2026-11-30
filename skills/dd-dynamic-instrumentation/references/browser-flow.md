# Driving probe creation with browser automation

Probe creation is UI-only, and this multi-step form is the single flakiest part
of the whole workflow — the telemetry almost never fails, the browser
automation does. The DI UI's exact control labels, field order, and status
chips are **not documented and change over time**, so this reference teaches a
*discovery-based* interaction: read the live DOM, act on what's actually there,
verify each step landed, and stop early rather than thrash. Do not hardcode
pixel coordinates or assume a field's label.

## The tools you need

Any browser automation tool or browser MCP server works, as long as it can open
a tab, navigate, read the page (DOM, accessibility tree, or page text), fill
form fields, click discovered elements, and take a screenshot. If your harness
loads tools on demand, load all of those up front in one step rather than one at
a time. If no browser tool is available, skip this file: hand the user the
written probe specs and let them create the probes by hand.

## Session start

1. Check which tabs or browser sessions are already open **first**. Never reuse
   a tab handle from a previous session.
2. Open a **new** tab for this work unless the user explicitly points you at an
   existing Datadog tab.
3. Derive the base URL from `DD_SITE` — don't assume US1:
   - `datadoghq.com` → `https://app.datadoghq.com`
   - `datadoghq.eu` → `https://app.datadoghq.eu`
   - `us3.datadoghq.com` / `us5.datadoghq.com` / `ap1.datadoghq.com` → the
     matching `app.<site>` host.
   Dynamic Instrumentation is **not** available on GovCloud.
4. Navigate to `<base>/dynamic-instrumentation` (list) or
   `<base>/dynamic-instrumentation/setup`. Menu path if you must click:
   **APM → Application Instrumentation → Dynamic Instrumentation**.
5. **Check login.** If the page shows a Datadog login screen, stop and ask the
   user to log in themselves in their own browser — do not
   attempt to enter credentials. Probes are created as the logged-in user, who
   needs `debugger_write` (or `debugger_write_preprod`); if creation controls
   are greyed out, that permission is the likely cause (see `prerequisites.md`).

## The core interaction loop (use for every field)

The DOM is discovered, not assumed. For each step:

1. Read the page (DOM, accessibility tree, or page text, or search it for a
   control) to see the current controls and their real labels/state. Take a
   screenshot when layout matters.
2. Act with the narrowest action that fits: a form-fill action for text/select
   fields, a click on a discovered element otherwise.
3. **Verify it landed** — re-read the field or screenshot. A value that didn't
   "take" is the most common failure; catch it here, not three steps later.
4. If the same control fails to respond after **2–3 attempts**, stop and ask
   the user how to proceed (or hand them the written probe spec to finish by
   hand). Do not keep retrying the same action or wander the nav tree — that's
   the rabbit hole this whole skill is trying to avoid.

**Never trigger a native dialog** (`alert`/`confirm`/`prompt`) — it can freeze
browser automation. Deletion confirmations are the usual culprit; see teardown
below.

## Creating a probe — the create-probe panel

Click **Create Probe** (top-right; sometimes "Add Instrumentation"). A side
panel/form opens. Fill it in this order, verifying each:

1. **Scope** — select **service**, **runtime/language**, **environment (env)**,
   and **version** if not prefilled. These come from Unified Service Tagging;
   the probe deploys to every running instance matching env + version.
2. **Location** — set **either** a class + method **or** a source file + line:
   - With Symbol DB / autocomplete (Python/.NET): type the **function/method
     name**, pick it from the suggestions, and the source renders inline so you
     confirm the exact definition. Expression fields also autocomplete
     available variables — lean on this to use correct variable names.
   - Without it: enter class/method or `file:line` manually. Source Code
     Integration still shows the file inline. Line numbers are **version-bound**
     — if they resolve wrong, suspect `DD_VERSION`, not your typing.
3. **Probe type** — choose **Span**, **Span Tag**, **Log**, or **Metric**.
4. **Type-specific fields** (see next section).
5. **Condition** (Log & Span Tag) — optional boolean; when false the probe does
   nothing and costs ~nothing.
6. **Name** — give an identifying name so you can find it in the list and in
   teardown (e.g. `di-pricing-span`, `di-pricing-rulecount`).
7. **Create/Save.** The probe activates immediately via Remote Config — no
   restart. But activation *reaching the running instance* takes seconds to ~a
   minute. Confirm the probe shows an active/received state in the list before
   you rely on it; re-read the list rather than assuming.

### Fields per probe type

- **Span** — scope + location only. No expression; the proof is the span's
  duration. Nothing else to fill.
- **Span Tag** — **tag name** + **value expression** (any type, e.g.
  `len(discount_rules)`); optional **condition**; a control to **add more tags**;
  target = **active span** (default) or **service entry span**. If a `len(...)`
  value expression is rejected, fall back to a Log probe capturing the argument.
- **Log** — **message template** with `{expr}` slots (e.g.
  `rules={len(discount_rules)} subtotal={subtotal}`); a **capture params & local
  variables** toggle (needs `debugger_capture_variables`; throttles the probe to
  ~1 hit/sec — a sampler, so pair with a tight condition); optional **condition**.
- **Metric** — **metric name** (auto-prefixed
  `dynamic.instrumentation.metric.probe.`), **type** (count / gauge /
  histogram), and a numeric **value expression**.

## One probe per instruction

Create a single probe, confirm it's active, and — if verifying via MCP — read
its telemetry back **before** creating the next. The RCA sequence is usually
Span first (prove WHERE), then Span Tag (prove WHY); doing them one at a time
keeps failures isolated and the narrative clean.

## Keep traffic flowing

A probe only produces telemetry when the instrumented code runs *after* it
activates. For a demo or test stack, make sure its load generator is running;
for a real service, ensure live traffic or trigger the endpoint yourself, and
only look for results in the window **after** activation.

## Optional: record the session

For a demo or a shareable walkthrough, record the interaction if your browser
tool supports it. Capture a few frames before and after each action for smooth
playback, and name the file for the beat (e.g. `di-span-probe.gif`).

## Teardown (offer, don't auto-delete)

Probes persist and reactivate on restart, so they need explicit cleanup — but
deleting is destructive and outward-facing, so **report what you created and
offer to remove it** rather than deleting unprompted (unless the user asked for
auto-teardown). When removing:

1. Go to the **Dynamic Instrumentation → Probes** list.
2. Find each probe by the name you gave it; open its row/detail.
3. Use the per-row **disable** toggle or **delete** action. Deletion may raise a
   confirm dialog — prefer **disable** (safe, reversible) to avoid dialogs, or
   warn the user before clicking delete since a native dialog can freeze
   browser automation.
