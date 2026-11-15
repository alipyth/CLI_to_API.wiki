# Installation

cli2api is a small Python package. It doesn't need Docker, a database, or any cloud account. It only needs the CLIs you already use.

## Requirements

| | Minimum | Check with |
|---|---|---|
| Python | 3.10 | `python --version` |
| At least one AI CLI | installed **and logged in** | e.g. `claude --version`, then run `claude` once |
| OS | Windows 10/11, macOS, Linux | — |

> 💡 Always run your CLI by hand once before using cli2api. Most "it doesn't work" reports come from a CLI that is waiting for a first-time login, a license prompt, or a model download.

## Option 1: one-click scripts (recommended for beginners)

```bash
git clone https://github.com/alipyth/CLI_to_API.git
cd CLI_to_API
```

| Windows | macOS / Linux |
|---|---|
| Double-click **`start.bat`** (or run it in a terminal) | `./start.sh` |

What the script does:

```mermaid
flowchart LR
    A[start script] --> B{.venv exists?}
    B -- no --> C[python -m venv .venv]
    B -- yes --> D[activate .venv]
    C --> D --> E[pip install -e .] --> F[cli2api detect] --> G[cli2api serve]
```

Extra arguments are passed through to `cli2api serve`:

```bash
./start.sh --port 9000 --api-key my-secret
start.bat --host 0.0.0.0 --api-key my-secret
```

## Option 2: pip / pipx

```bash
# in a virtualenv
pip install git+https://github.com/alipyth/CLI_to_API.git

# or isolated, available everywhere
pipx install git+https://github.com/alipyth/CLI_to_API.git
```

Then:

```bash
cli2api --version
cli2api detect
cli2api serve
```

You can also run it as a module: `python -m cli2api serve`.

## Option 3: from source (for contributors)

```bash
git clone https://github.com/alipyth/CLI_to_API.git
cd CLI_to_API
python -m venv .venv
# Windows: .venv\Scripts\activate    macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## Option 4: Docker

See the **[Docker](Docker)** page.

## Verify the installation

```bash
cli2api detect
```

```text
  PROVIDER     TYPE    STATUS         PATH / URL
✓ claude       cli     installed      ~/.local/bin/claude
✓ codex        cli     installed      /usr/local/bin/codex
✗ gemini       cli     not found      gemini
• ollama       ollama  http           http://localhost:11434
```

- ✓ = found and usable
- ✗ = not on PATH (install it, or set an absolute path in the [config](Configuration))
- • = HTTP backend (reachable or not is checked per request)

Then send one prompt without starting a server:

```bash
cli2api ask -m claude "Reply with exactly: OK"
```

If that prints `OK`, you're ready for the **[Quick Start](Quick-Start)**.

## Updating

```bash
pip install --upgrade --force-reinstall git+https://github.com/alipyth/CLI_to_API.git
# or, in a cloned folder:
git pull && pip install -e .
```

## Uninstalling

```bash
pip uninstall cli2api
```

cli2api writes to only one place: its working folder `~/.cli2api/` (it's created for the CLIs to run in). Delete it if you want.
