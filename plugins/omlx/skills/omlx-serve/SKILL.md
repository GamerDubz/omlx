---
name: omlx-serve
description: Start, stop, and configure the oMLX Apple Silicon LLM server (omlx start/stop/restart/serve, model-dir, memory guard, KV cache, auth, TLS). Use when the user asks to run oMLX locally, change server flags, or debug a server that will not start.
---

# oMLX server lifecycle

oMLX is a local OpenAI- and Anthropic-compatible inference server for Apple Silicon (macOS 15+, Python 3.11–3.13). Settings persist in `~/.omlx/settings.json`; CLI flags override saved values.

## Prefer managed lifecycle when available

On a macOS app or Homebrew install:

```bash
omlx start          # background server
omlx stop
omlx restart
omlx start --no-wait
```

Homebrew also accepts `brew services start|stop|restart omlx`. The service defaults to `~/.omlx/models` on port 8000.

Foreground (source install or one-off):

```bash
omlx serve --model-dir ~/models
```

Model discovery walks subdirectories of `--model-dir` (default `~/.omlx/models`). Two-level layouts such as `mlx-community/model-name/` work. LLMs, VLMs, embeddings, and rerankers are auto-detected.

## Useful `omlx serve` flags

| Flag | Purpose |
|---|---|
| `--host` / `--port` | Bind address (default `127.0.0.1:8000`) |
| `--api-key` | Main API key; required for any non-loopback bind |
| `--memory-guard` | Tier such as `safe` or `balanced` |
| `--memory-guard-gb` | Hard ceiling in GB |
| `--paged-ssd-cache-dir` | Cold KV cache on SSD |
| `--hot-cache-max-size` | Hot RAM tier (e.g. `20%`) |
| `--max-concurrent-requests` | Continuous batching limit (default 8) |
| `--mcp-config` | Path to MCP client config (see `omlx-integrations`) |
| `--hf-endpoint` | Hugging Face mirror |
| `--headless` | API only, no web UI (not saved to settings) |
| `--tls-port` / `--tls-cert` / `--tls-key` | HTTPS on the configured host |

Example:

```bash
omlx serve --model-dir ~/models \
  --memory-guard safe \
  --paged-ssd-cache-dir ~/.omlx/cache \
  --max-concurrent-requests 16 \
  --api-key "$OMLX_API_KEY"
```

With TLS, HTTPS listens on `--tls-port` (default 8443) and plain HTTP on `--port` moves to `127.0.0.1` for local tools. TLS cannot combine with distributed inference yet.

## Auth rules that block startup

- Non-loopback binds (`0.0.0.0`, LAN IPs) refuse to start without a main API key.
- "Disable all authentication" stays loopback-only.
- Keyless inference on a network bind is a separate setting (`auth.allow_unauthenticated_inference`); management endpoints still need the main key or an admin login.

## After start

- OpenAI-compatible base: `http://127.0.0.1:8000/v1`
- Admin dashboard: `http://127.0.0.1:8000/admin`
- Chat UI: `http://127.0.0.1:8000/admin/chat`
- Logs: `~/.omlx/logs/server.log` (Homebrew also writes `$(brew --prefix)/var/log/omlx.log`)

For API calls use the `omlx-api` skill. For load/unload, downloads, and settings use `omlx-admin`. For `omlx launch …` and MCP client wiring use `omlx-integrations`.

## Install reminders

- App: Releases `.dmg`; CLI shim at `~/.omlx/bin/omlx`.
- Homebrew: `brew tap jundot/omlx https://github.com/jundot/omlx` then `brew install jundot/omlx/omlx`.
- Source: `make install` (or `make install-no-kernels` without full Xcode). Optional MCP SDK: `make mcp` then restart.
