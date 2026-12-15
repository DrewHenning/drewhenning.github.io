# How the site is wired up

Last checked 2026-12-15.

## The path a change takes

```
Edit in WSL  →  git push to main  →  GitHub Actions builds and tests
             →  GitHub Pages hosts it  →  Cloudflare proxies it  →  visitor
```

1. **Local copy.**  The repo lives in WSL at `/home/user1/code/drewhenning.github.io`.  Changes are previewed locally first ([local-setup.md](runbooks/local-setup.md)).
2. **GitHub.**  The repo is `DrewHenning/drewhenning.github.io` (public).  `main` is the live branch.
3. **GitHub Actions.**  Every push to `main` runs `.github/workflows/pages-deploy.yml`.  It can also be started by hand from the Actions tab.  It has two jobs.
   - **build.**  Installs Ruby 3.4 and the gems, runs `jekyll build` in production mode, then runs htmlproofer to check internal links, images and HTTPS.  If htmlproofer fails, nothing is deployed.
   - **deploy.**  Hands the built site to GitHub Pages.
4. **GitHub Pages.**  Settings, then Pages, has Source set to **GitHub Actions** and the custom domain set to **drewhenning.com**.  The `github-pages` environment only accepts deployments from `main`.  There's no `gh-pages` branch and no `CNAME` file.  The domain lives in the Pages settings.
5. **Cloudflare.**  DNS for drewhenning.com is hosted at Cloudflare, and the records are **proxied** (orange cloud).  Visitors connect to Cloudflare, and Cloudflare fetches from GitHub Pages.
6. **Visitor.**  Gets the page from Cloudflare over HTTPS.

A deploy takes about 3 minutes from push to live.

## Cloudflare

| Setting | Value | Why |
|---|---|---|
| DNS proxy | On (orange cloud) | Caching, HTTPS and Web Analytics.  See [the decision](decisions/2026-12-15-cloudflare-proxy.md) |
| Always Use HTTPS | On | Redirects `http://` to `https://` |
| HTTPS certificate | Issued by Cloudflare | GitHub can't issue one while the proxy is on, so GitHub's "Enforce HTTPS" option stays off |
| SSL/TLS mode | **Full**, confirmed 2026-12-15.  Automatic mode is on | Full (strict) needs a GitHub certificate, which doesn't exist, so the site would break.  Automatic mode only picks modes that work, so it won't switch to strict |
| Caching | Images, CSS and JS for 4 hours.  HTML isn't cached | Replace an image by giving it a new file name, or the old one keeps showing |
| Web Analytics | On, automatic | Cloudflare adds its own script to pages.  Don't add one to the site |

`www.drewhenning.com` redirects to `drewhenning.com`.

## Google Search Console

Domain property for drewhenning.com, verified with a DNS TXT record in Cloudflare.  The sitemap is `https://drewhenning.com/sitemap.xml`, built by the theme on each deploy.  Search Console shows what searches find the site and flags indexing problems.

## The theme

- [Chirpy](https://github.com/cotes2020/jekyll-theme-chirpy), installed as the `jekyll-theme-chirpy` gem.  Version 7.6 as of 2026-12-15.
- The site follows the [chirpy-starter](https://github.com/cotes2020/chirpy-starter) layout.  The theme's layouts, styles and scripts live inside the gem, not in this repo.  The repo only holds content and config.
- The `Gemfile` asks for `~> 7.6`, and `Gemfile.lock` isn't committed.  So each deploy picks up the newest 7.x release on its own.  A move to version 8 needs a manual upgrade ([upgrade-theme.md](runbooks/upgrade-theme.md)).

## Site settings worth knowing

All in `_config.yml` unless noted.

| Setting | Value |
|---|---|
| `url` | `https://drewhenning.com` |
| `avatar` | `/assets/img/avatar-2026.jpg` |
| `social_preview_image` | `/assets/img/social-preview-2026.jpg`, the 1200×630 banner shown when a link is shared |
| `pwa.cache.enabled` | `false`.  See [the decision](decisions/2026-12-15-offline-cache-off.md) |
| `comments.provider` | Empty, so no comments |
| `twitter.username` | Used only for X's link preview tags |
| `_data/contact.yml` | Sidebar icons for GitHub, X, LinkedIn and RSS.  No email on purpose |
| `_data/share.yml` | Share buttons for X and LinkedIn |
| Permalinks | `/posts/<file name without the date>/`.  Changing a post's title doesn't change its address.  Renaming the file does |

## Accounts

| Service | What it's used for |
|---|---|
| GitHub (`DrewHenning`) | Code, builds and hosting |
| Cloudflare | DNS, proxy, HTTPS, caching, Web Analytics |
| Google Search Console | Search indexing and reports |

## Rolling back

There's no old branch to switch back to anymore.  To undo a bad change, revert its commit and push ([rollback.md](runbooks/rollback.md)).
