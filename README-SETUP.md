# Nikolaos Poulopoulos — portfolio

This is a Jekyll/GitHub Pages portfolio designed as an overlay for the existing `nikwilldoit.github.io` repository.

## Apply it safely
1. Download and unzip this package.
2. Copy the contents into the root of your existing repository.
3. **Keep your existing `_posts/` directory and any images/files referenced by posts.** This package intentionally does not contain `_posts/`.
4. Review `_config.yml` if you have added any new settings since the uploaded repository snapshot. This package preserves the settings found in the uploaded repository and adds the SEO plugin required by the layout.
5. Commit and push to the repository's publishing branch.

## Blog migration
The `/blog/` page automatically lists every Markdown post in `_posts/`. Posts use the new shared layout while retaining their existing front matter and content. The existing repository used `/:year/:month/:day/:title/`; this merged package preserves that exact permalink structure so old post URLs continue to work.

## Local preview
Install Ruby, Bundler and Jekyll, then run:
```bash
bundle exec jekyll serve
```
If your repository does not already have a Gemfile, add the GitHub Pages dependency appropriate to your setup before running locally.

## Before publishing
- Check the LinkedIn URL in the footer and update it if your profile URL differs.
- Check whether your current repository has a custom domain and preserve its `CNAME` file.
- Review `_config.yml` before deploying; the existing repository configuration may contain settings not represented here.
