# The Practical Guide to AI-Powered Observability with Datadog

This is the companion repository for the e-book *The Practical Guide to AI-Powered Observability with Datadog*, and it holds the half of the book you're meant to use rather than read: the agent instructions, prompts, skills, and setup references from the appendices, as files you can drop into your own repos instead of retyping them from a PDF. The book walks a progression from asking Bits questions in the platform, to connecting your own coding agent through the Datadog MCP server, to packaging the workflows that keep repeating as skills, and everything here exists to help you run that progression on a real service with your team's context, permissions, and verification steps.

## What's here

Each appendix in the book maps to one place in this repo.

| Book | In this repo | Use it to |
|---|---|---|
| Appendix A: The Agent Guide | [`agent-guide/AGENTS.md`](agent-guide/AGENTS.md) | Give your coding agent the Datadog ground rules, workflows, and gotchas; copy it to your repo root and fill in the Project context section |
| Appendix B: Prompt Library | [`prompts/prompt-library.md`](prompts/prompt-library.md) | Borrow good prompts for Bits Chat and MCP-connected agents, and the patterns that make them work |
| Appendix C: The Skills | [`skills/`](skills/) | Install five Agent Skills for custom tracing, latency root cause, and live proof with Dynamic Instrumentation |
| Appendix D: MCP Toolset Reference | [`reference/mcp-toolsets.md`](reference/mcp-toolsets.md) | Map a task to the MCP toolset and tools it needs, plus permissions, fair-use limits, and audit |
| Appendix E: Harness Reference | [`reference/harnesses.md`](reference/harnesses.md) | Find where skills, instructions, permissions, and MCP config live in each of the 13 harnesses Datadog documents |

The skills are where most of the leverage is, so here's what each one does before you install anything.

| Skill | What it does | Changes anything? | Needs a browser? |
|---|---|---|---|
| [`dd-trace-instrumentation`](skills/dd-trace-instrumentation/SKILL.md) | Adds custom spans and business-context tags to Python and Node.js code, then checks the new spans arrive | Edits your code | No |
| [`dd-trace-rca`](skills/dd-trace-rca/SKILL.md) | Quantifies a slowdown, measures the un-instrumented gaps between spans, and names the code responsible | No, read-only | No |
| [`dd-dynamic-instrumentation`](skills/dd-dynamic-instrumentation/SKILL.md) | Proves a latency hypothesis on the running service with Dynamic Instrumentation probes, no redeploy | Creates probes | Yes |
| [`dd-hypothesis-verdict`](skills/dd-hypothesis-verdict/SKILL.md) | Reads probe telemetry back and rules the hypothesis confirmed, refuted, partial, or inconclusive | No, read-only | No |
| [`dd-latency-investigation`](skills/dd-latency-investigation/SKILL.md) | Runs the three skills above as one find, prove, and confirm loop and writes a single report | Creates probes | Yes |

## What you need

- A Datadog org on a site the MCP server supports (US1, US3, US5, EU, AP1, AP2, or UK1; GovCloud isn't supported), with a role that carries `mcp_read`, plus `mcp_write` for anything that creates resources. Both are in the Datadog Standard role; custom roles need them added.
- A coding agent that can connect to a remote MCP server. The [harness reference](reference/harnesses.md) covers the 13 that Datadog documents, and the files here work the same way in all of them.
- For the two skills that create Dynamic Instrumentation probes, DI and Remote Configuration enabled on the service, a tracer that supports the probe type you need (Python, Java, and .NET support all of them, while Node.js supports log probes only), the `debugger_write` permission, and a browser automation tool or browser MCP. Without a browser tool, the skill writes out the probe specs and a person creates them in the Datadog UI.

## Getting started

These steps are the book's porting checklist, and they're the same on every harness; the [harness reference](reference/harnesses.md) has the exact file names, paths, and permission syntax for yours.

1. **Connect the Datadog MCP server.** Use your harness's packaged Datadog setup if it has one, or the manual config from Datadog's [MCP server setup page](https://docs.datadoghq.com/mcp_server/setup/), which renders the right endpoint for your Datadog site. Only the `core` toolset loads by default, which is enough for the skills, but the agent guide's monitor and SLO workflow also uses `alerting`, and its RUM and Database Monitoring steps need `rum` and `dbm`; the [toolset reference](reference/mcp-toolsets.md) maps the rest.

2. **Install the skills.** The [`skills` CLI](https://github.com/vercel-labs/skills) detects the harnesses you have installed, asks which ones you want, and links the skills into each:

   ```bash
   npx skills add nobstech/ai-powered-observability-with-datadog
   ```

   If you'd rather copy the folders by hand, [`skills/README.md`](skills/README.md#install) shows how, along with a longer description of each skill.

3. **Add the agent guide.** Copy [`agent-guide/AGENTS.md`](agent-guide/AGENTS.md) to the root of the repo your agent works in (or merge it into the `AGENTS.md` you already have), and fill in the Project context section at the top with your service, environment, version source, Datadog site, and conventions, because every query the agent runs filters on those values. A couple of harnesses read a different file name or need a one-line import, which the harness reference covers.

4. **Gate the write tools.** Reads are safe to auto-approve and writes aren't, so at minimum set `create_datadog_monitor`, `upsert_datadog_dashboard`, and the notebook tools to ask before running; where your harness can't gate a single tool, take it off the endpoint with `omit_tools` instead.

5. **Verify the setup.** Ask your agent to run First Contact from the agent guide. `list_datadog_skills` should succeed, the agent should repeat back your service and environment, it should find the five skills, and a domain skill guide such as `datadog/traces` should load; if any of those fail, fix that before the agent touches anything else.

## A good first run

`dd-trace-rca` is read-only, which makes it the safest place to start on a real service. Ask your agent why an endpoint you already know is slow, something like "why is p99 on `POST /api/checkout` high for `checkout-api` in prod over the last two hours?", and it will quantify the latency, pull slow and fast traces, measure the gaps between spans where un-instrumented code is running, and name the function responsible with a trace link behind every claim. When you need that answer proven on the running service rather than inferred from traces, `dd-latency-investigation` runs the same analysis and then confirms it with Dynamic Instrumentation probes, which is a write action that needs several minutes of live traffic, so save it for the times the proof is worth that.

## Adapting it to your environment

Everything here is a starting point, and the skills get noticeably better once they carry what your team already knows: your span naming and required tags, the dashboard you check first, your latency budgets, and who gets told when a verdict comes back confirmed. The [adapting section of `skills/README.md`](skills/README.md#adapting-these-skills-to-your-org) walks through each of those. Treat the result like code, which means reviewing changes, versioning them with the repo they serve, and retiring the skills nobody uses.

The skills here are portable editions of the ones the book was written with. The phases, pitfall tables, and report formats are unchanged, while the plumbing is generic, so the browser step doesn't depend on any one browser tool and the end-to-end investigation writes its report to a file in its run directory.

## Keeping current

The MCP toolset reference reflects the server as of October 2026, and the harness reference was checked against each vendor's documentation in September 2026. Both of those surfaces change quickly, so when something here disagrees with [Datadog's MCP documentation](https://docs.datadoghq.com/mcp_server/) or a harness vendor's docs, trust theirs, and [open an issue](https://github.com/nobstech/ai-powered-observability-with-datadog/issues) so we can fix it here.

## Need help putting this into practice?

NoBS.tech works directly with engineering teams to implement and optimize Datadog, build practical AI workflows, and put the right guardrails in place to run them reliably. [Talk to an engineer](https://www.nobs.tech/contact?utm_source=github&utm_medium=referral&utm_campaign=2026-ai&utm_content=companion-repo).

## License

Released under the [MIT License](LICENSE), so you can copy and adapt anything here for your own repos as long as you keep the copyright notice.
