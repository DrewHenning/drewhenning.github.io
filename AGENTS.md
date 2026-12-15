# drewhenning.com, agent instructions

This repo is Drew Henning's personal blog, https://drewhenning.com.  It's a professional blog.  Most posts are about Nutanix and infrastructure, but the site is about Drew, not Nutanix, so it carries no Nutanix branding.  The goal is for readers, mostly customers, to see Drew as a technically strong, trusted advisor.

This repo is public.  Never write a secret, token, account ID or customer detail into any file here.

## How it works

Jekyll static site with the Chirpy theme (a Ruby gem).  Push to `main`, a GitHub Actions workflow builds and tests it and deploys it to GitHub Pages, and Cloudflare sits in front as the proxy for the custom domain.  There's no database and no server to patch.  The full picture is in [docs/architecture.md](docs/architecture.md).

## Layout

| Path | What it is |
|---|---|
| `_posts/` | Published posts, `YYYY-MM-DD-Title-With-Caps.md` |
| `_drafts/` | Unfinished posts.  Shown in local preview with `--drafts`, never published |
| `_tabs/` | Sidebar pages (About, Archives, Categories, Tags) |
| `_config.yml` | Site settings (title, avatar, social links, theme options) |
| `_data/contact.yml` | Sidebar contact icons |
| `_data/share.yml` | Share buttons under each post |
| `assets/img/` | Images.  Post images go in `assets/img/posts/<post-slug>/` |
| `.github/workflows/pages-deploy.yml` | Build, link check and deploy |
| `docs/` | Docs for people and agents.  Not published to the site |

## Working on the site

- **Writing.**  Follow the user's writing rules in `~/.claude/CLAUDE.md` for every post, page and description.  Ask clarifying questions before drafting if the input is thin.  How to write and publish a post is in [docs/runbooks/new-post.md](docs/runbooks/new-post.md).
- **Preview.**  Run the local preview and check changes there before asking to publish.  Setup and commands are in [docs/runbooks/local-setup.md](docs/runbooks/local-setup.md).
- **Test.**  Before pushing, run the production build and htmlproofer, the same checks CI runs.  htmlproofer fails on plain `http://` links, so use `https://`.
- **Images.**  Never overwrite an existing image file.  Cloudflare caches images for 4 hours, so use a new file name instead.  Check screenshots for customer names, IPs, serials and hostnames before adding them.
- **Docs.**  Update `docs/` in the same change as anything that alters how the site is built, configured or deployed.  Add a note in `docs/decisions/` when a real choice is made.

## Ask before

- **Publishing anything.**  A push to `main` goes live in about 3 minutes.  Get the user's OK first, every time.  Small content changes can go straight to `main` once approved.  Bigger changes (theme, workflow, config) go on a branch with a pull request.
- Changing GitHub Pages, Cloudflare or Search Console settings.
- Deleting posts, images or branches.
- Adding a plugin, comment system, analytics script or any new outside service.

## Useful facts

- GitHub account `DrewHenning`.  The `gh` CLI is logged in.
- The user's `sudo` needs a password, and the `!` prompt prefix can't prompt for it.  Ask the user to run `sudo` commands in their own terminal.
- Cloudflare Web Analytics is injected automatically by Cloudflare.  Don't add the analytics script to the site, or visits count twice.
