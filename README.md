# Nikolaos Poulopoulos — personal website

This is the complete merged site for `nikwilldoit.github.io`.

## Publish
1. Download and unzip this archive.
2. Replace the contents of the existing GitHub repository with the contents of this folder.
3. Commit and push to the repository's publishing branch (`main`).

The archive includes the existing `_posts/2026-12-05-hello-world.md` post and preserves the existing permalink format (`/:year/:month/:day/:title/`).

## Add a blog post
Create a Markdown file inside `_posts/` using this filename pattern:

`YYYY-MM-DD-your-post-title.md`

Example front matter:

```yaml
---
layout: post
title: "My new article"
date: 2026-12-10
description: "A short summary of the article."
---

Your article content goes here.
```

Commit and push; the post will appear automatically on `/blog/`.

## Notes
- `_config.yml` retains the existing GitHub Pages URL, `minima` theme, and permalink structure, and adds the SEO plugin used by the layouts.
- Keep the `_posts/` folder and any images you add to the repository.
- The LinkedIn link in the footer is currently set to `https://www.linkedin.com/in/nikolaos-poulopoulos/`; update it in `_layouts/default.html` if needed.
