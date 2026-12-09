# Peekaboom backend

This is the Node.js proxy server used by the single-file GitHub Pages frontend.

## Requirements

- Node.js 20.19+
- A long-running web-service host with WebSocket upgrade support

## Run locally

Serve the frontend over HTTP (for example, VS Code Live Server), then set `UI_ORIGIN` to the exact frontend origin before starting the backend.

macOS/Linux:

```bash
UI_ORIGIN=http://127.0.0.1:5500 npm start
```

Windows PowerShell:

```powershell
$env:UI_ORIGIN = "http://127.0.0.1:5500"
npm start
```

Use the actual origin shown by your frontend server. Then set the frontend's backend URL to `http://localhost:8787`.

Run `npm run check` to check the Node.js source syntax.

## Environment

- `PORT`: listening port (provided by most hosts; defaults to 8787)
- `HOST`: bind address; defaults to `0.0.0.0`
- `PROXY_ONLY=1`: disable the bundled UI server and run only the proxy
- `UI_ORIGIN`: comma-separated allowed frontend origins for privileged page messages and the health-check CORS response

The backend exposes `/healthz` and `/__px/<absolute-url>`.
