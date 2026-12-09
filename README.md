# Knoiren Browser — single-file frontend

A static, single-file frontend for Knoiren Browser, with the Peekaboom proxy hosted separately.

## How it works

- **`index.html`** is the only file the static website needs. It contains the browser UI and stores the backend URL in browser local storage.
- **`backend/index.js`** is the Node.js Peekaboom server. It handles upstream HTTP requests, HTML/CSS/JavaScript rewriting, cookies, and WebSockets.
- The browser opens proxied pages on the backend's origin, keeping website content separate from the GitHub Pages frontend.
- **`sw.js` is no longer required** by the single-file frontend. It remains in the repository as the older Wisp/service-worker implementation.

The backend is based on the upstream [ltorl/knoiren-browser](https://github.com/ltorl/knoiren-browser) Node implementation and is run in proxy-only mode.

## Deploy the backend

The backend requires **Node.js 20.19 or newer** and uses Node's built-in modules only.

1. Deploy the `backend/` directory as a long-running Node web service on a host that supports WebSockets (for example, Render, Railway, or Fly.io).
2. Set the start command to:

   ```bash
   npm start
   ```

3. Set these environment variables:

   | Variable | Value |
   | --- | --- |
   | `PROXY_ONLY` | `1` |
   | `UI_ORIGIN` | `https://410-max.github.io` |
   | `HOST` | `0.0.0.0` |
   | `PORT` | Provided automatically by your host |

   Change `UI_ORIGIN` if you use a custom GitHub Pages domain. It should be the origin only, without a path.

4. Wait for the host to provide the backend's public HTTPS origin, such as `https://your-proxy.example`.

The backend exposes `/healthz` for health checks and `/__px/` for proxied websites. Keep the service running; it is not a static-site or serverless-function deployment.

## Connect the GitHub Pages frontend

1. Deploy this repository to GitHub Pages over HTTPS.
2. Open the site and go to **Settings → Remote proxy backend**.
3. Paste the backend's HTTPS origin and select **Save**. The page reloads and tests the backend.
4. Start browsing. The setting is saved in local storage for that browser profile.

You can also preconfigure the backend by opening the page with a `?proxy=https://your-proxy.example` query parameter.

For local development, serve the frontend over HTTP (for example, VS Code Live Server), set `UI_ORIGIN` to that exact frontend origin, and run `npm start` from `backend/`. For example, if Live Server opens `http://127.0.0.1:5500`, set `UI_ORIGIN=http://127.0.0.1:5500`. Then set the frontend backend URL to `http://localhost:8787`. Run `npm run check` in `backend/` to check the Node.js source syntax.

## Security and operating notes

- This is a powerful web proxy. Do not publish an unrestricted backend unless you are comfortable with other people using its bandwidth and server resources.
- The server rejects local/private network destinations, but that does not prevent public proxy abuse or unexpected hosting costs. Use host-level access controls and usage limits where possible.
- Set `UI_ORIGIN` to your exact frontend origin. Avoid `*` unless you deliberately want any embedding site to be able to send privileged browser messages.
- A free hosting tier may sleep when idle; the first request after inactivity can be slow or fail while the service wakes.
- Do not deploy this backend as a Vercel serverless function. It needs a long-running Node server and raw TCP/WebSocket upgrade support.

## Upstream and license

This project is derived from [ltorl/knoiren-browser](https://github.com/ltorl/knoiren-browser) and remains licensed under GNU GPL v3. See [LICENSE](./LICENSE).
