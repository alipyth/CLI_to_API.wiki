# Integrations

cli2api speaks the OpenAI **Chat Completions** protocol, so most tools only need two settings:

| Setting | Value |
|---|---|
| Base URL | `http://localhost:8787/v1` (or your server/tunnel URL + `/v1`) |
| API key | your cli2api key (any non-empty string if you didn't set one) |
| Model | `claude`, `codex`, `gemini`, `agy`, `ollama/<name>`, or an [alias](Configuration#aliases) |

> Only `/v1/chat/completions` and `/v1/models` are implemented. Features that need other endpoints (embeddings, images, audio, the Responses API, tool/function calling) won't work. See the [FAQ](FAQ).

---

## Python: OpenAI SDK

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8787/v1", api_key="sk-my-cli2api-key")
client.chat.completions.create(model="claude", messages=[{"role": "user", "content": "Hi"}])
```

You can also use environment variables, with no code changes in existing apps:

```bash
export OPENAI_BASE_URL=http://localhost:8787/v1
export OPENAI_API_KEY=sk-my-cli2api-key
```

## JavaScript / TypeScript: OpenAI SDK

```ts
import OpenAI from "openai";
const client = new OpenAI({ baseURL: "http://localhost:8787/v1", apiKey: process.env.CLI2API_KEY });
```

## Vercel AI SDK

```ts
import { createOpenAI } from "@ai-sdk/openai";
import { generateText } from "ai";

const cli = createOpenAI({ baseURL: "http://localhost:8787/v1", apiKey: "sk-my-cli2api-key" });

const { text } = await generateText({
  model: cli.chat("claude"),     // use .chat(): cli2api serves Chat Completions, not the Responses API
  prompt: "Write a tagline for a bakery",
});
```

## LangChain

```python
from langchain_openai import ChatOpenAI
llm = ChatOpenAI(base_url="http://localhost:8787/v1", api_key="sk-...", model="claude")
llm.invoke("Explain vector databases briefly").content
```

## LlamaIndex

```python
from llama_index.llms.openai_like import OpenAILike
llm = OpenAILike(api_base="http://localhost:8787/v1", api_key="sk-...", model="claude", is_chat_model=True)
```

## Open WebUI

1. **Admin Panel → Settings → Connections → OpenAI API → +**
2. URL: `http://host.docker.internal:8787/v1` (when Open WebUI runs in Docker on the same machine) or `http://localhost:8787/v1`
3. Key: your cli2api key
4. Save. Your CLIs appear in the model picker.

## LibreChat

In `librechat.yaml`:

```yaml
endpoints:
  custom:
    - name: "My CLIs"
      apiKey: "sk-my-cli2api-key"
      baseURL: "http://host.docker.internal:8787/v1"
      models:
        default: ["claude", "codex", "gemini"]
        fetch: true
      titleConvo: true
      titleModel: "claude"
```

## n8n

1. Add an **OpenAI Chat Model** node (or the **OpenAI** node).
2. Create a credential with the **API Key** set to your cli2api key and **Base URL** set to `http://<cli2api-host>:8787/v1`.
3. Pick or type the model: `claude`.

## Continue (VS Code / JetBrains)

`config.yaml`:

```yaml
models:
  - name: Claude via CLI
    provider: openai
    model: claude
    apiBase: http://localhost:8787/v1
    apiKey: sk-my-cli2api-key
    roles: [chat, edit]
```

## Any tool with a fixed model list

Some apps only let you choose `gpt-4o`, `gpt-4o-mini` and so on. Map those names with **aliases**:

```toml
[aliases]
"gpt-4o" = "claude"
"gpt-4o-mini" = "claude/haiku"
"gpt-3.5-turbo" = "ollama/llama3.1"
```

## curl / shell scripts

```bash
ask() {
  curl -s http://localhost:8787/v1/run -H "Content-Type: application/json" \
    -d "$(jq -n --arg p "$*" '{model:"claude", prompt:$p}')" | jq -r .output
}
ask "What is the capital of Peru?"
```

## Browser apps (CORS)

To call cli2api directly from a web page, allow its origin:

```toml
[server]
cors_origins = ["http://localhost:3000", "https://myapp.example.com"]
```

> Don't put a cli2api key into public front-end code. Call cli2api from your backend instead, like [`examples/10_your_own_app_backend.py`](https://github.com/alipyth/CLI_to_API/blob/main/examples/10_your_own_app_backend.py) does.
