---
name: omlx-integrations
description: Connect coding agents and MCP tool servers to a running oMLX instance (omlx launch for Codex/Claude/Copilot/OpenCode/and others; mcp.json client config). Use when wiring an external tool to oMLX or enabling MCP tools inside oMLX chat completions.
---

# oMLX integrations and MCP client

oMLX can drive external coding tools against its local API, and can call out to MCP servers as a **client**. It does not ship an MCP server for agents to attach to.

## Launch coding tools

Start the oMLX server first (`omlx start` or `omlx serve`), then:

```bash
omlx launch list
omlx launch codex --model <model-id>
omlx launch codex_app --model <model-id>
omlx launch claude --model <model-id>
omlx launch copilot --model <model-id>
omlx launch opencode --model <model-id>
omlx launch openclaw --model <model-id>
omlx launch hermes --model <model-id>
omlx launch pi --model <model-id>
omlx launch vibe --model <model-id>
omlx launch dsh --model <model-id>
omlx launch claude_desktop --model <model-id>
```

Shared flags: `--host`, `--port`, `--api-key`. Pass tool-native args after `--` (example: `omlx launch vibe --model <id> -- --resume`).

Notes grounded in the project README:

- `omlx launch codex` / `codex_app` need Codex 0.148+ and expose every chat model for `/model` switching; relaunch after adding or removing models.
- `omlx launch copilot` needs Copilot CLI 1.0.83+; writes `providers.json` at mode `0600` because it holds the API key.
- `omlx launch vibe` needs Mistral Vibe 2.26.0+ (`uv tool install mistral-vibe`); configures provider/model via `VIBE_*` for that process only.
- Claude-only: `--opus` / `--sonnet` / `--haiku` tier models; `--cross-session` enables Anthropic telemetry that oMLX otherwise keeps off.
- OpenClaw: `--tools-profile` is one of `minimal`, `coding` (default), `messaging`, `full`.
- The admin dashboard Integrations page can set the same tools up with one click.

## MCP client config

Install the optional SDK (`make mcp`, or Homebrew `.../libexec/bin/pip install mcp`), then point oMLX at a config and restart:

```bash
omlx serve --model-dir ~/models --mcp-config mcp.json
# or set OMLX_MCP_CONFIG / place mcp.json at ./mcp.json or ~/.config/omlx/mcp.json
```

oMLX accepts either `"servers"` (native) or `"mcpServers"` (Claude Desktop shape). Example from `mcp.example.json`:

```json
{
  "servers": {
    "filesystem": {
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"],
      "enabled": true,
      "timeout": 30
    },
    "web-search": {
      "transport": "sse",
      "url": "http://localhost:3001/sse",
      "enabled": false,
      "timeout": 60
    }
  },
  "max_tool_calls": 10,
  "default_timeout": 30.0
}
```

Supported transports include stdio, SSE, and streamable HTTP. Discovered tools are merged into OpenAI-style `tools` for chat completions. Status: `GET /v1/mcp/servers`.

Do not add a fake `.mcp.json` MCP server entry for oMLX itself; agents talk to oMLX over HTTP (`omlx-api` / `omlx-admin`).
