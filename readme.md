# Chromium Remote Debugger with CDP Proxy

Dockerized Chromium with remote debugging enabled, SOCKS5 proxy support, and a CDP proxy for external connections.

## Features
- Remote debugging on port `9222`
- HTTPS access on port `3001`
- SOCKS5 proxy integration
- CDP proxy using `socat` for LAN access
- LinuxServer.io Chromium base image

## Usage
```bash
docker compose up -d
```

Connect via `chrome://inspect` or the DevTools endpoint at `http://<host>:9222/json/version`.
