# Troubleshooting

## First: isolate the problem

```mermaid
flowchart TD
    A[Request fails] --> B{cli2api detect<br/>shows ✓ ?}
    B -- no --> B1[CLI not on PATH<br/>→ install / absolute path]
    B -- yes --> C{Command works by hand<br/>in a terminal?}
    C -- no --> C1[Fix the CLI itself:<br/>login, model, version]
    C -- yes --> D{cli2api ask -m X 'hi'<br/>works?}
    D -- no --> D1[Preset flags don't match<br/>your version → override command]
    D -- yes --> E[Server / network / client issue<br/>→ key, host, firewall, base_url]
```

To run the exact command cli2api uses, look at `command` in `cli2api detect --json` and run it yourself, with the prompt piped in:

```bash
echo "hello" | claude -p --output-format text
```

## Common errors

### `503 'xyz' is not installed or not on PATH`
- Run `cli2api detect`.
- The server may have a different `PATH` than your terminal (services, Docker, IDE terminals). Use an absolute path:
  ```toml
  [providers.claude]
  command = ["/home/me/.local/bin/claude", "-p", "--output-format", "text"]
  ```
- cli2api also looks in `~/.local/bin`, `~/.npm-global/bin`, `~/.bun/bin`, `/usr/local/bin`, `/opt/homebrew/bin` and, on Windows, `%APPDATA%\npm` and the default Ollama/Codex/Antigravity folders.

### `502 CLI exited with code 1: ...`
The error includes the CLI's stderr. Typical causes:

| stderr contains | Fix |
|---|---|
| `login`, `unauthorized`, `401`, `not authenticated` | Run the CLI by hand and log in (as the same OS user that runs cli2api). |
| `model ... is not supported`, `model_not_found` | Choose an available model: `codex/<model>`, or fix the CLI's own config (e.g. `~/.codex/config.toml`). |
| `flag needs an argument`, `unknown option` | Your CLI version has different flags. Override `command`. |
| `rate limit`, `429`, `quota` | Your plan's limit. Lower `max_concurrency` and wait. |
| `No module named 'termios'` (Kimi on Windows) | Run in WSL, or disable the preset. |

### `504 CLI timed out after ...s`
- The CLI is waiting for something: a first-run prompt, a permission question, a **model download** (`ollama run` with a model you haven't pulled).
- Or the answer really is slow. Raise `timeout` globally, per provider, or per request (`"timeout": 600`).

### `400 provider 'x' does not support selecting a model`
You sent `x/<model>` but the preset has no `model_args`. Add them:

```toml
[providers.x]
model_args = ["--model", "{model}"]
```

### `401 invalid or missing API key`
- Send `Authorization: Bearer <key>` (note the space) or `x-api-key: <key>`.
- With the OpenAI SDK, the key goes in `api_key=`.
- The playground has a key field at the top.

### `502 model did not return valid JSON`
- Some CLIs add commentary. Try a more explicit prompt or another model.
- Turn off JSON mode and parse the output yourself.

### `500 refusing to pass the prompt as an argument to the batch file`
Windows only: a `.cmd`/`.bat` that isn't an npm shim, in `arg` mode. Use `prompt_mode = "stdin"` or point to the real `.exe`.

## Output problems

| Symptom | Fix |
|---|---|
| Strange `[0m`-style characters | `strip_ansi = true` (default). Also add the CLI's `--no-color` flag if it has one. |
| Spinner or progress text in the answer | The CLI writes progress to stdout. Look for a `--quiet`, `--output-format text` or similar flag. |
| Garbled non-English text on Windows | cli2api sets `PYTHONUTF8=1` for children. For other tools, enable UTF-8 in Windows: Settings → Time & language → Language & region → Administrative language settings → "Beta: Use Unicode UTF-8". |
| Streaming arrives all at once | The CLI buffers its output (normal for some tools). Behind nginx, set `proxy_buffering off`. |

## Network problems

| Symptom | Fix |
|---|---|
| Works on `localhost`, not from another device | Start with `--host 0.0.0.0` and open the firewall port. See [Sharing Your Endpoint](Sharing-Your-Endpoint). |
| Docker container can't reach Ollama | Use `host.docker.internal`, and make Ollama listen on `0.0.0.0` (Linux). |
| `Address already in use` | Another program uses port 8787. Run `cli2api serve --port 8790`. |

## Still stuck?

Open an issue with:

1. `cli2api --version` and your OS
2. `cli2api detect --json` (remove any private paths)
3. The full error message
4. Whether the CLI command works by hand

👉 <https://github.com/alipyth/CLI_to_API/issues>
