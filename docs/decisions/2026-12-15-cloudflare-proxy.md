# Keep Cloudflare's proxy on

Decided 2026-12-15.

## Decision

Leave drewhenning.com proxied through Cloudflare (orange cloud), with Cloudflare handling HTTPS.  Use Cloudflare's "Always Use HTTPS" for the HTTP to HTTPS redirect, not GitHub's "Enforce HTTPS."

## Reasons

- It already worked this way.  HTTPS, caching and protection from bad traffic come free.
- Cloudflare Web Analytics works without adding any code to the site, because Cloudflare adds the script itself.
- GitHub's "Enforce HTTPS" can't be turned on while the proxy is on, since GitHub never gets to issue a certificate.  Cloudflare's setting does the same job.

## Trade-offs

- Cloudflare caches images, CSS and JS for 4 hours.  A replaced image keeps showing the old version unless it gets a new file name.
- Cloudflare's SSL/TLS mode has to stay on Full, not Full (strict).

## Considered

- **DNS only (gray cloud).**  GitHub would serve the site directly, issue its own certificate and enforce HTTPS.  This also works, but it gives up the free analytics and caching, and it meant changing a setup that already worked.
