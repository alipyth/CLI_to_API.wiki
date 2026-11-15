# Configuration

Everything is optional. cli2api works with no config at all.

## Where settings come from

Sources are layered. Later sources override earlier ones:

```mermaid
flowchart LR
    A[Built-in defaults<br/>& CLI presets] --> B[cli2api.toml] --> C[CLI2API_* env vars] --> D[command-line flags]
```

The config file is looked up in this order:

1. `cli2api -c path/to/file.toml ...`
2. the `CLI2API_CONFIG` environment variable
3. `./cli2api.toml` in the current directory

Create a commented starter file:

```bash
cli2api init               # ./cli2api.toml
cli2api init my.toml --force
```

A full example: [`cli2api.example.toml`](https://github.com/alipyth/CLI_to_API/blob/main/cli2api.example.toml)

## `[server]`

| Key | Env var | Flag | Default | Notes |
|---|---|---|---|---|
| `host` | `CLI2API_HOST` | `--host` | `127.0.0.1` | `0.0.0.0` = all interfaces |
| `port` | `CLI2API_PORT` | `--port` | `8787` | |
| `api_key` | `CLI2API_API_KEY` | `--api-key` | — | one key |
| `api_keys` | `CLI2API_API_KEYS` (comma-separated) | — | `[]` | more keys |
| `max_concurrency` | `CLI2API_MAX_CONCURRENCY` | — | `4` | parallel CLI processes |
| `timeout` | `CLI2API_TIMEOUT` | — | `300` | seconds |
| `default_provider` | `CLI2API_DEFAULT_PROVIDER` | — | first installed CLI | used when `model` is empty |
| `workdir` | `CLI2API_WORKDIR` | — | `~/.cli2api/workspace` | cwd of the CLIs |
| `cors_origins` | `CLI2API_CORS_ORIGINS` (comma-separated) | — | `[]` | browser access |

If **any** key is set (`api_key` or `api_keys`), every endpoint except `/health` and `/` requires one.

## `[aliases]`

Rename or remap model names:

```toml
[aliases]
"gpt-4o"      = "claude"
"gpt-4o-mini" = "claude/haiku"
"local"       = "ollama/qwen2.5"
```

Aliases show up in `/v1/models`.

## `[providers.<id>]`

Each block either **overrides a built-in preset** (same id) or **creates a new provider**.

```toml
# override one field of a preset; the rest stays as built in
[providers.claude]
timeout = 120

# disable a preset
[providers.kimi]
enabled = false

# new provider
[providers.summarizer]
label = "Summarizer script"
command = ["python", "summarize.py"]
```

### Provider keys

| Key | Type | Default | Description |
|---|---|---|---|
| `type` | `"cli"` \| `"ollama"` \| `"openai"` | `cli` | backend kind |
| `label` | string | id | display name |
| `description` | string | — | shown in `/v1/providers` |
| `enabled` | bool | `true` | `false` removes it |
| `command` | list or string | — | argv template (`cli` only) |
| `prompt_mode` | `"stdin"` \| `"arg"` | `stdin` | how the prompt is delivered |
| `model_args` | list or string | `[]` | appended for `id/<model>` requests |
| `default_model` | string | — | fills `{model}` when none is requested |
| `env` | table | `{}` | extra environment variables |
| `cwd` | string | server `workdir` | working directory |
| `timeout` | number | server `timeout` | per-provider timeout |
| `strip_ansi` | bool | `true` | remove terminal color codes |
| `base_url` | string | — | `ollama` / `openai` types |
| `api_key` | string | — | `openai` type upstream key |

### Placeholders

| Placeholder | Replaced with |
|---|---|
| `{prompt}` | the full prompt (forces `arg` mode) |
| `{model}` | the requested sub-model, else `default_model` |

### Proxying an OpenAI-compatible server

```toml
[providers.lmstudio]
type = "openai"
base_url = "http://localhost:1234/v1"
default_model = "qwen2.5-7b-instruct"

[providers.openrouter]
type = "openai"
base_url = "https://openrouter.ai/api/v1"
api_key = "sk-or-..."
# use as: openrouter/meta-llama/llama-3.1-70b-instruct
```

### Turn off all presets

```toml
use_builtin_providers = false   # top level, before any [section]

[providers.only-this-one]
command = ["my-tool"]
```

## Environment-only setup (no file)

```bash
export CLI2API_HOST=0.0.0.0
export CLI2API_API_KEYS="sk-one,sk-two"
export CLI2API_DEFAULT_PROVIDER=claude
export CLI2API_MAX_CONCURRENCY=2
export OLLAMA_HOST=http://192.168.1.50:11434
cli2api serve
```
