# Turn off the theme's offline cache

Decided 2026-12-15.

## Decision

Set `pwa.cache.enabled: false` in `_config.yml`.  The site can still be installed as an app (`pwa.enabled: true`), but browsers no longer keep their own copy of pages.

## Reasons

- With the cache on, a visitor's browser kept showing old pages after a deploy, until the visitor accepted an "update available" notice.  After the X link change, Drew's browser kept showing the old Twitter link.
- Offline reading adds little for a blog.
- With the cache off, the theme removes the old cached copy the next time a visitor loads the site.
