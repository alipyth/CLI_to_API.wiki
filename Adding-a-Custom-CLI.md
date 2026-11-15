# Adding a Custom CLI

**Any program that reads a prompt and prints an answer can become an API endpoint.** That includes a new AI CLI, a local model runner, a Python script around your own logic, or even a tool that isn't AI at all.

## The contract

```mermaid
flowchart LR
    A[cli2api] -- prompt via stdin<br/>or as an argument --> B[your program]
    B -- answer on stdout --> A
    B -- errors on stderr<br/>+ non-zero exit code --> A
```

| Your program should | Why |
|---|---|
| Read the prompt from **stdin** (or accept it as an argument) | That's how cli2api delivers it. |
| Print the answer to **stdout** | Every stdout byte is streamed to the client. |
| Print logs and progress to **stderr** | stderr is only shown when the program fails. |
| Exit `0` on success, non-zero on failure | Non-zero with no stdout → HTTP `502` including the stderr text. |
| **Never wait for keyboard input** | Otherwise the request hangs until the timeout. |
| Flush output as it goes (optional) | That's what makes streaming smooth. |

## Example 1: a Python script (stdin)

`bots/reverse.py`

```python
import sys
prompt = sys.stdin.read()
print(prompt[::-1])
```

```toml
[providers.reverse]
label = "Reverse bot"
command = ["python", "bots/reverse.py"]
```

```bash
curl localhost:8787/v1/run -H "Content-Type: application/json" -d '{"model":"reverse","prompt":"hello"}'
# {"model":"reverse","output":"olleh",...}
```

## Example 2: a tool that needs the prompt as an argument

```toml
[providers.aider]
label = "Aider"
command = ["aider", "--no-git", "--no-pretty", "--yes-always", "--message", "{prompt}"]
prompt_mode = "arg"
model_args = ["--model", "{model}"]
timeout = 600
```

`{prompt}` is replaced with the whole prompt as **one** argument. No shell is involved, so quotes, `&`, `|` and `$` are passed through literally.

## Example 3: the model in the command itself

```toml
[providers.llamacpp]
command = ["llama-cli", "-m", "/models/{model}.gguf", "-no-cnv", "-p", "{prompt}"]
default_model = "qwen2.5-7b-instruct-q4_k_m"
```

`llamacpp` uses the default model. `llamacpp/mistral-7b` swaps in another file.

## Example 4: streaming from your script

```python
import sys, time
prompt = sys.stdin.read()
for word in f"You said: {prompt}".split():
    print(word, end=" ", flush=True)   # flush → client sees it immediately
    time.sleep(0.1)
```

## Example 5: calling a remote API from a script

You can wrap anything, for example a company-internal service:

```python
import os, sys, requests
r = requests.post("https://internal.example.com/generate",
                  json={"text": sys.stdin.read()},
                  headers={"Authorization": f"Bearer {os.environ['INTERNAL_TOKEN']}"})
print(r.json()["result"])
```

```toml
[providers.internal]
command = ["python", "wrap_internal.py"]
env = { INTERNAL_TOKEN = "..." }
```

## What the prompt looks like

For a single user message, your program receives exactly that text. With a system prompt and history, it receives a transcript:

```text
[Instructions]
You are a helpful assistant.

[Conversation so far]
User: What is 2+2?
Assistant: 4

[Latest user message — reply to this]
And times 3?
```

In JSON mode, a final line asks for a single JSON object.

## Windows notes

- npm tools are `.cmd` shims. cli2api resolves them to `node <script.js>` automatically, so `arg` mode is safe.
- If a `.cmd`/`.bat` file **isn't** an npm shim, `arg` mode is refused, because `cmd.exe` would re-interpret the prompt. Use `prompt_mode = "stdin"` or point `command` at the real `.exe`.
- Use forward slashes or doubled backslashes in TOML paths: `"C:/tools/bot.exe"` or `"C:\\tools\\bot.exe"`.

## Test it

```bash
cli2api detect                     # is it found?
cli2api ask -m reverse "hello"     # does it answer?
```

## Contributing a preset

If it's a public CLI that others use, add it to `BUILTIN_PROVIDERS` in [`cli2api/config.py`](https://github.com/alipyth/CLI_to_API/blob/main/cli2api/config.py), add a row to the README table, and open a PR.
