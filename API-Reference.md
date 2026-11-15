# API Reference

Base URL: `http://<host>:<port>` (default `http://localhost:8787`). There is also interactive Swagger at **`/docs`** and OpenAPI JSON at **`/openapi.json`**.

## Authentication

Required only when `api_key`/`api_keys` is configured. Use either header:

```http
Authorization: Bearer <key>
x-api-key: <key>
```

| Endpoint | Auth |
|---|---|
| `GET /health`, `GET /` | never |
| everything under `/v1` | when keys are configured |

## Model naming

```text
<provider>                 claude
<provider>/<sub-model>     claude/opus · ollama/qwen2.5 · opencode/openai/gpt-5
<alias>                    gpt-4o   (see [aliases] in the config)
(empty)                    default_provider, else the first installed CLI
```

Sub-model names must match `^[A-Za-z0-9][A-Za-z0-9._:/@+-]{0,127}$`, so they can't start with `-`.

---

## `POST /v1/chat/completions`

OpenAI-compatible.

### Request

| Field | Type | Notes |
|---|---|---|
| `model` | string | see naming above |
| `messages` | array | `{role, content}`. `content` may be a string or an array of `{type:"text", text}` parts |
| `stream` | bool | Server-Sent Events when `true` |
| `response_format` | object | `{"type":"json_object"}` or `{"type":"json_schema","json_schema":{"schema":{...}}}` |
| `temperature`, `max_tokens` | number | forwarded to `ollama`/`openai` providers; ignored by CLIs |
| `timeout` | number | **extension**: per-request timeout in seconds |

Other OpenAI fields are accepted and ignored. Image parts are replaced by a placeholder, because CLIs are text-only here.

### Response (non-streaming)

```json
{
  "id": "chatcmpl-3f0c...",
  "object": "chat.completion",
  "created": 1767225600,
  "model": "claude",
  "choices": [
    {"index": 0, "message": {"role": "assistant", "content": "..."}, "finish_reason": "stop"}
  ],
  "usage": {"prompt_tokens": 12, "completion_tokens": 40, "total_tokens": 52}
}
```

`usage` is estimated at about 4 characters per token.

### Response (streaming)

```text
data: {"id":"chatcmpl-...","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"role":"assistant","content":""},"finish_reason":null}]}

data: {"id":"chatcmpl-...","object":"chat.completion.chunk","choices":[{"index":0,"delta":{"content":"Hello"},"finish_reason":null}]}

data: {"id":"chatcmpl-...","object":"chat.completion.chunk","choices":[{"index":0,"delta":{},"finish_reason":"stop"}]}

data: [DONE]
```

- Errors that happen **before** the first output (CLI missing, bad model, immediate crash) come back as a normal HTTP error.
- Errors that happen **mid-stream** come as `data: {"error": {...}}` followed by `[DONE]`.
- In JSON mode the stream is buffered and sent as **one** chunk, because the JSON has to be validated as a whole.
- If the client disconnects, the CLI process is killed.

## `POST /v1/run`

A simpler alternative.

```json
{ "prompt": "text", "model": "claude", "json": false, "timeout": 120 }
```

Only `prompt` is required.

```json
{ "model": "claude", "output": "raw text", "json": {"...": "..."}, "duration_ms": 4210 }
```

`json` is only present when you asked for `"json": true`.

## `GET /v1/models`

```json
{
  "object": "list",
  "data": [
    {"object": "model", "id": "claude", "owned_by": "local-cli", "label": "Claude Code", "created": 1767225600},
    {"object": "model", "id": "ollama/llama3.1:latest", "owned_by": "ollama", "created": 1767225600},
    {"object": "model", "id": "gpt-4o", "owned_by": "alias", "label": "alias of claude", "created": 1767225600}
  ]
}
```

Only **installed** CLIs are listed. Ollama models are listed when Ollama is reachable.

## `GET /v1/providers`

All configured providers, including the ones that aren't installed:

```json
{"object": "list", "data": [
  {"id": "claude", "type": "cli", "label": "Claude Code", "installed": true,
   "path": "/home/me/.local/bin/claude", "command": ["claude","-p","--output-format","text"],
   "prompt_mode": "stdin", "supports_model_selection": true}
]}
```

## `GET /health`

```json
{"status": "ok", "version": "0.1.0", "providers": ["claude", "codex", "ollama"]}
```

## Errors

Same shape as OpenAI:

```json
{"error": {"message": "CLI timed out after 300s", "type": "cli2api_error", "code": 504}}
```

| Code | Meaning |
|---|---|
| `400` | bad request: invalid model name, empty messages, provider doesn't support sub-models |
| `401` | missing or wrong API key |
| `404` | unknown model/provider |
| `422` | request body doesn't match the schema |
| `500` | unsafe configuration refused (e.g. `arg` mode with a non-npm `.cmd`) |
| `502` | the CLI failed (non-zero exit), or JSON mode got invalid JSON |
| `503` | CLI not installed, or Ollama/upstream unreachable |
| `504` | timeout |

## Command-line interface

```text
cli2api [-c CONFIG] serve  [--host H] [--port P] [--api-key K] [--log-level L]
cli2api [-c CONFIG] detect [--json]
cli2api [-c CONFIG] ask    [-m MODEL] [--json] [PROMPT ...]   # reads stdin if no prompt
cli2api init [PATH] [--force]
cli2api --version
```

`cli2api` with no subcommand runs `serve`.
