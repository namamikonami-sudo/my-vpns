# cf-vless-panel

Cloudflare Worker: VLESS over WebSocket proxy with a Persian admin panel.

## Deploy

Use the Deploy to Cloudflare button, or run:

    npm install
    npx wrangler deploy

After deploy, set the secret `ADMIN` (admin panel password) in the Cloudflare dashboard.
Open `https://<worker>.workers.dev/` to see the panel.

`/__ping` returns `pong-v2` when the Worker is alive.

## Files

- `worker.min.js` - minified Worker bundle (entry point)
- `wrangler.toml` - Worker config

Note: Cloudflare rules forbid using its services for VPN/proxy. The account can be closed.
