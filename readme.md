# Chromium Remote Debugger with CDP Proxy

Dockerized Chromium with remote debugging enabled, SOCKS5 proxy support, and a CDP proxy for external connections.

## Features
- Remote debugging on port `9222`
- HTTPS access on port `3001`
- SOCKS5 proxy integration
- CDP proxy using `socat` for LAN access
- LinuxServer.io Chromium base image
- Optional NTP-based clock sync helper

## Usage
```bash
docker compose up -d
```

Connect via `chrome://inspect` or the DevTools endpoint at `http://<host>:9222/json/version`.

Optional environment overrides:

```bash
export SOCKS5_PROXY='socks5://YOUR_PROXY_HOST:2334'
export PROXY_BYPASS_HOST='YOUR_PROXY_HOST'
export TZ='UTC'
docker compose up -d
```

## Time Sync
Docker containers normally share the host kernel clock, so if the machine clock drifts, Chromium will drift too.

This stack includes an optional `time-sync` profile that runs `chrony` in a helper container and steps the clock from NTP every hour. It needs `CAP_SYS_TIME`, so enable it only if you explicitly want the stack to correct the machine clock:

```bash
docker compose --profile time-sync up -d
```

Notes:
- This adjusts the host clock, not just the Chromium container.
- If you only need timezone consistency, the Chromium service already binds `/etc/localtime` and still honors `TZ`.
- For production hosts, prefer enabling OS-level NTP on the machine itself.
- To change NTP sources, edit [`chrony.conf`](/data/chrome/chrony.conf).

## Playwright Demo
Install Playwright:

```bash
npm install playwright
```

Example script:

```js
const { chromium } = require('playwright');

(async () => {
  const browser = await chromium.connectOverCDP('http://YOUR_HOST_IP:9222');
  const context = browser.contexts()[0] || await browser.newContext();
  const page = await context.newPage();

  await page.goto('https://www.google.com/', { waitUntil: 'load' });
  console.log(await page.title());

  await page.goto('https://www.google.com/search?q=today%27s+news&tbm=nws', {
    waitUntil: 'load',
  });
  console.log(await page.title());
  console.log((await page.locator('body').innerText()).slice(0, 1000));

  await browser.close();
})();
```

Run it:

```bash
node demo.js
```

Replace `YOUR_HOST_IP` with your server's LAN IP or DNS name.
