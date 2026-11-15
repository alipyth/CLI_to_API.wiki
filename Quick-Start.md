# Quick Start

This page takes you from zero to working requests in about five minutes. It assumes you finished [Installation](Installation).

## 1. Start the server

```bash
cli2api serve
```

```text
  cli2api v0.1.0
  Providers : claude, codex, agy, ollama
  API       : http://localhost:8787/v1
  Playground: http://localhost:8787/
  Docs      : http://localhost:8787/docs
```

## 2. Try the playground

Open **http://localhost:8787/** in a browser. Pick a model, type a prompt, and press **Send**. You can switch streaming and JSON mode on or off.

**http://localhost:8787/docs** has interactive Swagger documentation for every endpoint.

## 3. List the models

```bash
curl http://localhost:8787/v1/models
```

The `id` values are what you put in the `model` field: `claude`, `codex`, `gemini`, `agy`, `ollama/llama3.1`, ...

## 4. Send a chat request

```bash
curl http://localhost:8787/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "claude", "messages": [{"role": "user", "content": "Name three planets"}]}'
```

```json
{
  "id": "chatcmpl-...",
  "object": "chat.completion",
  "model": "claude",
  "choices": [{"index": 0, "message": {"role": "assistant", "content": "Mercury, Venus, Earth"}, "finish_reason": "stop"}],
  "usage": {"prompt_tokens": 4, "completion_tokens": 5, "total_tokens": 9}
}
```

> `usage` is an **estimate** (about 4 characters per token). CLIs don't report real token counts.

## 5. Use an SDK

**Python**

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8787/v1", api_key="unused-locally")

reply = client.chat.completions.create(
    model="codex",
    messages=[
        {"role": "system", "content": "Answer like a pirate."},
        {"role": "user", "content": "What is Python?"},
    ],
)
print(reply.choices[0].message.content)
```

**JavaScript**

```js
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "http://localhost:8787/v1", apiKey: "unused-locally" });
const r = await client.chat.completions.create({ model: "claude", messages: [{ role: "user", content: "Hi" }] });
console.log(r.choices[0].message.content);
```

## 6. Streaming

```python
for chunk in client.chat.completions.create(
    model="claude", stream=True,
    messages=[{"role": "user", "content": "Write a limerick"}],
):
    print(chunk.choices[0].delta.content or "", end="", flush=True)
```

## 7. JSON output

```python
import json
r = client.chat.completions.create(
    model="claude",
    response_format={"type": "json_object"},
    messages=[{"role": "user", "content": "Give {\"city\": ..., \"country\": ...} for the capital of Japan"}],
)
print(json.loads(r.choices[0].message.content))  # {'city': 'Tokyo', 'country': 'Japan'}
```

cli2api adds a "JSON only" instruction for you and repairs common mistakes in the answer. If the result still isn't valid JSON, you get HTTP `502` with the raw output in the error message.

## 8. The simple endpoint

If you don't want the OpenAI format at all:

```bash
curl http://localhost:8787/v1/run -H "Content-Type: application/json" \
  -d '{"model": "agy", "prompt": "Summarize the plot of Hamlet in one line"}'
```

```json
{"model": "agy", "output": "A Danish prince ...", "duration_ms": 5230}
```

## 9. Pick a sub-model

Use `provider/sub-model`:

```text
claude/haiku      claude/opus        codex/gpt-5
gemini/gemini-2.5-flash              ollama/qwen2.5
opencode/anthropic/claude-sonnet-4
```

## What next?

- Add an API key and share it → [Sharing Your Endpoint](Sharing-Your-Endpoint)
- Connect Open WebUI, n8n, LangChain → [Integrations](Integrations)
- Keep it running after reboot → [Running as a Service](Running-as-a-Service)
