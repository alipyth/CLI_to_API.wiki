# FAQ

### Is this an official tool from Anthropic, OpenAI, Google...?
No. cli2api is an independent open-source project. It runs the official CLIs you installed yourself and adds an HTTP layer on top.

### Does it need my API keys?
Not for CLIs. They use whatever login they already have (subscription or key). cli2api only needs its *own* optional key to protect the endpoint.

### Is it allowed to use my subscription this way?
It depends on your provider's terms. Personal automation on your own machine is usually the intended use. Sharing access with other people, reselling, or very high volume may not be allowed. Check the terms of each service. For products with many users, use official API keys.

### Which endpoints are supported?
`/v1/chat/completions` (with streaming and JSON mode), `/v1/models`, plus the extras `/v1/run`, `/v1/providers` and `/health`.

**Not supported:** embeddings, images, audio, the Responses API (`/v1/responses`), legacy `/v1/completions`, Assistants. To use embeddings, point that part of your app at Ollama or a real API.

### Does function/tool calling work?
No. CLIs return plain text. You can ask for JSON (JSON mode) and handle "tool calls" in your own code. The agent CLIs do use *their own* tools internally, but those aren't exposed through the API.

### Does it remember the conversation?
Each request is independent, as with the OpenAI API. Your client sends the history in `messages`, and cli2api renders all of it into the prompt.

### Can I send images?
Not yet. Image parts are replaced with a note saying images are omitted.

### Why is the first token slow?
Every request starts a fresh CLI process, which has to boot, load its config, and connect. Expect 2–10 s before the first token, depending on the CLI. For low latency, use the `ollama` or `openai` provider types, which talk HTTP to a server that is already running.

### How many requests can it handle?
As many as your machine and your plan's rate limits allow. `max_concurrency` (default 4) caps parallel processes, and the rest wait in a queue. It's ideal for personal tools, internal apps, prototypes and automations, not for thousands of concurrent users.

### Can I run several CLIs at once?
Yes. Each request picks its CLI through `model`. [`examples/08_compare_clis.py`](https://github.com/alipyth/CLI_to_API/blob/main/examples/08_compare_clis.py) asks all of them in parallel.

### Are token counts accurate?
No. `usage` is estimated at about 4 characters per token, because CLIs don't report usage in text mode.

### Does `temperature` work?
Only for `ollama` and `openai` providers. CLIs ignore it.

### Does it work on Windows?
Yes. It was developed and tested on Windows 11, and also runs on macOS and Linux. npm `.cmd` shims are handled safely.

### Does it collect any data?
No. There's no telemetry. Requests go only to the CLI you choose, and on from there to that CLI's provider.

### How is this different from LiteLLM / OpenRouter?
They route to cloud **APIs** using API keys. cli2api routes to **CLI programs on your machine** using your existing logins, and it can also proxy APIs if you want one endpoint for everything.

### Can I add a CLI that isn't listed?
Yes, with a few lines of config. See [Adding a Custom CLI](Adding-a-Custom-CLI).
