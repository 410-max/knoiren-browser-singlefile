# Knoiren Browser — personal build

A browser UI based on [ltorl/knoiren-browser](https://github.com/ltorl/knoiren-browser), with the static Wisp-relay setup retained.

## Run / deploy

This static build needs **both** files at the same directory and origin:

- `index.html` — browser interface and Wisp settings.
- `sw.js` — service worker that performs the proxying.

A true one-file static deployment is not possible while retaining this service-worker proxy: browsers require a service worker to be a separately hosted same-origin script. The relay itself is external; the service worker still needs to be hosted beside the page.

Deploy the repository to a static host with HTTPS (or use localhost for development), then open the site.

## Wisp relay

- Default relay: `wss://anura.pro/`
- Open **Settings → Wisp relay** to enter a different `ws://` or `wss://` URL, including a custom port (for example `wss://relay.example:5001/`).
- Select **Save** to persist the setting in browser `localStorage` and apply it to the running service worker.
- Select **Default** to restore `wss://anura.pro/`.

The saved relay is per browser origin/profile. Existing tabs may need a reload before their connections use a newly selected relay.

## Upstream

This project is derived from [ltorl/knoiren-browser](https://github.com/ltorl/knoiren-browser). The upstream project is licensed under GNU GPL v3. See [LICENSE](./LICENSE).

## Notes

The Wisp relay forwards proxy traffic; it is not the browser UI or the proxy implementation itself. Public relays may have availability, privacy, or site-compatibility limitations. Use a relay you trust.
