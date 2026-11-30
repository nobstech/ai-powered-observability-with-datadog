# The Skills

> Appendix C of *The Practical Guide to AI-Powered Observability with Datadog*. [Back to the repo overview](../README.md)

This folder holds the five working skills referenced throughout the book. Each skill is a folder with a `SKILL.md` in the Agent Skills format, which every harness in the [harness reference](../reference/harnesses.md) reads. The frontmatter stays within the spec's fields, so the files port without edits; what you adapt per harness is where the folder lives (Chapter 5, Portability).

These are the portable editions of the skills the book was written with. The phases, pitfall tables, and report formats are the same, and only the plumbing is generic: the browser step doesn't name a specific browser tool, sub-skills are invoked however your harness invokes skills, and the end-to-end investigation writes its report to a file rather than publishing it anywhere.

## Install

The quickest route is the open-source [`skills` CLI](https://github.com/vercel-labs/skills), which detects the harnesses you have installed, asks which ones you want, and links the skills into each one's skill directory:

```bash
# See what's in this repo without installing anything
npx skills add nobstech/ai-powered-observability-with-datadog --list

# Pick skills and harnesses interactively
npx skills add nobstech/ai-powered-observability-with-datadog

# Install a single skill
npx skills add nobstech/ai-powered-observability-with-datadog --skill dd-trace-rca
```

To install by hand, copy the folders you want into your harness's project skill directory. `.agents/skills/` covers most harnesses, and the few that read only their own directory need a symlink or a copy; the [harness reference](../reference/harnesses.md) lists every path.

```bash
git clone https://github.com/nobstech/ai-powered-observability-with-datadog.git /tmp/ai-obs
mkdir -p .agents/skills
cp -R /tmp/ai-obs/skills/dd-* .agents/skills/
```

Every skill assumes the Datadog MCP server is connected. `dd-dynamic-instrumentation` and `dd-latency-investigation` also need a browser automation tool or browser MCP, because Dynamic Instrumentation probes can only be created in the Datadog UI; without one, the skill writes out the probe specs and a person creates them by hand.

---

## dd-trace-instrumentation

**Purpose:** Add custom Datadog trace spans and tags to Python and Node.js application code.

**When it triggers:** The user asks to add tracing, instrument code with spans, enrich traces with business context, add span tags, or improve trace visibility.

**What it does:**
1. Reads the target code to understand current tracing setup
2. Optionally queries existing traces via MCP to identify coverage gaps
3. Adds custom spans using `tracer.trace()` (Python) or `tracer.trace()` (Node.js) as context managers
4. Applies naming conventions: `domain.operation` for span names, dotted lowercase for tag names
5. Tags spans with business context (order IDs, customer IDs, operation outcomes)
6. Suggests verification: restart, send traffic, check traces via MCP

**Key judgment calls:**
- Instrument business logic blocks, loops over items, external calls lacking context, branching paths
- Don't instrument trivial getters, simple assignments, microsecond operations
- Prefer wrapping in explicit spans over tagging auto-instrumented spans (which may not exist)
- Never pass a `service` argument to `tracer.trace()` — it inherits from the parent

**In the book:** Chapter 4 (The Loop: Act, Verify, Adjust)

---

## dd-trace-rca

**Purpose:** Trace-driven latency root-cause analysis. Finds where time goes in a slow request and maps it to code.

**When it triggers:** The user asks why a service is slow, where latency spiked, where time is going in a trace, or which code is responsible for a slowdown.

**What it does:**
1. **Quantify:** `aggregate_spans` for p50/p95/p99/max — establishes what "slow" means and whether it's systemic or conditional
2. **Exemplars:** `search_datadog_spans` for slow AND fast trace IDs — the fast trace is the control
3. **Gap analysis:** `get_datadog_trace` on each, then compute self-time per span as `parent_duration − union(child_intervals)`. The uncovered windows are where un-instrumented code runs
4. **Diff:** Compare slow vs. fast exemplar — which window grew?
5. **Code mapping:** Find the bracketing spans' call sites in the codebase, read the code between them, identify the mechanism that matches the measurements
6. **Report:** Verdict, latency profile, trace evidence, code identification, suggested confirmation

**Key pitfalls:**
- `@duration` (with @) in aggregation computes — plain `duration` is silently dropped
- Duration filters are nanoseconds (2s = 2,000,000,000)
- Use interval union for self-time, not sum (concurrent children overlap)
- Verify gaps across 2-3 slow traces, not just one (avoid chasing GC pauses)
- Trace timestamps from `get_datadog_trace` are truncated to seconds; use `search_datadog_spans` with `trace_id:` for millisecond precision

**Constraints:** Read-only. Identifies code, never modifies it.

**In the book:** Chapter 4 (Break It on Purpose)

---

## dd-dynamic-instrumentation

**Purpose:** Prove a latency hypothesis on a running service using Dynamic Instrumentation probes — no code change, no redeploy.

**When it triggers:** The user has a hypothesis about which function is slow and wants to confirm it live, or wants to instrument running code without deploying.

**What it does:**
1. **Intake:** Extract the testable hypothesis (WHERE the time is, WHY it's slow, the predicted result)
2. **Pre-flight:** Verify the service is receiving traffic, DI is enabled, Remote Config is on, language supports the probe type
3. **Plan:** Translate the hypothesis into probe specs — typically a Span probe (proves WHERE) and a Span Tag probe (proves WHY)
4. **Create:** Build probes through the Datadog UI with a browser automation tool (DI is browser-only; any browser automation tool or browser MCP works, or a person creates the probes from the written spec)
5. **Verify:** Read back the telemetry via MCP — the new span's duration vs. the gap, p95-per-bucket for the tag
6. **Report:** Verdict with numbers and trace links, probes created, teardown offer

**Key pitfalls:**
- `@duration` in probe expressions = milliseconds; in span queries = nanoseconds
- Node.js supports log probes only (no span/span_tag)
- Probes need post-activation traffic — verify the service is busy before creating probes
- Dynamic spans may be unindexed — use `get_datadog_trace` rather than span search

**Constraints:** This skill writes (creates probes). Requires a browser automation tool for the Datadog UI. Semi-interactive — may need user to log into Datadog.

**In the book:** Chapter 4 (Break It on Purpose)

---

## dd-hypothesis-verdict

**Purpose:** Read back Dynamic Instrumentation telemetry and rule a hypothesis CONFIRMED, REFUTED, or PARTIAL.

**When it triggers:** Probes have been created and enough post-activation traffic has accumulated. The user asks whether the probe confirmed the hypothesis.

**What it does:**
1. **Intake:** Read the hypothesis and its falsifiable prediction, plus the probe list
2. **Read back:** Query fresh telemetry per probe type (traces for span probes, aggregate_spans for tag probes, logs for snapshot probes)
3. **Adjudicate:** Compare observed vs. predicted — confirmed if both WHERE and WHY hold, partial if one holds, refuted if WHERE fails, inconclusive if no post-activation data
4. **Report:** Verdict with evidence table, hypothesis check, and next step (fix if confirmed, re-aim if refuted)

**Key distinction:** "Refuted" means the data contradicts the hypothesis. "Inconclusive" means there's no data — a traffic or timing problem, not an answer. Never report refuted when you actually have no data.

**Constraints:** Read-only on telemetry. Never creates or edits probes.

**In the book:** Chapter 4 (Break It on Purpose)

---

## dd-latency-investigation

**Purpose:** The full closed-loop pipeline — find the slowdown, prove it live, confirm the root cause. Orchestrates dd-trace-rca → dd-dynamic-instrumentation → wait → dd-hypothesis-verdict.

**When it triggers:** The user wants a slowdown not just explained but proven on a running service.

**What it does:**
1. **Find (dd-trace-rca):** Identify the gap, the suspect function, and the falsifiable prediction
2. **Prove (dd-dynamic-instrumentation):** Create probes on the suspect function via the browser
3. **Wait:** Poll for post-activation telemetry (60s intervals, up to 8-10 min ceiling)
4. **Confirm (dd-hypothesis-verdict):** Read back the telemetry and adjudicate
5. **Report:** Consolidated narrative linking all three stages

**What makes this different from running the sub-skills separately:** The orchestrator carries the hypothesis cleanly between stages, manages a run directory for persistence across the multi-minute wait, and delivers a single consolidated result. It also handles the failure modes — what to do when RCA finds no gap, when probes won't activate, when the verdict is inconclusive.

**Constraints:** Creates real probes (write action). Requires a browser automation tool. Takes several minutes end to end. Semi-interactive.

**In the book:** Chapter 4 (Break It on Purpose)

---

## Adapting These Skills to Your Org

These skills are starting points. To adapt them:

1. **Add your conventions.** The instrumentation skill uses generic `domain.operation` naming. Add your team's specific naming patterns, required tags, and prohibited practices.

2. **Add your context.** The investigation skill starts with `aggregate_spans`. If your team has a standard starting dashboard for each service, add "check the service health dashboard first" to the workflow.

3. **Add your thresholds.** The skills use relative judgment ("meaningful fraction of the request"). If your team has specific latency budgets or error rate thresholds, encode them.

4. **Add your escalation paths.** The investigation skill produces a report. Your version should also say who to notify, what Slack channel to post in, and when to page the on-call.

5. **Remove what doesn't apply.** If your team doesn't use Dynamic Instrumentation, don't include the dd-dynamic-instrumentation skill. If you're not on Python or Node.js, adapt the instrumentation patterns.

The skill content is the value — the specific sequence, the pitfall avoidance, the verification steps. The packaging is what you adapt.
