# Local setup and preview

How to set up a computer to preview the site, and how to run the preview.  The current setup is Ubuntu 26.04 in WSL.

## One-time setup

1. **Install Ruby and build tools.**  This needs `sudo`, so run it in your own terminal.

   ```bash
   sudo apt update && sudo apt install -y ruby-full build-essential zlib1g-dev
   ```

2. **Install Bundler for your user.**  Ubuntu's Ruby doesn't include it.

   ```bash
   gem install --user-install bundler
   ```

3. **Put Bundler on your PATH.**  Add this line to `~/.bashrc`, then open a new terminal.

   ```bash
   export PATH="$(ruby -e 'print Gem.user_dir')/bin:$PATH"
   ```

4. **Get the repo and install the gems.**  The gems go in `vendor/bundle` inside the repo, which git ignores.

   ```bash
   cd ~/code
   gh repo clone DrewHenning/drewhenning.github.io
   cd drewhenning.github.io
   bundle config set --local path vendor/bundle
   bundle install
   ```

## Run the preview

```bash
cd ~/code/drewhenning.github.io
bundle exec jekyll serve --livereload --drafts
```

Open http://localhost:4000 in a Windows browser.  Pages reload on their own when you save a post or image.  `--drafts` also shows posts in `_drafts/`.  Leave it off to see only what would go live.

Changes to `_config.yml` need a restart.  Press Ctrl+C and run the command again.

## Run the same checks as the deploy

Do this before pushing.  If it fails here, the deploy will fail too.

```bash
JEKYLL_ENV=production bundle exec jekyll build
bundle exec htmlproofer _site --disable-external \
  --ignore-urls "/^http:\/\/127.0.0.1/,/^http:\/\/0.0.0.0/,/^http:\/\/localhost/"
```

The most common failure is a plain `http://` link in a post.  Change it to `https://`.

## After a Ruby or theme update

If the preview won't start after an update, reinstall the gems.

```bash
rm -rf vendor/bundle
bundle install
```
