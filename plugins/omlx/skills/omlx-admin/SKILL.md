---
name: omlx-admin
description: Operate a running oMLX server through the admin API (stats, load/unload, settings, Hugging Face downloads, quantization, benchmarks). Use when managing models or settings without the web UI, or when scripting headless oMLX.
---

# oMLX admin API

Base path: `/admin/api/`. Works with the web UI, the macOS app, and `omlx serve --headless`. Full route schemas live at `GET /openapi.json` and `GET /docs`. Human docs: `docs/admin-api.md`.

## Auth

```bash
export OMLX=http://127.0.0.1:8000
export AUTH="Authorization: Bearer $OMLX_API_KEY"
```

Only the **main** API key is accepted on most admin routes (sub keys get 401). Exceptions: `POST /admin/api/models/{model_id}/load` and `.../import-mtplx` also accept sub keys. Browser sessions use `POST /admin/api/login` → `omlx_admin_session`.

## Status and control

```bash
curl -s -H "$AUTH" "$OMLX/admin/api/stats"
curl -s -H "$AUTH" "$OMLX/admin/api/activity"
curl -s -H "$AUTH" "$OMLX/admin/api/device-info"
curl -s -H "$AUTH" "$OMLX/admin/api/logs?lines=100"
curl -s -H "$AUTH" "$OMLX/admin/api/global-settings"
curl -s -X POST -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"max_concurrent_requests": 16}' "$OMLX/admin/api/global-settings"
```

`runtime_applied` in the settings response lists changes that took effect without a restart. `POST /admin/api/server/restart` works only under a supervisor (macOS app or `brew services`).

Clear caches: `POST /admin/api/ssd-cache/clear`, `POST /admin/api/hot-cache/clear`.

## Models

```bash
curl -s -H "$AUTH" "$OMLX/admin/api/models"
curl -s -X POST -H "$AUTH" "$OMLX/admin/api/models/Qwen3-8B-4bit/load"
curl -s -X POST -H "$AUTH" "$OMLX/admin/api/models/Qwen3-8B-4bit/unload"
curl -s -X POST -H "$AUTH" "$OMLX/admin/api/reload"
```

- `PUT /admin/api/models/{model_id}/settings` — sampling, context, aliases, acceleration, TTL, pin.
- Profiles: `GET|POST /admin/api/models/{model_id}/profiles`, apply with `.../profiles/{name}/apply`. Exposed profiles show up on `/v1/models` as `<model>:<profile>`.
- Abort one request: `POST /admin/api/models/{model_id}/requests/{request_id}/abort`.
- OpenAI-shaped load/unload also exist at `POST /v1/models/{model_id}/load|unload`.

Match a live job: inference responses set `X-oMLX-Request-ID`; poll `activity` for `waiting` / `prefilling` rows.

## Downloads and quantization

```bash
curl -s -H "$AUTH" "$OMLX/admin/api/hf/search?q=Qwen3&model_format=mlx"
curl -s -X POST -H "$AUTH" -H "Content-Type: application/json" \
  -d '{"repo_id": "mlx-community/Qwen3-8B-4bit"}' "$OMLX/admin/api/hf/download"
curl -s -H "$AUTH" "$OMLX/admin/api/hf/tasks"
```

`model_format` is `mlx` (default), `gguf`, or `all`. Optional `"files": [...]` downloads only those paths. ModelScope mirrors the same shape under `/admin/api/ms/...`.

oQ quantization: `GET /admin/api/oq/estimate`, `POST /admin/api/oq/start`, then poll `/admin/api/oq/tasks`. See `docs/oQ_Quantization.md`.

## Benchmarks

`POST /admin/api/bench/start` returns immediately (or `{"status":"queued"}`). Poll `GET .../{bench_id}/results` or stream `GET .../{bench_id}/stream`. Context and accuracy benches live under `/admin/api/bench/context/...` and `/admin/api/bench/accuracy/...`.

## Do not confuse with MCP

oMLX does not expose an MCP server of its own. Admin and inference are HTTP APIs. MCP support means oMLX acts as an MCP **client** that forwards tools into chat completions (`omlx-integrations`).
