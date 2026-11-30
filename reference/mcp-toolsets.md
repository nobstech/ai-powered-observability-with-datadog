# MCP Toolset Reference

> Appendix D of *The Practical Guide to AI-Powered Observability with Datadog*. [Back to the repo overview](../README.md)

A cheat sheet mapping tasks to toolsets and tools. Not a full API reference — that's the [Datadog MCP Server Tools documentation](https://docs.datadoghq.com/mcp_server/tools/), which is the source of truth and will stay current as tools are added. This reference reflects the MCP Server toolset as of October 2026. Tool names, toolsets, availability, and preview status may change; use the Datadog MCP Server Tools documentation as the canonical source.

The more useful thing this page can teach you is **skill discovery** — how to find the right tool and the right workflow without memorizing a tool list.

---

## Skill Discovery (The Meta-Skill)

The MCP server ships ~70 skill guides. Before you reach for a specific tool, check if a skill guide exists for your domain:

```
→ list_datadog_skills: query="<your domain>" (e.g., "traces", "logs", "dashboards", "monitors")
→ load_datadog_skill: skill_name="<matching result>" (e.g., "datadog/traces")
```

A loaded skill guide tells you which tools to use, in what order, with what parameters, and what pitfalls to avoid. This is almost always better than reading tool descriptions and guessing.

For a comprehensive overview:
```
→ load_datadog_skill: skill_name="datadog/index"
```

---

## Task-to-Toolset Map

### "I want to investigate a problem"

| Task | Toolset | Key Tools |
|---|---|---|
| Why is this service slow? | `core` | `aggregate_spans`, `search_datadog_spans`, `get_datadog_trace` |
| What errors are happening? | `core` + `error-tracking` | `search_datadog_logs`, `analyze_datadog_logs`, `search_datadog_error_tracking_issues` |
| What changed recently? | `core` + `apm` (preview) | `search_datadog_events`, `get_change_stories`, `semantic_search_change_stories` |
| Is this a network issue? | `networks` | `analyze_cloud_network_monitoring` |
| What's the database doing? | `dbm` | `find_datadog_database_instances`, `get_datadog_database_query_performance`, `get_datadog_database_explain_plans` |
| What are users experiencing? | `core` + `rum` | `search_datadog_rum_events`, `aggregate_rum_events`, `get_rum_view_waterfall` |
| Deep trace analysis with Watchdog | `apm` (preview) | `apm_search_spans`, `apm_latency_bottleneck_summary`, `apm_search_watchdog_stories` |

### "I want to check on service health"

| Task | Toolset | Key Tools |
|---|---|---|
| What services exist? | `core` | `search_datadog_services`, `search_datadog_service_dependencies` |
| What's the monitoring coverage? | `alerting` | `get_monitor_coverage`, `search_datadog_monitors` |
| Are there active incidents? | `core` | `search_datadog_incidents`, `get_datadog_incident` |
| What are the current SLOs? | `alerting` | `search_datadog_slos` |
| What hosts are unhealthy? | `core` | `search_datadog_hosts` |
| What's the Kubernetes state? | `kubernetes` | `search_datadog_k8s_resources`, `analyse_datadog_k8s_rollout` |

### "I want to create or modify resources"

| Task | Toolset | Key Tools |
|---|---|---|
| Build a dashboard | `core` or `dashboards` | `get_widget_reference`, `upsert_datadog_dashboard`, `validate_dashboard_widget` |
| Create a monitor | `alerting` | `get_monitor_templates`, `validate_datadog_monitor`, `create_datadog_monitor`, `recommend_monitor_threshold` |
| Write an investigation notebook | `core` | `create_datadog_notebook`, `edit_datadog_notebook` |
| Delete a dashboard | `dashboards` | `delete_datadog_dashboard` |
| Manage workflows | `workflows` | `list_datadog_workflows`, `create_datadog_workflow`, `execute_datadog_workflow` |
| Manage synthetic tests | `synthetics` | `get_synthetics_tests`, `edit_synthetics_tests`, `run_synthetics_tests` |

### "I want to query data"

| Task | Toolset | Key Tools |
|---|---|---|
| Search logs | `core` | `search_datadog_logs`, `analyze_datadog_logs` |
| Query metrics | `core` | `get_datadog_metric`, `get_datadog_metric_context`, `search_datadog_metrics` |
| Search traces/spans | `core` | `search_datadog_spans`, `get_datadog_trace` |
| Run SQL against Datadog data | `ddsql` | `ddsql_run_query`, `ddsql_schema_search_tables` |
| Search RUM events | `core` + `rum` | `search_datadog_rum_events`, `aggregate_rum_events` |
| Search security signals | `security` | `search_datadog_security_signals`, `search_datadog_security_findings` |
| Search CI/CD events | `software-delivery` | `search_datadog_ci_pipeline_events`, `search_datadog_test_events` |

### "I want to audit or govern"

| Task | Toolset | Key Tools |
|---|---|---|
| Who changed what? | `audit-trail` | `search_audit_events`, `build_audit_trail_query` |
| What did the MCP do? | `audit-trail` | `search_audit_events` (filter: event name "MCP Server") |
| What are the cost recommendations? | `cost` | `cost_recommendations` |
| Feature flag state | `feature-flags` | `list_datadog_feature_flags`, `get_datadog_feature_flag` |

### "I want to set something up"

| Task | Toolset | Key Tools |
|---|---|---|
| Guided Kubernetes setup | `onboarding` | `kubernetes_onboarding` |
| Guided RUM setup | `onboarding` | `browser_onboarding` |
| Guided LLM Observability setup | `onboarding` | `llm_observability_onboarding` |
| Guided serverless setup | `onboarding` | `serverless_onboarding` |
| Source map upload | `onboarding` | `source_map_uploads` |

---

## Toolset Quick Reference

| Toolset | Default? | What It Covers |
|---|---|---|
| `core` | Yes | Logs, metrics, traces, dashboards, monitors, incidents, hosts, services, events, notebooks |
| `alerting` | No | Monitor validation/creation/templates, coverage analysis, SLOs |
| `dashboards` | No | Dashboard CRUD, widget schema reference, widget validation |
| `dbm` | No | Database Monitoring — instances, query performance, explain plans, health signals |
| `ddsql` | No | SQL queries against infrastructure, logs, metrics, RUM, spans |
| `error-tracking` | No | Error Tracking issue search, analysis, updates |
| `kubernetes` | No | K8s resource search, description, manifests, rollout analysis |
| `llmobs` | No | Agent Observability — span search, experiments |
| `networks` | No | Cloud Network Monitoring, Network Device Monitoring |
| `profiling` | No | Continuous Profiler exploration and analysis |
| `rum` | No | Real User Monitoring — events, aggregation, operations, retention |
| `security` | No | Security signals, findings, code scanning |
| `software-delivery` | No | CI Visibility, Test Optimization |
| `synthetics` | No | Synthetic test management and execution |
| `widgets` | No | Widget visualization, validation, type conversion |
| `workflows` | No | Workflow Automation — list, inspect, execute, configure |
| `cost` | No | Cloud Cost Management recommendations |
| `audit-trail` | No | Audit Trail event search and query building |
| `data-observability` | No | Data catalog, lineage, quality monitoring |
| `onboarding` | No | Guided setup for various products |
| `feature-flags` | No | Feature flag management |
| `reference-tables` | No | Reference Table management |
| `notebooks` | No | Extended notebook tools beyond `core` |
| `product-analytics` | No | Product Analytics queries |
| `forms` | No | Form creation, management, response reading |
| `experiments` | No | Experiment creation, diagnostics, results |
| `session-replay` | No | Session Replay search and AI session summaries |
| `apm` | Preview | Deep APM analysis, Watchdog, change tracking |
| `cases` | Preview | Case Management |
| `code-exec` | Preview | TypeScript sandbox with Datadog API access |
| `remote-actions` | Preview | On-host diagnostics via the Datadog Agent |

---

## Toolset and Tool Scoping

**`toolsets`** controls which tool groups load. Append as a query parameter on the endpoint URL:

```
<YOUR_ENDPOINT>?toolsets=core,apm,alerting
```

Without `toolsets`, only `core` loads. `toolsets=all` enables every GA toolset. Preview toolsets must be requested by name (they are not included in `all`), and so should `experiments`, `forms`, and `session-replay`, which appear in the tools reference but not on the setup page's toolset list. `toolsets=all` works best with harnesses that load tool schemas on demand (the [harness reference](harnesses.md) notes which); harnesses that load every schema up front may hit context or tool-count limits.

**`omit_tools`** removes specific tools from whatever toolsets you've enabled:

```
<YOUR_ENDPOINT>?toolsets=all&omit_tools=create_datadog_notebook,edit_datadog_notebook
```

Use `omit_tools` for per-tool write control on harnesses that can't gate individual MCP tools in their own permission system (the [harness reference](harnesses.md)'s permission rows say which).

---

## Permissions

Two MCP-specific permissions are required beyond your existing Datadog RBAC:

| Permission | Required for | Default |
|---|---|---|
| `mcp_read` | Any tool that reads data | Included in the Datadog Standard Role |
| `mcp_write` | Any tool that creates or modifies resources | Included in the Datadog Standard Role |

If your org uses custom roles, add these explicitly in Organization Settings → Roles. All other Datadog permissions (log read, monitors write, etc.) apply identically through the MCP — there is no separate access model.

---

## Fair-Use Limits

| Limit | Default | Adjustable? |
|---|---|---|
| Burst rate | 50 requests per 10 seconds | Yes — contact Datadog support |
| Monthly tool calls | 100,000 | Yes — contact Datadog support |

For interactive use (engineers working with their agents), you'll rarely approach these. For automated pipelines making thousands of calls, plan ahead. Aggregate before you enumerate: one `aggregate_spans` call beats fifty `get_datadog_trace` calls.

---

## Audit and Usage Metrics

Every MCP tool call lands in Datadog's Audit Trail with the event name **`MCP Server`**, including the tool name, arguments, user identity, and MCP client used.

Two metrics are emitted:

| Metric | Type | Tags |
|---|---|---|
| `datadog.mcp.session.starts` | Count | `user_id`, `user_email`, `client` |
| `datadog.mcp.tool.usage` | Distribution | `user_id`, `user_email`, `client`, `tool_name` |

**Audit dashboard starter.** A useful dashboard to track MCP activity:

- Tool call volume by user and client (who's using it and from where)
- Write tool invocations specifically (what's being changed)
- Error rates by tool (permission denials are expected; bugs are not)
- Usage against fair-use limits (the burst and monthly numbers above)

Between Audit Trail, MCP metrics, and Agent Console, you have full visibility into the loop — what the agent queried, what it changed, and what it produced in code.

---

## Common Gotchas

| Gotcha | What Happens | Fix |
|---|---|---|
| `duration` without `@` in aggregation computes | Percentiles silently dropped; you get counts only | Use `@duration` |
| Duration filter in milliseconds | Empty or nonsensical results | Span query durations are **nanoseconds** (1s = 1,000,000,000) |
| `toolsets` not specified | Only `core` toolset available | Add `?toolsets=all` or specific toolsets to the endpoint URL |
| Large trace responses | Context window consumed, incomplete data | Use `max_tokens` parameter; start with `only_service_entry_spans=true` for large traces |
| Searching for dynamic instrumentation spans | No results | Dynamic spans are internal/unindexed — use `get_datadog_trace` on a specific trace |
| `search_datadog_hosts` syntax | Unexpected results | This tool takes SQL (DDSQL), not query syntax |
