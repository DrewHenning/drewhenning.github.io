# Write and publish a post

How a post goes from an idea to live on the site.

## 1. Start with notes

Collect whatever you have.  An outline, bullet points, the commands you ran and their output, or the customer question that started it (with names removed).  Decide who it's for and what they should be able to do after reading it.

Paste command output as text, not as a screenshot.  Readers can copy it and search engines can read it.  Use screenshots for screens that only make sense as pictures, like Prism views.

## 2. Draft it in `_drafts/`

Drafts show in the local preview but never go live.  The file name has no date.

```
_drafts/Nutanix-Example-Topic.md
```

Front matter at the top of the file.

```yaml
---
title: Nutanix Example Topic
description: "One sentence on what the reader gets from this post."
categories: [Nutanix]
tags: [ahv, networking]
---
```

- **title.**  Plain and specific.  No dashes used as punctuation.
- **description.**  One sentence.  Shows on the home page and in Google results.
- **categories.**  One main category.  Current ones are Nutanix and Splunk.
- **tags.**  A few, lowercase.  Reuse existing tags where they fit.

Write it following the writing rules in `~/.claude/CLAUDE.md`.

## 3. Add images

1. Save screenshots to `OneDrive\Pictures\Blog\` on Windows.  From WSL that's `/mnt/c/Users/User1/OneDrive/Pictures/Blog/`.
2. **Check every screenshot** for customer names, cluster names, IP addresses, serial numbers and hostnames.  Blur or crop them out.  Lab or demo environments avoid the problem.
3. Crop to what matters and resize to 1600 pixels wide or less.  Strip photo metadata.
4. Put them in a folder for the post, with clear names.

   ```
   assets/img/posts/nutanix-example-topic/prism-network-view.png
   ```

5. Link them with alt text, a short description of what the image shows.

   ```markdown
   ![Prism network view showing switch ports for each host](/assets/img/posts/nutanix-example-topic/prism-network-view.png)
   ```

**Never overwrite an image that's already live.**  Cloudflare caches images for 4 hours.  Save the new version under a new name and update the link.

## 4. Preview and review

Run the preview with drafts on ([local-setup.md](local-setup.md)) and read the post at http://localhost:4000.  Check that it reads well, the commands are right, the images load and nothing sensitive shows.

## 5. Publish

1. Move the file from `_drafts/` to `_posts/` and add the date to the file name.

   ```
   _posts/2026-12-20-Nutanix-Example-Topic.md
   ```

2. Add the date and time to the front matter, in Central time.

   ```yaml
   date: 2026-12-20 09:00:00 -0600
   ```

   Use `-0500` between March and November, during daylight saving time.

3. Run the deploy checks ([local-setup.md](local-setup.md)).
4. Commit and push to `main`.

   ```bash
   git add _posts assets/img/posts
   git commit -m "Add post on example topic"
   git push
   ```

5. Watch the deploy in the Actions tab, or run `gh run watch`.  It's live in about 3 minutes.

## 6. After it's live

- Open the post on https://drewhenning.com and check it.
- Share it on LinkedIn.  The preview card uses the site banner.
- If you shared it before a fix, refresh LinkedIn's copy at https://www.linkedin.com/post-inspector.

## Fixing a live post

Edit the file in `_posts/`, preview, run the checks and push.  Don't rename the file, because that changes the post's address and breaks old links.  Changing the title is fine.

If the fix changes what the post says, add a short note at the top so readers know.

```markdown
> **Update 2027-02-01.**  This also works on AOS 7.x.
{: .prompt-info }
```
