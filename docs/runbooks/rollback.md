# Roll back a bad change

How to undo a change that broke the live site or published something it shouldn't have.

## The deploy failed

Nothing changed on the live site.  GitHub Pages keeps serving the last good version.  Read the error in the Actions tab, or run `gh run view --log-failed`, fix it and push again.

## The deploy worked but the site is wrong

Revert the commit that caused it.  This adds a new commit that undoes it, and the deploy puts the old version back.

```bash
cd ~/code/drewhenning.github.io
git checkout main && git pull
git log --oneline -10            # find the bad commit
git revert <commit-id>
git push
```

If the bad change came from a merged pull request, the pull request page on GitHub also has a **Revert** button.  It opens a new pull request that undoes it.  Merge that.

The old version is live again about 3 minutes later.

## Something sensitive was published

Reverting takes it off the site, but it stays in the repo's history, and the repo is public.

1. Revert it right away, as above.
2. If it's an image, Cloudflare may still serve it for up to 4 hours.  Purge it in Cloudflare.  Search the dashboard for "Purge Cache," pick **Custom Purge** and enter the image's full address.
3. If it's a secret, like a password or token, treat it as exposed and change it.  Removing it from history doesn't help once it's been public.
4. For customer information, ask whether the repo history needs rewriting.  That's a bigger job, so plan it rather than rushing.
