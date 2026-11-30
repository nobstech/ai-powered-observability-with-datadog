# Harness Reference

> Appendix E of *The Practical Guide to AI-Powered Observability with Datadog*. [Back to the repo overview](../README.md)

Chapter 5's Portability section says the skills and setup patterns in this book port to every harness Datadog documents. This page is the per-harness detail: where skills live, which instruction file gets read, how memory works, how permissions gate MCP tools, where the MCP config goes, how a team distributes a bundle, and whether a packaged Datadog setup exists (and who ships it). Use it when you're adapting the book's work to a harness other than the one it was written in.

Two caveats. First, this is a snapshot as of September 2026, verified against each vendor's documentation at that time. Harness vendors ship weekly; if a path or setting here doesn't match what you see, trust the vendor's docs. Second, the MCP endpoint URL varies by Datadog site and is deliberately omitted — the [MCP server setup page](https://docs.datadoghq.com/mcp_server/setup/) renders the right one for your site and is the canonical source for every config snippet below. For a client that isn't here, that page's "Other" tab gives a generic `mcpServers` HTTP block, and the local `datadog_mcp_cli` binary (stdio transport) covers Cline and any client whose remote auth is unreliable.

A note on the two payloads this book gives you. The **[skills](../skills/)** (Appendix C) are `SKILL.md` folders in the Agent Skills format; every harness below reads that format, so the files themselves don't change. The **[agent guide](../agent-guide/AGENTS.md)** (Appendix A) is prose that goes in your project instruction file; the file's *name* changes per harness, its content doesn't.

---

## Connecting the MCP Server

The Datadog MCP server is a remote HTTP service. The endpoint URL varies by Datadog site — US1, US3, US5, EU, AP1, AP2, and UK1 each have their own. GovCloud sites are not supported. The [MCP server setup page](https://docs.datadoghq.com/mcp_server/setup/) renders the correct URL for your org and is the canonical source.

### The Packaged Path (Recommended)

For most harnesses there is a first-party package: a plugin in the harness's marketplace, an entry in its catalog, or a configuration assistant in Datadog's IDE extension. Each is a one-step install followed by a guided setup command (`/ddsetup` or the harness's equivalent) that picks your Datadog site, completes OAuth, and lets you choose toolsets. The plugins auto-update, and a few bundle Datadog-authored skills alongside the MCP tools. The per-harness cards below note which have a packaged path.

### The Manual Path

If a plugin isn't available for your client, point any MCP-compatible client at the endpoint directly. The configuration is a JSON block in your client's settings:

```json
{
  "mcpServers": {
    "datadog": {
      "type": "http",
      "url": "<YOUR_DATADOG_MCP_ENDPOINT>"
    }
  }
}
```

The exact key names vary by harness — see the MCP config line in each card below.

### Authentication Options

| Method | Use case | Details |
|---|---|---|
| **OAuth 2.0** | Interactive use (engineer at their desk) | Short-lived, scoped to the user, handled by the client. The recommended path. |
| **Personal Access Token (PAT)** | Individual automation, CI where the identity should trace back to a person | Pass as a Bearer token in the `Authorization` header. No API key needed. |
| **Service Access Token (SAT)** | Service accounts for shared automation | Same as PAT but tied to a service account rather than a person. |
| **API + Application Key** | Headless environments, legacy integrations | Pass as `DD_API_KEY` and `DD_APPLICATION_KEY` headers. Use scoped keys from a service account with only the permissions you need. |

For environments where remote auth is unreliable (Cline, some containerized setups), Datadog provides a local binary — **`datadog_mcp_cli`** — that handles authentication locally and connects via stdio transport.

**Principle:** OAuth for people, scoped tokens for automation, and separate read-only from write-capable service accounts so a compromised read key can't write (the [MCP toolset reference](mcp-toolsets.md#permissions) covers the `mcp_read`/`mcp_write` permission split).

---

## Claude Code (Anthropic)

- **Skills:** Agent Skills standard plus Claude-specific frontmatter. Project `.claude/skills/<name>/SKILL.md` (nested directories work), user `~/.claude/skills/`, plugin `skills/`. Triggered by description match or `/skill-name`; `disable-model-invocation: true` makes a skill manual-only. Does *not* read `.agents/skills/` — symlink or copy.
- **Instructions:** `CLAUDE.md`, loaded managed → `~/.claude/CLAUDE.md` → `./CLAUDE.md` → `CLAUDE.local.md`, plus `.claude/rules/*.md` with optional `paths:` scoping. Does not read `AGENTS.md`; add an `@AGENTS.md` import line to `CLAUDE.md` or symlink.
- **Memory:** Auto memory in `~/.claude/projects/<project>/memory/`, per git repo, machine-local. The first 200 lines of `MEMORY.md` load each session.
- **Permissions:** Modes `default`, `acceptEdits`, `plan`, `auto` (classifier-reviewed), `dontAsk`, `bypassPermissions`. Rules in `settings.json` under `permissions.allow/ask/deny`; MCP patterns are `mcp__datadog__create_datadog_monitor` or `mcp__datadog__*`. Optional OS sandbox. Tool schemas load on demand (tool search), so `toolsets=all` is affordable here.
- **MCP config:** `claude mcp add --transport http datadog <endpoint>`. Project scope is `.mcp.json` (`mcpServers` key); user scope is `~/.claude.json`.
- **Distribution:** Plugins (`.claude-plugin/plugin.json` bundling `skills/`, `agents/`, `hooks/`, `.mcp.json`) from marketplaces. Pin for a team with `extraKnownMarketplaces` and `enabledPlugins` in `.claude/settings.json`, or managed settings.
- **Packaged setup:** `/plugin install datadog@claude-plugins-official`, then `/ddsetup` (or any Datadog prompt) to pick a site and complete OAuth; `/ddconfig`, `/ddtoolsets`, `/ddviz` afterward, and `/reload-plugins` plus a re-auth after any config change. For key auth instead of OAuth, set the MCP domain and API/application keys as environment variables before launch. Also `pup skills install claude`.
- **Porting notes:** The book's skills were built here. Nothing to port.

## Codex CLI (OpenAI)

- **Skills:** Standard. Scanned from `.agents/skills/` in the working directory up to the repo root, then `~/.agents/skills/`, then `/etc/codex/skills`. Implicit by description or explicit with `$skill-name`. Codex-specific options go in a sidecar `agents/openai.yaml` (for example `allow_implicit_invocation: false`), not the frontmatter.
- **Instructions:** `AGENTS.md` — global `~/.codex/AGENTS.md`, then repo root down to the working directory, concatenated; `AGENTS.override.md` replaces rather than appends. Default cap 32 KiB (`project_doc_max_bytes`). `CLAUDE.md` only if you add it to `project_doc_fallback_filenames`.
- **Memory:** `~/.codex/memories/`, per user (not per project), off by default; enable with `[features] memories = true`.
- **Permissions:** `approval_policy` (`on-request`, `never`, or granular) plus `sandbox_mode` (`read-only`, `workspace-write`, `danger-full-access`). MCP: `default_tools_approval_mode` and per-tool `[mcp_servers.datadog.tools.<tool>] approval_mode = "prompt"`. Tools the server annotates as destructive always prompt. `enabled_tools` / `disabled_tools` per server.
- **MCP config:** `~/.codex/config.toml`: `[mcp_servers.datadog] url = "<endpoint>"`. Toolsets via `http_headers = { "X-Datadog-MCP-Toolsets" = "core,apm" }`. Then `codex mcp login datadog`. Project scope `.codex/config.toml` (trusted projects only).
- **Distribution:** Plugins (`.codex-plugin/plugin.json` + `skills/`, MCP, hooks) and repo marketplaces at `.agents/plugins/marketplace.json`. Custom prompts (`~/.codex/prompts/`) are deprecated in favor of skills.
- **Packaged setup:** CLI is manual config. A Codex Desktop plugin is in preview for US1 only, installed via the ChatGPT app. `pup skills install codex`.
- **Porting notes:** Orchestration via `$skill-name`. No bundled browser tool; the DI skill needs a browser MCP or a human step for probe creation.

## GitHub Copilot CLI (and Copilot agent mode in VS Code and JetBrains)

- **Skills:** Standard, shared across Copilot CLI, the cloud coding agent, code review, VS Code, and JetBrains. Project `.github/skills/`, `.claude/skills/`, or `.agents/skills/`; user `~/.copilot/skills/` or `~/.agents/skills/`. Triggered by description or `/skill-name`; `/skills list|add|reload`.
- **Instructions:** `.github/copilot-instructions.md`; `.github/instructions/*.instructions.md` with `applyTo` globs; `AGENTS.md` (nested, nearest wins); also `CLAUDE.md` and `GEMINI.md`. Copilot is the superset reader — whatever you wrote for another harness, it picks up.
- **Memory:** Copilot Memory, server-side at GitHub: user-level preferences across repos, and repo-level facts visible to all contributors and shared across Copilot surfaces. `/memory on|off|show`; repo admins can disable.
- **Permissions:** Prompts on destructive actions. `--allow-tool 'datadog(search_datadog_logs)'`, `--deny-tool 'datadog(create_datadog_monitor)'`, or whole-server `datadog`; deny always beats allow. The flags are per session; approvals you accept interactively persist per project in `~/.copilot/permissions-config.json`, which stores allow decisions only (no deny or ask rules). No built-in sandbox. Tool search on by default.
- **MCP config:** `~/.copilot/mcp-config.json` with a top-level `mcpServers` key. Datadog's snippet shows `servers`; GitHub's docs list that key as unsupported (it's the VS Code key), so use `mcpServers`. Or `copilot mcp add --transport http datadog <endpoint>`, or the `/mcp add` wizard. Project scope `.mcp.json` (any directory up to the repo root) or `.github/mcp.json`, which accept `mcpServers` or a bare server map. The CLI does not read `.vscode/mcp.json`.
- **Distribution:** Plugins (`plugin.json` + `skills/`, `agents/`, hooks, `mcp.json`) from the `awesome-copilot` and `copilot-plugins` marketplaces; also reads Claude-style `.claude-plugin/marketplace.json`.
- **Packaged setup:** `copilot plugin install datadog@awesome-copilot`, then `/ddsetup`, `/ddconfig`, `/ddtoolsets`. In VS Code, search `@agentPlugins datadog` in Extensions.

## Cursor

- **Skills:** Standard. Project `.cursor/skills/` or `.agents/skills/` (legacy `.claude/skills/`); user `~/.cursor/skills/` or `~/.agents/skills/`. The `name` must match the folder name. Triggered by description or `/skill-name`; `disable-model-invocation: true` for manual-only. `/migrate-to-skills` converts old slash commands.
- **Instructions:** `.cursor/rules/*.mdc` with `alwaysApply`, `globs`, or `description` (four rule types: always, model-decided, file-glob, manual); `AGENTS.md` at root and nested. Team Rules from the dashboard take precedence over project, which takes precedence over user.
- **Memory:** The IDE's Memories documentation has been removed; documented memory today is per-automation `MEMORIES.md` for Cloud Agents. Treat it as absent for planning.
- **Permissions:** Run Modes: Auto-review (a classifier model decides on shell, MCP, and fetch calls), Allowlist, Run Everything. `.cursor/permissions.json` (project) and `~/.cursor/permissions.json` (user) carry `mcpAllowlist` entries like `datadog:search_datadog_logs` or `datadog:*` (the Datadog plugin registers its server as `plugin-datadog-datadog`, so allowlist that name if you installed the plugin). Every MCP tool call needs approval unless allowlisted. Cursor caps active tools (the in-app message says 40), so scope `toolsets` tightly.
- **MCP config:** `.cursor/mcp.json` or `~/.cursor/mcp.json`, `mcpServers` key with `url` and `headers`.
- **Distribution:** Plugins (`.cursor-plugin/plugin.json` bundling rules, skills, agents, commands, `mcp.json`, hooks) from the marketplace or a private team marketplace; admins can set Default Off, Default On, or Required.
- **Packaged setup:** Datadog plugin (preview; Cursor 2.6+) from the Cursor Marketplace or Customize → Plugins. Pick your Datadog domain from the dropdown when prompted, restart, and authenticate; `/ddsetup` if you skipped the prompt, `/ddconfig` and `/ddtoolsets` afterward. `DD_MCP_DOMAIN` and `DD_MCP_TOOLSETS` environment variables override the plugin's settings. `pup skills install cursor`.

## Devin (Cognition) — cloud agent and CLI

- **Skills:** Cloud Devin scans `.agents/skills/`, `.devin/skills/`, `.github/skills/`, `.claude/skills/`, `.cognition/skills/`, and `.windsurf/skills/` across every connected repo. Devin-specific frontmatter: `triggers` (`["user"]` disables auto-activation) and `argument-hint`. Invoked by relevance or `@skills:name`. One skill active at a time. Devin CLI: `~/.config/devin/skills/` for user scope.
- **Instructions:** `AGENTS.md` anywhere in the repo. Knowledge is the org-managed layer: entries with trigger descriptions, pinned to specific repos or all. The CLI also reads `CLAUDE.md`, `.cursor/rules/*.mdc`, and `.devin/rules/`.
- **Memory:** Knowledge — Devin proposes entries from session feedback, you edit and save, org-scoped with repo pinning.
- **Permissions:** Cloud sessions have no per-action approval prompts. Controls are Forbidden Actions in Knowledge or Playbooks, the Secrets Manager, repo access, and plugin hooks. The CLI has modes (Normal, Accept Edits, Smart, Bypass, Autonomous) and `mcp__datadog__<tool>` rules. For cloud Devin, the endpoint's `toolsets` and `omit_tools` are your only per-tool control.
- **MCP config:** Cloud: Customize → MCPs (HTTP, headers, OAuth; Personal, Organization, or Enterprise scope). CLI: `.devin/mcp_config.json` with `mcpServers`.
- **Distribution:** Plugins (`.devin-plugin/plugin.json` + skills, rules, hooks, `mcp.json`) from `CognitionAI/devin-marketplace`; managed manifests with `requiredPlugins` and `forbiddenPlugins` at enterprise, org, repo, or user level.
- **Packaged setup:** Settings → MCP Marketplace → Datadog. Two entries: Datadog (OAuth), which authorizes in the browser, and Datadog (API key), which sends `DD-API-KEY` and `DD-APPLICATION-KEY` headers. Each offers a site/region picker; check connection status afterward in Customize → MCPs. The entries have lagged endpoint changes before, so confirm the URL matches the one on Datadog's setup page. Toolsets can't be set on a marketplace entry — add a custom HTTP server with `toolsets` on the URL instead. `pup skills install devin`.

## Gemini CLI (Google)

- **Skills:** Standard. Project `.gemini/skills/` or `.agents/skills/`; user `~/.gemini/skills/` or `~/.agents/skills/`. The model calls `activate_skill` and the user gets a consent prompt before the body loads. No slash invocation. `gemini skills install <url>`.
- **Instructions:** `GEMINI.md` — global `~/.gemini/GEMINI.md`, then repo root and ancestors, then subdirectory files as tools touch them. `AGENTS.md` is *not* read by default; set `context.fileName` to `["AGENTS.md", "GEMINI.md"]` in `settings.json`.
- **Memory:** `/memory show|reload`. The agent persists memory by editing Markdown: the repo's `GEMINI.md`, a per-project private folder, or `~/.gemini/GEMINI.md`. Experimental Auto Memory mines sessions and proposes patches via `/memory inbox`.
- **Permissions:** Approval modes `default`, `auto_edit`, `plan`, `yolo`. A TOML policy engine (`~/.gemini/policies/*.toml`) with rules on `mcpName` and `toolName`, decisions `allow`, `deny`, or `ask_user`, and priorities. Per-server `trust`, `includeTools`, `excludeTools`.
- **MCP config:** `~/.gemini/settings.json` or `.gemini/settings.json`, `mcpServers.datadog.httpUrl` (note `httpUrl`, not `url`). Or `gemini mcp add --transport http datadog <endpoint>`.
- **Distribution:** Extensions — `gemini-extension.json` inlining `mcpServers`, plus `commands/`, `skills/`, `hooks/`, a `GEMINI.md`, and `policies/`. `gemini extensions install <github-url>`.
- **Packaged setup:** None. Manual config; the local binary (stdio) is Datadog's documented fallback if remote auth fails. Datadog's skills via `npx skills add datadog-labs/agent-skills`.

## Goose (Block / Agentic AI Foundation)

- **Skills:** Standard, via the built-in Skills extension. Project `.agents/skills/`, user `~/.agents/skills/` (back-compat `.goose/skills/` and `.claude/skills/`). Triggered by description, by naming the skill, or `/skills <name>`. Recipes are a separate concept: YAML bundles of extensions, prompt, and parameters that run as a packaged agent (`goose run --recipe`).
- **Instructions:** `.goosehints` (nested; deeper wins) and `~/.config/goose/.goosehints`. `AGENTS.md` is read by default; add `CLAUDE.md` via the `CONTEXT_FILE_NAMES` variable.
- **Memory:** Memory extension writing to `.goose/memory/` (project) and `~/.config/goose/memory/` (global); everything is injected at session start.
- **Permissions:** Modes `auto` (default), `approve`, `smart_approve`, `chat`. In the approve modes, each tool can be set Always Allow, Ask Before, or Never Allow. `available_tools` on an extension limits which tools load at all.
- **MCP config:** `~/.config/goose/config.yaml`, `extensions.datadog` with `type: streamable_http` and `uri` (note `uri`, not `url`). No project-scope config file. A one-click `goose://extension?...` deeplink does the same.
- **Distribution:** Plugins bundle skills and hooks only (no MCP); recipes share via deeplink or `GOOSE_RECIPE_GITHUB_REPO`; `GOOSE_ALLOWLIST` restricts extension URLs.
- **Packaged setup:** A one-click deeplink on the setup page. No plugin.

## Grok Build (SpaceXAI)

Grok Build is a terminal coding agent — a full-screen TUI with a headless mode and an ACP server for editor embedding — from xAI (SpaceXAI since the July 2026 rebrand), open-sourced in July 2026 and out of beta at 1.0 in August. Its configuration is TOML with a deliberate Claude Code compatibility layer, which makes it the easiest port from this book's source harness. Datadog added it to the MCP setup page in September 2026.

- **Skills:** Standard. Project `.grok/skills/` (walked to the repo root); user `~/.grok/skills/` and `~/.agents/skills/`; also reads `.claude/` directories. Extra frontmatter (`when-to-use`, `paths`, `user-invocable`, `disable-model-invocation`) is Grok-specific. Triggered by description or `/skill-name`.
- **Instructions:** `AGENTS.md` and `CLAUDE.md` (plus `CLAUDE.local.md`); rules from `.grok/rules/`, `.claude/rules/`, and `.cursor/rules/`; user-level `~/.grok/rules/`. Deeper directories win. `grok inspect` lists what loaded.
- **Memory:** Off by default (`[memory] enabled = true`). `~/.grok/memory/MEMORY.md` globally plus a per-project folder; `/remember`, `/forget`.
- **Permissions:** Modes Ask (default), Auto (classifier; `/auto`), and Always-approve (`/always-approve`, `grok --always-approve`); Shift+Tab cycles Normal → Plan → Auto → Always-approve. Default mode via `[ui] permission_mode` in `~/.grok/config.toml` (user or managed config only — not project `.grok/config.toml`). Rules under `[permission]` are `rules = [{ action = "allow" | "deny", tool = "...", pattern = "..." }]`, with `MCPTool` as the tool filter for MCP calls; `--allow`/`--deny` take the same patterns per run, and deny always wins. Anything not allowed prompts in Ask mode, which is how you get "ask before `create_datadog_monitor`". Headless `dontAsk` and locked modes are enterprise-deployment features.
- **MCP config:** `~/.grok/config.toml`: `[mcp_servers.datadog] url = "<endpoint>"`. `grok mcp add --scope project` writes `.grok/config.toml`.
- **Distribution:** Plugins bundle `skills/`, `commands/`, `agents/`, `hooks/`, `.mcp.json`; `grok plugin install owner/repo`; reads Claude-style marketplace manifests.
- **Packaged setup:** `/marketplace` → xAI Official → Datadog (or `/plugin install datadog`), then `/mcps`, find `datadog-grok` under Plugin: datadog, press `i` to authenticate, pick your site, and complete OAuth; `/ddconfig` for troubleshooting. Requires Grok Build 1.0.5 or later. The plugin packages the MCP server with auto-updates but no bundled skills. Key auth: `DD_API_KEY` and `DD_APPLICATION_KEY` before launch; `DD_MCP_DOMAIN` overrides the selected site. Plugin source: `datadog-labs/grok-plugin`. Grok Build has its own tab on Datadog's setup page as of September 2026.

## JetBrains IDEs

JetBrains users run one of three agents inside the IDE, each with its own model, or an agent CLI (Claude Code, Codex, Gemini CLI) in a terminal alongside it — Datadog's setup page documents that fourth path too and recommends installing the Datadog JetBrains plugin at the same time.

**Junie** (JetBrains' agent, IDE plugin and CLI)
- Skills: `.junie/skills/`, `.agents/skills/`, `~/.junie/skills/`; offers to import `.claude/skills/`, `.cursor/skills/`, `.codex/skills/`. Auto, `/skill-name`, or `$skill-name`.
- Instructions: `.junie/AGENTS.md` if present (exclusive), otherwise `AGENTS.md` plus `.junie/rules/*.md`; legacy `.junie/guidelines.md`. Global `~/.junie/AGENTS.md`.
- Permissions: approve-each by default; Brave mode Off/Auto/On; `~/.junie/allowlist.json` with an `mcpTools` category and prefix rules (`datadog:` allows the whole server).
- MCP: Tools → Junie → MCP Settings, `mcpServers` with `type: http`; files at `~/.junie/mcp/mcp.json` and `.junie/mcp/mcp.json`.
- Distribution: Extensions bundle skills, MCP, commands, and rules; `.junie/extensions.json` in the repo; accepts `.claude-plugin/marketplace.json`.

**AI Assistant** (hosts Claude Agent, Codex, Copilot, and Junie as agents)
- Skills: Skill Manager (Tools → AI Assistant → Skills) for hosted Claude Agent and Codex, reading `.agents/skills/`, `.claude/skills/`, `.codex/skills/`.
- Instructions: `.aiassistant/rules/*.md` for chat; hosted agents read `AGENTS.md` and `CLAUDE.md`.
- Permissions: delegated to the hosted agent's own modes. Central MCP control via IDE Services.
- MCP: Tools → AI Assistant → MCP, `mcpServers` with `url` and `headers`. Datadog's docs configure this one with `DD_API_KEY` and `DD_APPLICATION_KEY` headers rather than OAuth.

**GitHub Copilot plugin** — same skills, instructions, and memory model as Copilot CLI above. MCP in Tools → GitHub Copilot → MCP (`servers` key, `type: http`); per-server and per-tool auto-approve settings.

- **Packaged setup:** Manual config for all three. The Datadog plugin for JetBrains (Code Security, View in IDE, Error Tracking, Logs, Code Origin for Spans, Flaky Tests, CI Test Runs) is an IDE integration, not an agent one; it doesn't configure the MCP server, though Datadog lists it as recommended alongside. For the agent-CLI path, follow that CLI's card above.

## Kiro (AWS) — IDE and CLI

- **Skills:** Standard. Project `.kiro/skills/`, user `~/.kiro/skills/`. Triggered by description, and every skill is also a slash command. Reads only its own directories — not `.agents/skills/` or `.claude/skills/` — so copy or symlink.
- **Instructions:** `.kiro/steering/*.md` with `inclusion: always | fileMatch | manual | auto`; `~/.kiro/steering/` globally. `AGENTS.md` is read natively and always included. `CLAUDE.md` is not read.
- **Memory:** None built in. Kiro CLI has an experimental `/knowledge` base that indexes files you add.
- **Permissions:** Capability-based `permissions.yaml` (`~/.kiro/settings/permissions.yaml`; the workspace copy is stored outside the repo on purpose). Rules have `capability`, `match`, `exclude`, and `effect: deny | ask | allow`. MCP: `capability: mcp`, `match: ["datadog/*"]`, `exclude: ["datadog/create_datadog_monitor"]`; per-server `autoApprove` and `disabledTools` in `mcp.json`. IDE: Autopilot vs Supervised.
- **MCP config:** `~/.kiro/settings/mcp.json` (user), `.kiro/settings/mcp.json` (workspace), `mcpServers.datadog.url`.
- **Distribution:** Powers — a `plugin.json` plus `skills/` and `mcp.json` — from the kiro.dev/powers marketplace, a GitHub URL, or a local path. Hooks in `.kiro/hooks/*.json`.
- **Packaged setup:** The "Datadog Observability" Power in Kiro's own catalog (`kirodotdev/powers`, `datadog/`). Manual config also documented by Datadog.

## OpenCode (SST)

- **Skills:** Standard. Project `.opencode/skills/`, `.claude/skills/`, or `.agents/skills/`; user `~/.config/opencode/skills/`, `~/.claude/skills/`, or `~/.agents/skills/`. Loaded through a native `skill` tool from the description list; gated by `permission.skill`. No slash invocation documented.
- **Instructions:** `AGENTS.md` (walks up to the repo root), falling back to `CLAUDE.md`; global `~/.config/opencode/AGENTS.md`. The `instructions` array in `opencode.json` accepts paths, globs, and URLs.
- **Memory:** None built in; community plugins exist.
- **Permissions:** `permission` object in `opencode.json`, `allow`/`ask`/`deny` per tool with patterns. MCP tools register as `<server>_<tool>`, so `"datadog_*": "ask"` with `"datadog_search_*": "allow"` works. `tools: {"datadog_create*": false}` hides a tool entirely.
- **MCP config:** `opencode.json` at the project root or `~/.config/opencode/`: `mcp.datadog` with `type: remote`, `url`, `enabled`. `opencode mcp auth datadog` for OAuth. Org defaults via `.well-known/opencode`.
- **Distribution:** `plugin` array of npm packages; checked-in `opencode.json` and `.opencode/` (commands in `.opencode/commands/*.md`, agents in `.opencode/agents/*.md`).
- **Packaged setup:** `@datadog/opencode-plugin` (preview) in the `plugin` array, exposing `ddsetup`, `ddconfig`, and `ddtoolsets` tools. Expect two restarts: one to fetch the package from npm, then ask the agent to run `ddsetup`, then another to activate the server and complete OAuth. Setup only — no workflow skills. `pup skills install opencode`.

## VS Code (GitHub Copilot agent mode)

- **Skills:** Standard, shared with Copilot CLI. Workspace `.github/skills/`, `.claude/skills/`, `.agents/skills/`; user `~/.copilot/skills/`, `~/.claude/skills/`, `~/.agents/skills/`. Description match or `/skill-name`; `context: fork` runs a skill in a subagent.
- **Instructions:** `.github/copilot-instructions.md`; `.github/instructions/*.instructions.md` with `applyTo`; `AGENTS.md` (`chat.useAgentsMdFile`); `CLAUDE.md` (`chat.useClaudeMdFile`). Personal overrides repo overrides org.
- **Memory:** A local memory tool (preview) with user, workspace, and session scopes, plus GitHub-hosted Copilot Memory (repo-scoped, on by default for paid plans).
- **Permissions:** Per-call approval with session, workspace, or always scope. `chat.tools.global.autoApprove`, `chat.tools.terminal.autoApprove`, and `chat.tools.eligibleForAutoApproval` to force prompts on specific tools, MCP included. Tools group by server for batch approval. Hard limit of 128 tools per request; virtual-tool grouping kicks in above `github.copilot.chat.virtualTools.threshold`.
- **MCP config:** `.vscode/mcp.json`, `servers.datadog` with `type: http` and `url`. User-level via the "MCP: Open User Configuration" command; syncs with Settings Sync.
- **Distribution:** Checked-in `.github/` and `.vscode/mcp.json`; prompt files `.github/prompts/*.prompt.md`; custom agents `.github/agents/*.agent.md`; Copilot plugins via `@agentPlugins` in Extensions.
- **Packaged setup:** The Datadog extension (it covers Cursor and VS Code) — install, sign in, restart, then run "Datadog: Open MCP Configuration Assistant" — or the `datadog@awesome-copilot` plugin via `@agentPlugins datadog` in Extensions, then `/ddsetup`. Either way the MCP connection belongs to Copilot (or whichever agent you use), not the extension, so authorize it separately.

## Warp

- **Skills:** Standard. Project `.agents/skills/` (recommended), also `.warp/skills/`, `.claude/skills/`, `.github/skills/`, and most other harnesses' directories; same set under `~/`. Description match or `/skill-name`.
- **Instructions:** `AGENTS.md` (default) or legacy `WARP.md`. `CLAUDE.md`, `GEMINI.md`, and `.cursorrules` are *not* read automatically; `/init` links them. Global Rules live in Warp Drive.
- **Memory:** Agent Memory (research preview, waitlist): cloud-hosted personal and team stores, shared across the Warp agent and CLIs you run through Warp.
- **Permissions:** Agent Profiles with per-action autonomy — Agent Decides, Always Ask, Always Allow — for commands, reads, and diffs; regex allow and deny lists for commands. MCP is gated *per server*, not per tool. Shape what's exposed with `toolsets` and `omit_tools` on the endpoint URL.
- **MCP config:** Settings → MCP Servers → Add, JSON `{"Datadog": {"url": "<endpoint>"}}`; click Start for OAuth. Project-scoped servers need per-session approval.
- **Distribution:** Warp Drive shared objects (Rules, Prompts, Workflows, MCP servers with env values scrubbed); checked-in `AGENTS.md` and skill directories.
- **Packaged setup:** None. Manual config.

---

## Porting Checklist

For any harness above, the sequence is the same:

1. **Connect the MCP server** using that harness's row, preferring the first-party package when there is one. Decide `toolsets` deliberately — tighter on harnesses that load every schema up front (Cursor, Gemini CLI, Goose, Warp), looser on those that defer (Claude Code, Copilot).
2. **Drop the skills in** at the harness's project path. `.agents/skills/` covers most; symlink `.claude/skills/` and `.kiro/skills/` for the two that don't read it. Or let `npx skills add` do the fan-out.
3. **Write `AGENTS.md`** from the [agent guide](../agent-guide/AGENTS.md) and fill in its Project context section (the Chapter 5 Team Setup conventions). Add a one-line `CLAUDE.md` (`@AGENTS.md`) for Claude Code and set `context.fileName` for Gemini CLI.
4. **Set the write-tool rules** in the harness's permission syntax — at minimum, `ask` on `create_datadog_monitor`, `upsert_datadog_dashboard`, and the notebook tools. Where the harness can't gate per tool (Warp, cloud Devin), do it with `omit_tools` on the URL.
5. **Give the Dynamic Instrumentation skills a browser** (Chapter 5, Portability). `dd-dynamic-instrumentation` and `dd-latency-investigation` create probes through the Datadog UI, so they need a browser automation tool or browser MCP, or a human who creates the probes from the written spec. The versions in this repo already invoke sub-skills generically and write their report to a file on disk, so nothing else needs substituting.
6. **Verify with the agent guide's First Contact steps** ([agent guide](../agent-guide/AGENTS.md), section 0): `list_datadog_skills` succeeds, the instruction file was read, the skills are discoverable, and a domain skill guide loads.
