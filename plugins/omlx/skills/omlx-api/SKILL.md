---
name: omlx-api
description: Call oMLX's OpenAI- and Anthropic-compatible inference APIs (chat, completions, messages, embeddings, rerank, audio, tokenize). Use when wiring a client to a running oMLX server or debugging request/auth/streaming behavior.
---

# oMLX inference API

Default base URL: `http://127.0.0.1:8000/v1`. Send the main API key or a sub key as `Authorization: Bearer <key>` unless loopback skip-verification is enabled. Sub keys work on `/v1/*` only; the admin API needs the main key (see `omlx-admin`).

## Endpoints

| Method | Path | Notes |
|---|---|---|
| `POST` | `/v1/chat/completions` | Streaming supported |
| `POST` | `/v1/completions` | Streaming supported |
| `POST` | `/v1/messages` | Anthropic Messages API |
| `POST` | `/v1/embeddings` | Embedding models |
| `POST` | `/v1/rerank` | Rerankers |
| `POST` | `/v1/systemone` | Typed decisions (decision or chat models) |
| `GET` | `/v1/models` | Lists aliases and `<model>:<profile>` IDs |
| `GET` | `/v1/models/{model_id}` | One model |
| `POST` | `/v1/audio/transcriptions` | STT; diarized JSON when supported |
| `POST` | `/tokenize`, `/detokenize` | Also under `/v1` |

OpenAPI: `GET /openapi.json`, Swagger at `GET /docs`.

## Chat example

```bash
curl http://127.0.0.1:8000/v1/chat/completions \
  -H "Authorization: Bearer $OMLX_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "Qwen3-8B-4bit",
    "messages": [{"role": "user", "content": "Hello"}],
    "stream": true,
    "stream_options": {"include_usage": true}
  }'
```

Vision inputs accept image base64 or URL. Some VLMs accept video as base64 `video_url` / `input_video`. Model aliases from per-model settings appear in `/v1/models`; requests accept both alias and directory name. Exposed profiles appear as `<model>:<profile>` (or `<alias>:<profile>`).

## Useful request options

- `stream_options.include_usage` — streaming usage stats.
- `return_progress` — llama.cpp-style prefill progress events.
- Anthropic adaptive thinking on `/v1/messages` where supported.
- Tool calling: pass `tools` when the model's chat template supports them. Formats vary by family (JSON `<tool_call>`, Qwen XML, Gemma, GLM, MiniMax, Mistral, Kimi, …).
- Structured output: `response_format` / grammars. Bare JSON/EBNF/regex constrains from the first token (ignores `thinking_budget` unless a compatible `reasoning_parser` is set).
- `X-oMLX-Cache-Store: off` — reuse cached prefixes but do not store this request's prompt/output.
- Response header `X-oMLX-Request-ID` — match a request in admin `activity` while it waits or prefills.

## Transcription with speaker labels

```bash
curl http://127.0.0.1:8000/v1/audio/transcriptions \
  -H "Authorization: Bearer $OMLX_API_KEY" \
  -F "file=@meeting.wav" \
  -F "model=$MODEL_ID" \
  -F "response_format=diarized_json" \
  -F "chunking_strategy=auto"
```

Streaming is not supported for this path. Models without timed speaker labels return HTTP 400.

## Client tips

- Prefer the real context window oMLX reports; do not invent scaled token counts for auto-compact.
- Keep long prefills alive with SSE; oMLX keepalive modes are `chunk` (default), `comment`, or `off` (`--sse-keepalive-mode`).
- Point OpenAI SDKs at `base_url=http://127.0.0.1:8000/v1` and the local API key.
