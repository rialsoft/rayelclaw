<p align="center">
<img src="assets/banner.png" alt="RayelClaw Banner" width="100%">
</p>

# RayelClaw

Ultra-lightweight personal AI assistant written in Go. Runs with less than 10 MB RAM. Single binary for Linux.

---

## Overview

RayelClaw is an AI agent framework with a web-based management dashboard (the Launcher). It connects to 30+ LLM providers and 18+ chat platforms. The agent can use tools (shell, file system, web search), MCP servers, and installable skills.

Two binaries:
- **`rayelclaw`** — CLI-based agent and gateway (headless)
- **`rayelclaw-launcher`** — Web dashboard for configuration, chat, and gateway management

---


## Configuration

### Config File Location

Default: `~/.rayelclaw/config.json`

Set `$RAYELCLAW_HOME` to change the home directory.

### Quick Start: CLI

```bash
# First-time setup
./rayelclaw onboard

# One-shot question
./rayelclaw agent -m "What is 2+2?"

# Interactive mode
./rayelclaw agent

# Start gateway (for chat app integration)
./rayelclaw gateway
```

### Quick Start: Web Dashboard

```bash
# Local access only (default)
./rayelclaw-launcher
# Dashboard:  http://localhost:18800

# Remote access (all interfaces)
./rayelclaw-launcher -public
# Dashboard:  http://<your-ip>:18800
```

Open the dashboard in a browser. From there you can:
1. Add an LLM provider (API key)
2. Configure chat channels (Telegram, Discord, etc.)
3. Start/stop the gateway
4. Chat with the agent

### Behind a Reverse Proxy (Path Prefix)

Use `-base-url` when the launcher sits behind a reverse proxy that strips a path prefix before forwarding:

```bash
# Nginx example:  location /rayelclaw/  →  proxy_pass http://localhost:18800/;

./rayelclaw-launcher -base-url /rayelclaw
# Dashboard:  https://myserver.com/rayelclaw
```

The launcher injects the base URL into the SPA so all API calls, WebSocket connections, and asset paths work under the prefix.

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `RAYELCLAW_HOME` | `~/.rayelclaw` | Config and data directory |
| `RAYELCLAW_LAUNCHER_HOST` | *(none)* | Bind host override for launcher |
| `GOTOOLCHAIN` | `local` | Set to `auto` to auto-download Go toolchain |

### Launcher CLI Flags

| Flag | Default | Description |
|------|---------|-------------|
| `-port` | `18800` | HTTP listen port |
| `-host` | *(loopback)* | Bind host (overrides `-public`) |
| `-public` | `false` | Listen on all interfaces |
| `-base-url` | `""` | Path prefix when behind reverse proxy |
| `-no-browser` | `false` | Don't auto-open browser on start |
| `-lang` | *(auto)* | UI language: `en` or `zh` |
| `-console` | `false` | Run in terminal (no GUI / no systray) |
| `-d`, `-debug` | `false` | Enable debug logging |

---

## Docker

```bash
# Clone and build
git clone https://github.com/rialsoft/rayelclaw.git
cd rayelclaw

# First run generates config, then exits
docker compose -f docker/docker-compose.yml --profile launcher up

# Edit config
vim docker/data/config.json

# Start the launcher
docker compose -f docker/docker-compose.yml --profile launcher up -d
# Dashboard:  http://localhost:18800
```

For Docker behind a reverse proxy, use `-base-url` via command override in `docker-compose.yml`:

```yaml
services:
  rayelclaw-launcher:
    command: ["-base-url", "/rayelclaw", "-public"]
```

---

## Running as a Gateway (Headless)

The `rayelclaw` binary can run as an API gateway for chat channels without the web UI:

```bash
./rayelclaw gateway
# Listens on http://127.0.0.1:18790 by default

./rayelclaw gateway -public
# Listens on all interfaces
```

---