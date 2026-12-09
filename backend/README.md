# Peekaboom backend

This is the Node.js proxy server used by the single-file GitHub Pages frontend.

## Requirements

- Node.js 20.19+
- A long-running web-service host with WebSocket upgrade support

## Run locally

```bash
npm start
```

The server listens on `0.0.0.0:$PORT` (default port 8787). Set `UI_ORIGIN` to the exact origin of the frontend, for example `https://410-max.github.io`.

## Environment

- `PORT`: listening port (provided by most hosts)
- `HOST`: bind address; defaults to `0.0.0.0`
- `PROXY_ONLY=1`: disable the bundled UI server and run only the proxy
- `UI_ORIGIN`: comma-separated allowed frontend origins for privileged page messages

The backend exposes `/healthz` and `/__px/<absolute-url>`.
