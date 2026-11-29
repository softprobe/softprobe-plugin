---
description: Zero-friction Cloud Blackbox setup for this repository (auth, workspace/agent provisioning, SDK/OTLP wiring, and live trace verification).
---

# Blackbox Setup (`/blackbox:setup`)

Set up Softprobe Cloud Blackbox for the current repository in one pass without requiring the user to visit Explorer or copy-paste Ingestion Keys.

## 1. Check MCP auth (client-aware)

Call `whoami` first.

- If `blackbox` MCP is unauthenticated or unavailable, do not dump a generic error. Tell the user how to finish 1-click browser sign-in in their client:
  - **Cursor / Antigravity:** Complete sign-in in the browser window that opened (or run `/mcp` / `agent mcp login blackbox`).
  - **Claude Code:** Run `/mcp`, select `blackbox`, and authorize in the browser.
  - **Codex:** Run `codex mcp login blackbox` in the terminal.
  - **OpenCode:** Run `opencode mcp auth blackbox` in the terminal.
- Resume automatically once `whoami` succeeds.

## 2. Detect stack and confirm plan

Scan `package.json`, `pyproject.toml`, `requirements.txt`, `docker-compose.yml`, and existing OTel env vars to infer:
- `project_name` from `package.json`, `pyproject.toml`, or the git repository folder name.
- `environment` defaulting to `"development"`.
- `framework` and target packages:
  - `ai` + `next` in `package.json`: `@softprobe/vercel-ai-sdk` + `@softprobe/tracing` (add `@softprobe/web-record` only if browser session capture is requested).
  - `langchain` or `langgraph`: `softprobe[langchain]` (Python) or `@softprobe/langchain` (TypeScript).
  - `@opencode-ai/*` or OpenCode config: `@softprobe/opencode-plugin`.
  - Existing `@opentelemetry/*`, `openinference`, or `traceloop`: OTLP HTTP/protobuf exporter (`OTEL_EXPORTER_OTLP_TRACES_ENDPOINT="${otlpEndpoint}"`, `Bearer ${INGESTION_KEY}`).
  - Backend service without GenAI SDKs: `obi.yaml` (OBI Config v2) interpolating `${INGESTION_KEY}`.
  - Monorepo (`apps/*`, `services/*`): keep one Agent and `INGESTION_KEY`, and assign distinct `serviceName` / `OTEL_SERVICE_NAME` values per package.

Print a 3-line summary of the detected stack and files to edit before modifying source files.

## 3. Provision workspace and agent

Call `bootstrap_project({ project_name, environment: "development", framework })`.

- If it returns `workspace_picker_required`, ask one numbered multiple-choice question listing the returned workspaces, call `select_workspace`, then re-run `bootstrap_project`.
- Never print raw `spk_...` keys in chat.

## 4. Secret hygiene and wiring

1. Check `.gitignore`. If `.env*` or `.env.local` is missing, append `.env.local` and `.env` before writing secrets.
2. Write `INGESTION_KEY=<ingestionKey>` to `.env.local` (or `.env` for Python/Docker backends).
3. Wire the detected SDK, OTLP env vars, or `obi.yaml` cleanly without hardcoding keys.

## 5. Verify immediately

- **If the local dev server is already running:** Trigger one request (or prompt the user to hit one route), poll `get_session`, and print the clickable Explorer session URL (`${explorerUrl}?session=<session_id>`).
- **If no dev server is running:** Send a lightweight 1-span OTLP HTTP/protobuf connectivity ping tagged `service.name: "blackbox-setup-check"` with a generated `session.id`, poll `get_session`, label the result clearly as a pipeline connectivity check, and print the command to run the app for a full session.
