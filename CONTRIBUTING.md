# Contributing

Thanks for helping improve Softprobe skills and hooks.

## Rules

1. **Canonical skill source.** Edit `blackbox` and `ui-testing` only under `softprobe-server/mcp-skills/` in `softprobe/dev`. The trees under `plugins/softprobe-blackbox/skills/` are generated copies.
2. **Sync before PR.** From a `softprobe/dev` checkout that contains this repo as `softprobe-plugin/`, run `make mcp-plugin-skills-sync-write`, then `make mcp-plugin-skills-sync-check`.
3. **One skill tree.** Put content only under `skills/<name>/`. Do not create per-agent copies of `SKILL.md` or scripts.
4. **No secrets.** Never commit tokens, `.env`, or `~/.softprobe` material. Do not ask users to paste JWTs into issues or chat.
5. **MIT.** Contributions are under the same license as the repository.

## Develop

```bash
python3 -m unittest discover -s tests -v
```

Claude Code (legacy plugin path; prefer MCP URL for skills):

```bash
claude --plugin-dir .
```

## Pull requests

- Keep changes small and focused.
- For skill text changes, land the edit in `softprobe-server/mcp-skills/` first, sync into this repo, and keep both PRs linked.
- Add or update unit tests for script or manifest changes.
- Do not edit private Softprobe monorepo files in this repo.
