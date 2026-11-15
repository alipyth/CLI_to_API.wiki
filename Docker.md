# Docker

Docker is **optional**. Use it when you want a clean, isolated install on a server.

```mermaid
flowchart LR
    subgraph Host
      O[Ollama :11434]
      C1[~/.claude]
      C2[~/.codex]
      C3[~/.gemini]
    end
    subgraph Container[cli2api container]
      S[cli2api :8787]
      N[npm CLIs<br/>claude · gemini · codex · opencode]
    end
    C1 & C2 & C3 -. mounted .-> N
    S --> N
    S -- host.docker.internal --> O
    U[Clients] -->|:8787| S
```

## Quick start

```bash
git clone https://github.com/alipyth/CLI_to_API.git
cd CLI_to_API
cp .env.example .env            # set CLI2API_API_KEY!
docker compose up -d --build
curl http://localhost:8787/health
```

Inside the container cli2api listens on `0.0.0.0`, so **always set an API key**.

## What's in the image

| Layer | Details |
|---|---|
| Base | `node:22-bookworm-slim` |
| Python | Debian `python3` + venv in `/opt/venv` |
| CLIs | `@anthropic-ai/claude-code @google/gemini-cli @openai/codex opencode-ai` (build arg `NPM_CLIS`) |
| User | unprivileged `node` (uid 1000), home `/home/node` |
| Init | `tini` (clean shutdown, no zombie processes) |
| Health | `HEALTHCHECK` on `/health` |

Pick your own CLIs, or none (for Ollama/OpenAI-type providers only):

```bash
docker build --build-arg NPM_CLIS="@anthropic-ai/claude-code @openai/codex" -t cli2api .
docker build --build-arg NPM_CLIS="" -t cli2api .
```

## Giving the CLIs credentials

Choose **one** method per CLI.

### A) Mount the logins you already have (default)

`docker-compose.yml` mounts:

```yaml
volumes:
  - ${HOME:-~}/.claude:/home/node/.claude
  - ${HOME:-~}/.gemini:/home/node/.gemini
  - ${HOME:-~}/.codex:/home/node/.codex
```

On Windows with Docker Desktop, set `HOME` or write the paths out, e.g. `C:/Users/<you>/.claude:/home/node/.claude`.

> On **macOS**, Claude Code keeps its credentials in the Keychain, not in `~/.claude`. Use method B.

### B) Tokens and keys in `.env`

```dotenv
CLAUDE_CODE_OAUTH_TOKEN=...     # from: claude setup-token
ANTHROPIC_API_KEY=...
OPENAI_API_KEY=...
GEMINI_API_KEY=...
```

### C) Log in inside the container

```bash
docker compose exec -it cli2api claude      # sign in interactively
```

Mount a volume on the credential folder so the login survives rebuilds.

## Using a config file

```yaml
volumes:
  - ./cli2api.toml:/app/cli2api.toml:ro
```

The working directory is `/app`, so the file is picked up automatically.

## Reaching Ollama on the host

Already configured: `OLLAMA_HOST=http://host.docker.internal:11434` plus `extra_hosts: host-gateway`. On Linux, Ollama must listen on more than localhost:

```bash
sudo systemctl edit ollama   # add: Environment="OLLAMA_HOST=0.0.0.0"
```

## Useful commands

```bash
docker compose logs -f
docker compose exec cli2api cli2api detect
docker compose exec cli2api cli2api ask -m claude "hello"
docker compose down
```

## Plain `docker run`

```bash
docker build -t cli2api .
docker run -d --name cli2api -p 8787:8787 \
  -e CLI2API_API_KEY=sk-change-me \
  -e CLAUDE_CODE_OAUTH_TOKEN=... \
  --add-host host.docker.internal:host-gateway \
  --restart unless-stopped \
  cli2api
```
