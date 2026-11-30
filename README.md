# fscotto.co — personal site

Personal blog and online CV of Fabio Scotto di Santolo, built with [Hugo](https://gohugo.io/) and the [freshPink](https://github.com/elecbrandy/freshpink) theme, heavily overridden at site level in `layouts/` and `assets/` (the theme submodule is never modified directly).

- **Homepage**: short intro plus the latest posts.
- **About**: personal presentation and full CV, data-driven from `data/cv.yaml` (experience, skills, projects, education, languages, links).
- **Blog**: a learning journal — posts live in `content/posts/`, tagged by topic, with lists and RSS feeds generated automatically.

## Writing a post

```bash
hugo new posts/my-post.md   # create a new draft
hugo server -D              # preview locally at http://localhost:1313
```

Edit the draft, set `draft = false` in its front matter, commit and push to `master`: the GitHub Actions workflow (`.github/workflows/hugo.yml`) builds the site with Hugo 0.146.0 and deploys it to GitHub Pages.

## Tag conventions

Tags drive the journal's index (`/tags/`). Keep them lowercase and reusable:

- Study topics: `java`, `spring`, `quarkus`, `c`, `linux`, `unix`, `docker`, `kubernetes`, `devops`
- Site meta: `meta`, `hugo`

## Updating the CV

Edit `data/cv.yaml` — no template changes are needed. The homepage picks the changes up on the next build.

## Building locally

```bash
git submodule update --init --recursive
hugo --gc --minify
```
