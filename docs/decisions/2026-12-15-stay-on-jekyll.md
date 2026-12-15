# Stay on Jekyll and Chirpy

Decided 2026-12-15.

## Decision

Keep the site on Jekyll with the Chirpy theme, hosted free on GitHub Pages.  Don't move to another site builder or a hosted blog platform.

## Reasons

- It already meets the original goal from 2020.  It's static files, with no database, no server to patch and no hosting bill.
- It was just brought up to date, and future upgrades are small.
- Jekyll's weak spots are the Ruby toolchain and slow builds on very large sites.  Neither matters much for a small blog.
- Posts are plain Markdown, so the content can move to another builder later without much work.
- Writing new posts matters more to readers than which builder makes the pages.

## Considered

- **Hugo.**  The best alternative.  It's a single program with no Ruby, it's very fast, and it has good blog themes like PaperMod.  Worth another look if Ruby becomes a hassle or the theme stops being maintained.
- **Astro.**  Modern and flexible, but built for heavy customization.  That's more upkeep than this blog needs.
- **Ghost.**  Polished, but it means paid hosting and a database again.
- **Substack, Medium or LinkedIn articles.**  Easy, but the platform owns the site and its branding.  That works against a blog meant to reflect Drew personally.
