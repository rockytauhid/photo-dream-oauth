# Photo Dream OAuth Redirect Helper

Static, client-side OAuth 2.0 redirect helper for **Photo Dream** (Android TV screensaver & gallery).

## Why this exists

Google OAuth 2.0 does not allow redirecting directly to private local-network IP addresses (`192.168.x.x` / `10.x.x.x`). When signing in to Google Drive from your phone via Photo Dream's QR code pairing flow, Google redirects to `oauth-google.html`, which runs entirely in your phone's browser and hands the one-time authorization code back to your TV on the same Wi-Fi network.

## Privacy & Security

- **Zero backend / zero logging:** Hosted as static HTML on GitHub Pages with no server-side code, cookies, analytics, or external scripts.
- **No tokens or secrets handled here:** Only the short-lived authorization `code` passes through the browser URL; token exchange happens directly between your TV and Google using PKCE.
- **Open-redirect protection:** `oauth-google.html` strictly validates `state` and only redirects to private IPv4 LAN URLs matching `http://<private-ip>:<1024-65535>/p/<32-hex-token>`.

## Live URL

Once GitHub Pages is enabled (`main` branch, `/ (root)`):

- Redirect URI: `https://rockytauhid.github.io/photo-dream-oauth/oauth-google.html`
