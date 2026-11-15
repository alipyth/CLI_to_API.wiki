# Sharing Your Endpoint

This is the main use case: **give an app, a teammate, or a friend an API endpoint that is backed by your CLI.**

> ⚠️ **Read your provider's terms first.** Many CLI subscriptions (Claude, ChatGPT, Gemini...) are licensed for *personal* use. Sharing access, reselling, or pushing heavy automated traffic through a personal plan may break the terms of service and get the account limited. For real multi-user products, use each provider's official API keys. You can still use cli2api for that, through a [custom provider](Adding-a-Custom-CLI) or the `openai` provider type.

## Decision map

```mermaid
flowchart TD
    S[Who needs access?] --> A{Only me,<br/>same computer}
    S --> B{Devices on my<br/>home/office network}
    S --> C{People/apps<br/>on the internet}
    A --> A1[Default settings<br/>http://localhost:8787/v1]
    B --> B1[host = 0.0.0.0<br/>+ api_keys<br/>http://192.168.x.x:8787/v1]
    C --> C1{Private group?}
    C1 -- yes --> T[Tailscale<br/>private, no open ports]
    C1 -- no --> P{Have a domain<br/>+ server?}
    P -- yes --> R[Reverse proxy<br/>Caddy / nginx + HTTPS]
    P -- no --> Q[Quick tunnel<br/>cloudflared / ngrok]
```

## Step 1: create one key per consumer

Make random keys:

```bash
python -c "import secrets; print('sk-' + secrets.token_urlsafe(32))"
```

```toml
# cli2api.toml
[server]
host = "0.0.0.0"
api_keys = [
  "sk-website-....",     # my website backend
  "sk-mobile-....",      # mobile app
  "sk-sara-....",        # teammate
]
max_concurrency = 3      # protect your machine & your plan's rate limits
timeout = 180
```

Clients send the key as either header:

```http
Authorization: Bearer sk-website-....
x-api-key: sk-website-....
```

To **revoke** someone, remove their key and restart cli2api.

You can also set keys with environment variables:

```bash
CLI2API_API_KEYS="sk-a,sk-b,sk-c" cli2api serve --host 0.0.0.0
```

## Step 2: choose what each model name means

```toml
default_provider = "claude"      # used when a client sends no model

[aliases]
"gpt-4o"      = "claude"
"gpt-4o-mini" = "claude/haiku"
"fast"        = "ollama/llama3.1"
"smart"       = "claude/opus"
```

Hide providers you don't want to expose:

```toml
[providers.codex]
enabled = false
```

## Step 3: make it reachable

### Local network (LAN)

```bash
cli2api serve --host 0.0.0.0
```

Find your IP (`ipconfig` on Windows, `ip a` or `ifconfig` elsewhere). Clients use `http://192.168.1.20:8787/v1`.

On Windows, allow the port through the firewall (in an admin PowerShell):

```powershell
New-NetFirewallRule -DisplayName "cli2api" -Direction Inbound -Protocol TCP -LocalPort 8787 -Action Allow -Profile Private
```

### Tailscale (best for a private group)

Everyone joins your tailnet. No ports are opened to the internet.

```bash
tailscale serve --bg 8787
# → https://<machine>.<tailnet>.ts.net/v1
```

### Cloudflare quick tunnel (no account needed)

```bash
cloudflared tunnel --url http://localhost:8787
# → https://random-words.trycloudflare.com/v1
```

The URL changes every run. For a permanent hostname, create a named tunnel in your Cloudflare account.

### ngrok

```bash
ngrok http 8787
```

### Your own server + domain (reverse proxy)

**Caddy** (automatic HTTPS, streaming works out of the box):

```caddy
api.example.com {
    reverse_proxy 127.0.0.1:8787
}
```

**nginx** (disable buffering, or streaming breaks):

```nginx
server {
    listen 443 ssl;
    server_name api.example.com;
    # ssl_certificate ...;

    location / {
        proxy_pass http://127.0.0.1:8787;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_buffering off;
        proxy_read_timeout 600s;
    }
}
```

Behind a proxy, keep cli2api bound to `127.0.0.1` so the proxy is the only way in.

## Step 4: hand over the details

Send your user something like this:

```text
Base URL : https://api.example.com/v1
API key  : sk-sara-....
Models   : claude, claude/haiku, fast
Docs     : https://api.example.com/docs
```

They can now use any OpenAI-compatible client (see [Integrations](Integrations)).

## Capacity planning

CLIs aren't built for heavy parallel use. Each request starts a new process, and the first token often takes **2–10 seconds**.

| Setting | Effect |
|---|---|
| `max_concurrency` | Max simultaneous CLI processes. Extra requests wait in a queue. |
| `timeout` | Kills slow requests (HTTP `504`). |
| Ollama / `openai`-type providers | Much better for high volume. |

Requests are not rate-limited per key. If you need quotas, put cli2api behind a gateway that provides them, or open a feature request.
