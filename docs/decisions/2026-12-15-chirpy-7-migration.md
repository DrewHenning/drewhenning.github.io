# Upgrade to Chirpy 7 and deploy with GitHub Actions

Decided 2026-12-15.

## Decision

Upgrade the theme from Chirpy 5.2.1 to 7.6, using the current chirpy-starter files.  Deploy with GitHub's own Pages workflow (`actions/deploy-pages`) instead of the old script that pushed built files to a `gh-pages` branch.  Delete the `gh-pages` branch.

## Reasons

- The old workflow used Ruby 2.7 and `actions/checkout@v2`, both retired.  The next push would most likely have failed, and the site hadn't been updated since 2023.
- The site already used the gem-based starter, so this was an upgrade, not a rebuild.  Posts, images, settings and the About page carried over unchanged.
- The current starter keeps the theme in the gem, so the repo only holds content and config.  Future upgrades are a version bump plus a few starter files.
- GitHub's Pages workflow is the supported way to deploy now.  Builds that fail the link check never go live.

## What else changed

- `Gemfile.lock` is no longer committed, matching the starter.  Deploys pick up new 7.x releases on their own.
- The theme's language files and asset lists now come from the gem, so they were removed from the repo.
- The avatar is stored in the repo instead of linked from Twitter's servers.
- One `http://` link was changed to `https://`, because the link check rejects plain HTTP.

## Considered

- **Only patch the old workflow** with a newer Ruby and newer actions.  Less work, but the 2021 theme code might not build on current Ruby, and the theme would stay years out of date.
