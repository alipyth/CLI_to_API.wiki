# Running as a Service

Keep cli2api running in the background and start it automatically after a reboot.

> 🔑 **Run it as *your* user, not as SYSTEM or root.** The CLIs read their login from your home folder (`~/.claude`, `~/.codex`, ...). Under another account they look "not logged in".

Give every method a fixed config file so the setup is reproducible:

```bash
cli2api init ~/.cli2api/cli2api.toml     # then edit it
```

---

## Windows: Task Scheduler (no extra tools)

1. Find the full path of the executable:
   ```powershell
   (Get-Command cli2api).Source
   # e.g. C:\Users\<you>\CLI_to_API\.venv\Scripts\cli2api.exe
   ```
2. Create a task that starts at logon (in PowerShell):
   ```powershell
   $exe    = (Get-Command cli2api).Source
   $config = "$env:USERPROFILE\.cli2api\cli2api.toml"
   $action  = New-ScheduledTaskAction -Execute $exe -Argument "-c `"$config`" serve"
   $trigger = New-ScheduledTaskTrigger -AtLogOn -User $env:USERNAME
   $settings = New-ScheduledTaskSettingsSet -ExecutionTimeLimit 0 -RestartCount 3 -RestartInterval (New-TimeSpan -Minutes 1)
   Register-ScheduledTask -TaskName "cli2api" -Action $action -Trigger $trigger -Settings $settings
   ```
3. Start it now: `Start-ScheduledTask cli2api`. Stop it: `Stop-ScheduledTask cli2api`. Remove it: `Unregister-ScheduledTask cli2api`.

**Simpler option:** put a shortcut to `start.bat` in the Startup folder (`Win + R` → `shell:startup`).

---

## Linux: systemd user service

`~/.config/systemd/user/cli2api.service`:

```ini
[Unit]
Description=cli2api - local AI CLIs as an OpenAI-compatible API
After=network-online.target

[Service]
ExecStart=%h/CLI_to_API/.venv/bin/cli2api -c %h/.cli2api/cli2api.toml serve
Restart=on-failure
RestartSec=5
# Make sure CLIs installed via npm / ~/.local/bin are found:
Environment=PATH=%h/.local/bin:%h/.npm-global/bin:/usr/local/bin:/usr/bin:/bin

[Install]
WantedBy=default.target
```

```bash
systemctl --user daemon-reload
systemctl --user enable --now cli2api
journalctl --user -u cli2api -f          # logs
sudo loginctl enable-linger "$USER"      # keep running when you're logged out
```

---

## macOS: launchd

`~/Library/LaunchAgents/local.cli2api.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key><string>local.cli2api</string>
  <key>ProgramArguments</key>
  <array>
    <string>/Users/YOU/CLI_to_API/.venv/bin/cli2api</string>
    <string>-c</string><string>/Users/YOU/.cli2api/cli2api.toml</string>
    <string>serve</string>
  </array>
  <key>EnvironmentVariables</key>
  <dict><key>PATH</key><string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/Users/YOU/.local/bin</string></dict>
  <key>RunAtLoad</key><true/>
  <key>KeepAlive</key><true/>
  <key>StandardOutPath</key><string>/tmp/cli2api.log</string>
  <key>StandardErrorPath</key><string>/tmp/cli2api.log</string>
</dict>
</plist>
```

Replace `YOU` with your username, then:

```bash
launchctl load ~/Library/LaunchAgents/local.cli2api.plist
launchctl unload ~/Library/LaunchAgents/local.cli2api.plist   # stop
```

---

## Any OS: Docker with restart policy

`docker compose up -d` together with `restart: unless-stopped` (already in `docker-compose.yml`) brings cli2api back after a reboot. See [Docker](Docker).

## Health checks

`GET /health` needs no API key. Use it in uptime monitors:

```bash
curl -fs http://localhost:8787/health
# {"status":"ok","version":"0.1.0","providers":["claude","codex"]}
```
