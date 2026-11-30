# Prerequisites, permissions, and constraints

Read this before probing a service for the first time, when adapting the skill
to a new language, or when a probe fails to install.

## Language & runtime support (minimum tracer versions)

| Language | Min tracer | Probe types supported | Notes |
|---|---|---|---|
| **Python** | `ddtrace` 2.2.0+ | all four | Start via `ddtrace-run` or `import ddtrace.auto`. |
| **Java** | `dd-java-agent` 1.34.0+ (JDK 8+) | all four | On JDK ≤18, classes compiled with `-parameters` (Spring 6+/Boot 3+, Scala) may fail with "Method Parameters detected". No Kotlin coroutines. |
| **.NET** | 2.54.0+ | all four | |
| **Node.js** | `dd-trace-js` 5.48.0+ | **logs only** (file/line + capture) | No metrics/spans/span tags, no method-level logs. Publish source maps for transpiled code (TS/Babel/Webpack). |
| **Ruby** | `datadog` 2.9.0+ (MRI 2.6+) | logs only, partial | Rack apps only. No local-var capture on method probes. `@`-prefixed reference vars collide with Ruby. |
| **PHP** | `dd-trace-php` 1.5.0+ | method-level only | No file/line probes. |
| **Go** | v1 1.74.6+ / v2 2.2.3+ (kernel 5.17+, Agent 7.73.0+) | limited preview | Request access. |

**Consequence for probe planning:** on Node/Ruby/PHP you often can't do the
Span → Span Tag sequence — fall back to a conditional **Log** probe with
capture to prove the hypothesis.

## Agent & platform requirements

- Datadog **Agent 7.49.0+** (7.73.0+ for Go).
- **Remote Configuration enabled** — the channel probes ride on. Org-level RC
  toggle (*Organization Settings → Remote Configuration*) **and** Agent RC
  support. Without it, probes never reach the running app.
- **APM enabled**, Agent listening on **8126/TCP**.
- **Not available** on GovCloud sites (`app.ddog-gov.com`, `us2.ddog-gov.com`),
  Azure App Services, or serverless.

## Service environment variables

```
DD_DYNAMIC_INSTRUMENTATION_ENABLED=true
DD_APM_ENABLED=true          # if not already
DD_SERVICE=<service>
DD_ENV=<env>
DD_VERSION=<version>
DD_REMOTE_CONFIGURATION_ENABLED=true
# Recommended so the UI can render source inline and map lines exactly:
DD_SYMBOL_DATABASE_UPLOAD_ENABLED=true   # Symbol DB / autocomplete (Python/.NET)
DD_GIT_REPOSITORY_URL=... / DD_GIT_COMMIT_SHA=...   # Source Code Integration
```

## RBAC — the user's Datadog login needs the right permissions

Probe creation happens as the logged-in browser user, so their account must have:

- `debugger_read` — view probes.
- `debugger_write` (prod) **or** `debugger_write_preprod` (pre-prod) — create/
  edit probes. If probe creation is silently disabled in the UI, this is the
  first thing to suspect.
- `debugger_capture_variables` — required to capture params/locals (Log probe
  capture, not just templates).

## Why `version` matters (the biggest footgun)

Probes are scoped to `service` + `env` + `version` and only run on instances
matching those tags. A probe attaches to a `file:line` (or method) **as it
existed in a specific build**. If `DD_VERSION` is wrong, stale, or missing, a
probe can resolve to the wrong lines or fail to install. Source Code
Integration (git SHA embedded in the deploy) lets Datadog tie the location back
to the exact revision and render it correctly. If line-based probes land in the
wrong place, verify `DD_VERSION` and the deployed revision **before** blaming
the expression.

Optimized/inlined code can also defeat placement — the Java `-parameters` case
above is one example; DI doesn't guarantee probes inside inlined methods.

## PII redaction (values are scrubbed in your infra before upload)

- **Identifier-based (default on):** sensitive names (`password`, `accessToken`,
  …) auto-redacted everywhere they appear.
  - `DD_DYNAMIC_INSTRUMENTATION_REDACTED_IDENTIFIERS` — add identifiers.
  - `DD_DYNAMIC_INSTRUMENTATION_REDACTION_EXCLUDED_IDENTIFIERS` — remove defaults.
- **Type-based:** `DD_DYNAMIC_INSTRUMENTATION_REDACTED_TYPES` — blocks probes
  inside sensitive classes and blocks uploading those types (not in Node.js).
- **Pattern-based (Sensitive Data Scanner):** regex scrubbing after upload;
  filter rules on `source:dd_debugger`.

The expression language can't call methods, which caps accidental exposure.
Still: prefer capturing counts/sizes/flags over raw payloads.

## Cleanup

There's no auto-expiry. Probes persist (and, being delivered by Remote Config,
reactivate on restart if left enabled). Disable or delete them from the DI UI
once the investigation is done. See the teardown section of `browser-flow.md`.
