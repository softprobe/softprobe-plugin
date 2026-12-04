# Softprobe Plugin Marketplace

Official multi-product plugin marketplace from SoftProbe, Inc. (`softprobe/softprobe-plugin`).

This repo ships **coding-agent trajectory hooks** and a **legacy skills fallback** for clients that do not support Skills over MCP. Claude Code and VS Code get tools and skills from the hosted MCP URL alone.

## Prefer MCP for Claude Code and VS Code

Skills over MCP works in Claude Code (2.1.331+) and VS Code (1.147+). For those clients, add only the hosted server:

```bash
# Claude Code
claude mcp add --transport http blackbox https://explorer.softprobe.ai/mcp

# VS Code / GitHub Copilot
code --add-mcp '{"name":"blackbox","type":"http","url":"https://explorer.softprobe.ai/mcp"}'
```

Do **not** also install the `softprobe-blackbox` plugin skills in those clients. MCP already serves `blackbox` and `ui-testing`. Installing both registers duplicate skill names.

Use this plugin in Claude Code only when you need **trajectory hooks** (`hooks/claude-hooks.json`) and your client cannot load skills from MCP.

## Who still needs this plugin

| Client | Skills over MCP | Use this plugin for |
|---|---|---|
| Claude Code 2.1.331+, VS Code 1.147+ | Yes | Hooks only (skip plugin skills; use the MCP URL above) |
| Cursor | No | Manifests, skills, hooks, MCP config |
| Codex CLI | No | Manifests, skills, MCP config |
| Gemini CLI | No | Extension manifest and skills |
| Windsurf, Antigravity, OpenCode (without experimental Skills over MCP) | No / optional | MCP config and skills as documented below |

## Plugins

| Plugin | Location | Status | Description |
|---|---|---|---|
| `softprobe-blackbox` | [`plugins/softprobe-blackbox/`](./plugins/softprobe-blackbox/) | Available | Hosted Explorer MCP (`https://explorer.softprobe.ai/mcp`), trajectory hooks, and fallback skills for clients without Skills over MCP. |
| `@softprobe/opencode-blackbox` | [softprobe/softprobe-js](https://github.com/softprobe/softprobe-js/tree/main/packages/opencode-blackbox) ([npm](https://www.npmjs.com/package/@softprobe/opencode-blackbox)) | Available | Compiled OpenCode npm plugin that registers the `blackbox` MCP server and skill. |
| `softprobe-arex` | [`plugins/softprobe-arex/`](./plugins/softprobe-arex/) | Coming soon | Record, replay, and diff verification. |
| `softprobe-lisa` | [`plugins/softprobe-lisa/`](./plugins/softprobe-lisa/) | Coming soon | Policy evaluation and activity monitoring. |

### Where plugins live (`softprobe-plugin` vs `softprobe-js`)

- **`softprobe/softprobe-plugin`** (this repo) holds static GitHub-hosted manifests, hooks, and fallback `SKILL.md` trees for Cursor, Codex, Gemini CLI, Windsurf, and Antigravity.
- **[`softprobe/softprobe-js`](https://github.com/softprobe/softprobe-js)** holds compiled TypeScript/JavaScript runtime plugins distributed via npm, such as [`@softprobe/opencode-blackbox`](https://github.com/softprobe/softprobe-js/tree/main/packages/opencode-blackbox).

Canonical skill text for `blackbox` and `ui-testing` lives in `softprobe-server/mcp-skills/` inside `softprobe/dev`. This repo keeps generated copies. Do not edit the copies by hand.

## Install Softprobe Blackbox (fallback clients)

### Cursor

Install from Cursor Settings under **Plugins** using `softprobe/softprobe-plugin`, or add the MCP server via CLI or `.cursor/mcp.json`:

```bash
cursor --add-mcp '{"name":"blackbox","url":"https://explorer.softprobe.ai/mcp"}'
```

### Codex CLI

Install the plugin from `.agents/plugins/marketplace.json`, or add the hosted MCP server:

```bash
codex mcp add blackbox --url https://explorer.softprobe.ai/mcp
```

### Gemini CLI

Install the extension directly from GitHub:

```bash
gemini extensions install https://github.com/softprobe/softprobe-plugin --ref main --consent
```

### Antigravity

Add `plugins/softprobe-blackbox/mcp_config.json` to `~/.gemini/config/mcp_config.json` (global) or `.agents/mcp_config.json` (workspace), and install the skill:

```bash
npx skills add softprobe/softprobe-plugin -g -y -a antigravity -s blackbox
```

### OpenCode

Install the npm plugin from [`softprobe/softprobe-js`](https://github.com/softprobe/softprobe-js/tree/main/packages/opencode-blackbox) (also on [npm](https://www.npmjs.com/package/@softprobe/opencode-blackbox)):

```bash
opencode plugin @softprobe/opencode-blackbox -g
```

Or add the hosted MCP server and skill manually:

```bash
opencode mcp add blackbox --global --url https://explorer.softprobe.ai/mcp
npx skills add softprobe/softprobe-plugin -g -y -a opencode -s blackbox
```

### Windsurf

Add the `mcpServers.blackbox` entry from `plugins/softprobe-blackbox/mcp_config.json` to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "blackbox": {
      "url": "https://explorer.softprobe.ai/mcp"
    }
  }
}
```

### Claude Code (hooks / legacy only)

Prefer the MCP URL in [Prefer MCP for Claude Code and VS Code](#prefer-mcp-for-claude-code-and-vs-code). Install the marketplace plugin only for trajectory hooks or older Claude Code builds without Skills over MCP:

```bash
claude plugin marketplace add softprobe/softprobe-plugin
claude plugin install softprobe-blackbox@softprobe
```

## Authenticate and use

The first MCP tool call opens a browser window to sign in to [Softprobe Explorer](https://explorer.softprobe.ai) via OAuth. After you approve access, ask your agent to investigate telemetry, manage Workspace Ingestion Keys, or manage Lisa instances.

> Use Blackbox: why did session `sess_...` fail? Check tool errors, spans, and correlated logs.

> Use Blackbox `get_session_semantic_actions` on session `sess_...`, inspect caused traces with `get_trace`, and write a `@playwright/test` + `@softprobe/e2e` UI test.

## Blackbox MCP tools (25)

The hosted server at `https://explorer.softprobe.ai/mcp` exposes 25 tools (see [`plugins/softprobe-blackbox/skills/blackbox/references/mcp-tools.md`](./plugins/softprobe-blackbox/skills/blackbox/references/mcp-tools.md) for full parameter schemas):

- **Auth & workspaces:** `whoami`, `list_workspaces`, `select_workspace`
- **Sessions & UI actions:** `search_sessions`, `get_session`, `get_session_spans`, `get_session_semantic_actions`
- **Spans:** `search_spans`, `get_span`
- **Traces:** `search_traces`, `list_trace_tags`, `list_trace_tag_values`, `get_trace`
- **Logs:** `logs_by_session`, `logs_by_trace`
- **Services, agents & ingestion keys:** `list_services`, `list_agents`, `list_ingestion_keys`, `create_ingestion_key`, `get_ingestion_key`, `rotate_ingestion_key`, `bootstrap_project`
- **Lisa AI QA instances:** `list_lisa_instances`, `provision_lisa_instance`, `manage_lisa_instance`

## Repository layout

```text
assets/softprobe-mark.svg                           # Marketplace brand mark
plugins/
  softprobe-blackbox/
    plugin.json                                     # Agent Plugins manifest
    .mcp.json                                       # Streamable HTTP MCP config
    mcp_config.json                                 # Antigravity / Windsurf MCP config
    hooks/claude-hooks.json                         # Claude Code trajectory hooks
    hooks/cursor-hooks.json                         # Cursor trajectory hooks
    assets/softprobe-mark.svg                       # Plugin logo
    skills/blackbox/SKILL.md                        # Generated from softprobe-server/mcp-skills
    skills/blackbox/references/mcp-tools.md         # Full 25-tool MCP reference
    skills/ui-testing/SKILL.md                      # Generated from softprobe-server/mcp-skills
  softprobe-arex/                                   # Coming soon: record, replay, and diff verification
  softprobe-lisa/                                   # Coming soon: policy evaluation and activity monitoring
tests/                                              # Manifest and skill placement tests
```

## License

MIT License. See [LICENSE](./LICENSE).

## Operator note

Hosted MCP runs on Explorer (`POST /mcp`, OAuth under `/oauth/*`, discovery under `/.well-known/`). The Supabase Auth redirect allowlist must include:

- `https://explorer.softprobe.ai/auth/cli**`
- `https://explorer.softprobe.ai/oauth/authorize**`
