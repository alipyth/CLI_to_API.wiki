# Supported CLIs

cli2api ships with **presets** for popular AI CLIs. A preset is only offered when its binary is found (`cli2api detect`). Any preset can be changed or disabled, and any other tool can be added. See [Adding a Custom CLI](Adding-a-Custom-CLI).

> ⚠️ CLI flags change between releases. If a preset stops working after you update a CLI, run the CLI's `--help`, then override `command` in `cli2api.toml`. PRs that update presets are very welcome.

## Overview

| Model id | Tool | Prompt via | Sub-model example | Status |
|---|---|---|---|---|
| `claude` | Claude Code | stdin | `claude/sonnet` | ✅ tested |
| `codex` | OpenAI Codex CLI | stdin | `codex/gpt-5` | ✅ tested |
| `agy` | Antigravity CLI | argument | `agy/<model>` | ✅ tested |
| `gemini` | Gemini CLI | stdin | `gemini/gemini-2.5-pro` | preset |
| `opencode` | OpenCode | argument | `opencode/anthropic/claude-sonnet-4` | preset |
| `cline` | Cline CLI | argument | `cline/<model>` | preset |
| `cursor` | Cursor Agent | argument | `cursor/<model>` | preset |
| `copilot` | GitHub Copilot CLI | argument | `copilot/<model>` | preset |
| `qwen` | Qwen Code | stdin | `qwen/<model>` | preset |
| `kimi` | Kimi CLI | argument | `kimi/<model>` | preset (see note) |
| `ollama-cli` | Ollama via `ollama run` | stdin | `ollama-cli/llama3.1` | preset |
| `ollama` | Ollama HTTP API | HTTP | `ollama/qwen2.5` | ✅ tested |

**Tested** means verified end-to-end with cli2api. **Preset** means the command was built from the tool's documentation. Please report whether it works for you.

---

## Claude Code — `claude`

**Install:** follow the official guide at <https://docs.anthropic.com/en/docs/claude-code>. The npm package is `@anthropic-ai/claude-code`.

**Log in:** run `claude` once and sign in. For servers and Docker, create a long-lived token:

```bash
claude setup-token          # prints a token
export CLAUDE_CODE_OAUTH_TOKEN=...   # give this to cli2api's environment
```

An `ANTHROPIC_API_KEY` works too.

**Command used:** `claude -p --output-format text` (prompt on stdin)

**Models:** `claude/sonnet`, `claude/opus`, `claude/haiku`, or a full model name.

**Tips:**
- Claude Code is an agent and can use tools in print mode. To keep it to plain answers, limit the turns:
  ```toml
  [providers.claude]
  command = ["claude", "-p", "--output-format", "text", "--max-turns", "1"]
  ```
- It runs inside cli2api's workdir (`~/.cli2api/workspace`), not in your projects.

---

## OpenAI Codex CLI — `codex`

**Install:** `npm install -g @openai/codex` (see <https://github.com/openai/codex>)

**Log in:** `codex login` (ChatGPT account) or set `OPENAI_API_KEY`.

**Command used:** `codex exec --skip-git-repo-check -` (`-` = read the prompt from stdin)

**Models:** `codex/<model>` adds `-m <model>`.

**Tips:**
- Codex prints a progress log on stderr. cli2api only returns stdout, which is the final answer.
- If you get `model ... is not supported when using Codex with a ChatGPT account`, the default model in `~/.codex/config.toml` isn't available on your plan. Either fix `model = "..."` there or request a supported model explicitly, e.g. `codex/gpt-5`.
- `exec` runs in a read-only sandbox by default, which is what you want for an API.

---

## Antigravity CLI — `agy`

**Install & log in:** install the Antigravity CLI and sign in once by running `agy`.

**Command used:** `agy --disable-slash-commands --output-format text -p "<prompt>"`

`agy` needs the prompt as the value of `-p`, so this preset uses `prompt_mode = "arg"`. `--disable-slash-commands` stops prompts that start with `/` from being treated as commands.

**Models:** `agy/<model>` adds `--model <model>`.

**Tip:** `agy` also has `--print-timeout` and `--effort`. Add them to the command if needed:

```toml
[providers.agy]
command = ["agy", "--disable-slash-commands", "--output-format", "text", "--effort", "low", "-p", "{prompt}"]
```

---

## Gemini CLI — `gemini`

**Install:** `npm install -g @google/gemini-cli` (see <https://github.com/google-gemini/gemini-cli>)

**Log in:** run `gemini` once and choose Google login, or set `GEMINI_API_KEY`.

**Command used:** `gemini` with the prompt on stdin. Piped input runs it non-interactively.

**Models:** `gemini/gemini-2.5-pro`, `gemini/gemini-2.5-flash` (adds `-m`).

**If your version needs `-p`:**

```toml
[providers.gemini]
command = ["gemini", "-p", "{prompt}"]
prompt_mode = "arg"
```

---

## OpenCode — `opencode`

**Install:** `npm install -g opencode-ai` or see <https://opencode.ai>

**Log in:** `opencode auth login`, then choose your provider.

**Command used:** `opencode run "<prompt>"`

**Models:** OpenCode models are `provider/model`, so the full id has two slashes: `opencode/anthropic/claude-sonnet-4`, `opencode/openai/gpt-5`.

---

## Cline CLI — `cline`

**Install:** `npm install -g cline` (see <https://docs.cline.bot/cline-cli>)

**Set up:** run `cline` once in a terminal to sign in and choose a provider/model.

**Command used:** `cline "<prompt>"`. Cline switches to headless mode when its output isn't a terminal, which is always the case under cli2api.

**Caution:** don't add `-y`/`--yolo` unless you really want Cline to act on files without asking.

---

## Cursor Agent — `cursor`

**Install & log in:** install the Cursor CLI from Cursor's docs, then run `cursor-agent login`.

**Command used:** `cursor-agent -p --output-format text "<prompt>"`

**Note:** some versions install the binary as `agent` instead of `cursor-agent`. If `detect` says *not found*, override it:

```toml
[providers.cursor]
command = ["agent", "-p", "--output-format", "text", "{prompt}"]
```

---

## GitHub Copilot CLI — `copilot`

**Install:** `npm install -g @github/copilot`

**Log in:** run `copilot` and use `/login`.

**Command used:** `copilot -p "<prompt>"`

---

## Qwen Code — `qwen`

**Install:** `npm install -g @qwen-code/qwen-code`

**Log in:** run `qwen` once.

**Command used:** `qwen` with the prompt on stdin (same style as Gemini CLI).

---

## Kimi CLI — `kimi`

**Install:** `uv tool install kimi-cli`

**Command used:** `kimi --print --output-format text --command "<prompt>"`

**Windows note:** some Kimi CLI versions import the Unix-only `termios` module and crash on native Windows (`ModuleNotFoundError: No module named 'termios'`). Run cli2api inside **WSL** for Kimi, or disable the preset:

```toml
[providers.kimi]
enabled = false
```

---

## Ollama — `ollama` and `ollama-cli`

**Install:** <https://ollama.com>, then download a model:

```bash
ollama pull llama3.1
```

There are two ways to use Ollama:

| | `ollama` (HTTP) | `ollama-cli` |
|---|---|---|
| How | calls `http://localhost:11434/api/chat` | runs `ollama run <model>` |
| Model list | every pulled model appears in `/v1/models` as `ollama/<name>` | default `llama3.1` |
| JSON mode | native (`format: json`) | prompt-based |
| Recommended | ✅ | only if the HTTP API isn't available |

Point it to another host with `OLLAMA_HOST=http://192.168.1.50:11434`.

> ⚠️ If you ask `ollama-cli` for a model you haven't pulled, Ollama starts **downloading** it and the request waits until the timeout. Pull models first.

---

## Not listed?

Anything that takes a prompt and prints an answer works: Aider, LM Studio, llama.cpp, your own Python script... See **[Adding a Custom CLI](Adding-a-Custom-CLI)**.
