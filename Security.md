# Security

cli2api lets HTTP requests start programs on your computer, and those programs act on **your** accounts. Here is what it protects against and what is up to you.

## Built-in protections

| Risk | Protection |
|---|---|
| Strangers on the network using your CLIs | Binds to `127.0.0.1` by default. Warns at startup if it's exposed without a key. Keys are compared in constant time. |
| Shell injection through the prompt | Never uses `shell=True`. The prompt goes via **stdin** by default, or as one literal argv element. |
| `cmd.exe` re-parsing arguments on Windows | npm `.cmd` shims are resolved to `node script.js`. Other `.cmd`/`.bat` files are refused in `arg` mode. |
| Flag injection through the model name | Sub-model names are validated (`^[A-Za-z0-9][A-Za-z0-9._:/@+-]*$`), so they can't start with `-`. Prompts that start with `-` get a leading space. |
| CLIs editing your projects | CLIs run in a dedicated folder, `~/.cli2api/workspace`. |
| Runaway processes | Per-request timeout. The whole process tree is killed on timeout or client disconnect. |
| Overload | `max_concurrency` queues extra requests. |

## Your responsibilities

1. **Set an API key** whenever cli2api is reachable from anything except your own machine. Use long random keys:
   ```bash
   python -c "import secrets; print('sk-' + secrets.token_urlsafe(32))"
   ```
2. **Use HTTPS** on the internet (Caddy, a Cloudflare tunnel, or Tailscale). Plain HTTP exposes keys and prompts.
3. **Mind agent permissions.** Claude Code, Codex, Cline, OpenCode and others are *agents*: they can read files, run commands, or browse when allowed. Keep their safe defaults. Never add flags like `--dangerously-skip-permissions`, `--yolo`, or `-y` to a preset that strangers can reach. Prefer limits such as `--max-turns 1`.
4. **Treat prompts as untrusted input.** A user can ask the agent to `cat ~/.ssh/id_rsa`. The separate workdir and the CLI's own permission system are your defenses, so don't weaken them.
5. **Don't put keys in front-end code.** Call cli2api from your backend.
6. **Respect provider terms.** Sharing a personal subscription may violate them.
7. **Keep the CLIs updated.** They get security fixes too.

## Hardened config example

```toml
[server]
host = "127.0.0.1"          # behind a reverse proxy / tunnel
api_keys = ["sk-...long-random..."]
max_concurrency = 2
timeout = 120

[providers.claude]
command = ["claude", "-p", "--output-format", "text", "--max-turns", "1"]

# expose only what you need
[providers.codex]
enabled = false
[providers.cline]
enabled = false
[providers.opencode]
enabled = false
```

## Reporting a vulnerability

Please **don't** open a public issue for security problems. Use GitHub's private reporting instead: **Security → Report a vulnerability** on the repository.
