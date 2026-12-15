# Upgrade the theme

Patch and minor releases of Chirpy (7.6 to 7.7, for example) install on their own at the next deploy, because `Gemfile.lock` isn't committed.  This runbook is for a new major version (7 to 8), or when something in the starter files changes.

## 1. See what changed

- Read the [release notes](https://github.com/cotes2020/jekyll-theme-chirpy/releases) for every version between the current one and the new one.  Look for "breaking changes."
- The [chirpy-starter](https://github.com/cotes2020/chirpy-starter/commits/main) repo has commits named "Update critical file(s) according to Chirpy vX."  Those show which files in this repo need to change.

## 2. Work on a branch

```bash
cd ~/code/drewhenning.github.io
git checkout main && git pull
git checkout -b theme/chirpy-8
```

## 3. Copy over the starter's changes

Clone the new starter somewhere temporary and compare.

```bash
git clone --depth 1 https://github.com/cotes2020/chirpy-starter.git /tmp/starter
diff -r --exclude=.git /tmp/starter . | less
```

Files that usually change are `Gemfile`, `_config.yml`, `.github/workflows/pages-deploy.yml`, `_plugins/`, `_tabs/` and `index.html`.

- For most of them, copy the starter's version.
- For `_config.yml`, start from the starter's version and put our values back in.  Use the table in [architecture.md](../architecture.md).
- For `_tabs/about.md`, keep our content and take only the front matter changes.
- Keep `_data/contact.yml` and `_data/share.yml` as ours unless the format changed.

## 4. Test

```bash
bundle update
bundle exec jekyll serve --livereload
```

Check the home page, a post with images, the About page, the sidebar icons and the share buttons.  Then run the deploy checks from [local-setup.md](local-setup.md).

## 5. Publish

Push the branch, open a pull request and merge it when it looks right.  Watch the deploy, then check the live site.  Update the version in [architecture.md](../architecture.md) in the same pull request.
