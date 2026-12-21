# Retired

This marketplace is retired. Do not install `softprobe/softprobe-plugin`, and do not run `npx skills add softprobe/softprobe-plugin`.

Coding agents load Blackbox skills from the MCP server. The server speaks MCP `2026-07-28` and serves `io.modelcontextprotocol/skills` on the same connection as the tools.

| Where you run Blackbox | MCP URL |
| --- | --- |
| Managed Cloud | `https://blackbox.softprobe.ai/mcp` |
| Staging | `https://blackbox-staging.softprobe.ai/mcp` |
| Self-hosted, `AUTH_MODE=local` | `http://127.0.0.1:8090/mcp` |

Register the server as `blackbox` and sign in with your Explorer account. Install steps for each coding agent are in the [coding agent guide](https://docs.softprobe.ai/en/blackbox/coding-agent-skills).

`@softprobe/opencode-plugin` is still the OpenCode capture plugin. It is not this marketplace. `@softprobe/opencode-blackbox` is retired with this repo.
