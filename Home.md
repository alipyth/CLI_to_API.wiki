<p align="center"><img src="https://raw.githubusercontent.com/alipyth/CLI_to_API/main/docs/assets/banner.svg" alt="CLI to API" width="100%"></p>

# Welcome to the CLI → API wiki

**cli2api** turns the AI command-line tools on your machine (Claude Code, Codex, Gemini, Antigravity, OpenCode, Cline, Ollama...) into an **OpenAI-compatible HTTP API**. Any app, script, bot or no-code tool that can talk to OpenAI can now talk to *your* CLI.

```text
Your app ──HTTP──▶ cli2api ──stdin──▶ claude -p / codex exec / gemini / agy / ...
         ◀─JSON/SSE─        ◀─stdout─
```

> 🇮🇷 راهنمای فارسی: **[Persian Guide / راهنمای فارسی](Persian-Guide)**

---

## 🧭 Start here

| I want to... | Read |
|---|---|
| Install it and send my first request | [Installation](Installation) → [Quick Start](Quick-Start) |
| Set up a specific CLI (login, flags, models) | [Supported CLIs](Supported-CLIs) |
| Plug it into Open WebUI, LangChain, n8n, VS Code... | [Integrations](Integrations) |
| Give an endpoint to my app, team or friends | [Sharing Your Endpoint](Sharing-Your-Endpoint) |
| Keep it running in the background / on boot | [Running as a Service](Running-as-a-Service) |
| Run it in a container | [Docker](Docker) |
| Turn my own script into an API | [Adding a Custom CLI](Adding-a-Custom-CLI) |
| Tune ports, keys, timeouts, aliases | [Configuration](Configuration) |
| See every endpoint and field | [API Reference](API-Reference) |
| Understand the risks | [Security](Security) |
| Fix a problem | [Troubleshooting](Troubleshooting) · [FAQ](FAQ) |

## ⚡ 30-second version

```bash
pip install git+https://github.com/alipyth/CLI_to_API.git
cli2api detect      # which CLIs did it find?
cli2api serve       # → http://localhost:8787/v1
```

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:8787/v1", api_key="unused")
print(client.chat.completions.create(
    model="claude",
    messages=[{"role": "user", "content": "Hello!"}],
).choices[0].message.content)
```

## 🗺️ How a request flows

```mermaid
flowchart LR
    A[Client<br/>OpenAI SDK / curl / app] -->|POST /v1/chat/completions| B{API key valid?}
    B -- no --> X[401]
    B -- yes --> C[Resolve model<br/>alias → provider/sub-model]
    C --> D[Flatten messages<br/>into one prompt]
    D --> E[Spawn CLI<br/>no shell · prompt via stdin]
    E --> F{stream?}
    F -- yes --> G[SSE chunks as stdout arrives]
    F -- no --> H[Collect output]
    H --> I{JSON mode?}
    I -- yes --> J[Extract + repair JSON]
    I -- no --> K[Return text]
```

## 📦 Project links

- Source code & README: <https://github.com/alipyth/CLI_to_API>
- Issues / feature requests: <https://github.com/alipyth/CLI_to_API/issues>
- Example config: [`cli2api.example.toml`](https://github.com/alipyth/CLI_to_API/blob/main/cli2api.example.toml)
- Examples folder: [`examples/`](https://github.com/alipyth/CLI_to_API/tree/main/examples)
