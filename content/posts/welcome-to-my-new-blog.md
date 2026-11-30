+++
title = 'Welcome to my new blog and online CV'
description = 'This site is now both an online CV and a blog. Here is what changed, how the CV is maintained, and how to publish a new post with a single command.'
date = 2026-11-30T10:00:00+01:00
draft = false
tags = ['meta', 'hugo', 'blogging', 'learning']
+++

I rebuilt this site from the ground up. It used to be a plain personal showcase; now it is a proper **online CV** with an integrated **blog** — same Hugo engine, brand new professional look, dark mode included.

## What changed

- **The homepage is now a full CV**: experience timeline, skills, projects, education, languages and interests. Everything is data-driven from a single file, [`data/cv.yaml`](https://github.com/fscotto/fscotto.github.io/blob/master/data/cv.yaml).
- **A real blog section** at [`/posts/`](/posts/), with post cards, tags and RSS feeds.
- **A cleaner, more professional design**: calm typography (Inter + JetBrains Mono), a GitHub-inspired color palette, syntax highlighting for code, and a dark theme that respects your system preference.
- The GitHub contribution chart is still there — it belongs on a developer's CV.

## How I add a post

Creating a new post takes one command:

```bash
hugo new posts/my-new-post.md
```

This creates a draft in `content/posts/` with the front matter already filled in:

```toml
+++
title = 'My new post'
description = 'One-line summary shown in lists and search engines.'
date = 2026-11-30T10:00:00+01:00
draft = true
tags = []
+++
```

Then I edit the content, flip `draft` to `false` (or preview with `hugo server -D`), commit and push to `master`. The GitHub Actions workflow builds the site and deploys it automatically.

## The CV side

The CV is just data. To update a role, add a skill or list a new project, I edit `data/cv.yaml` — the layout picks up the change on the next build. The CV stays structured and scannable.

## A learning journal

Beyond the CV, this blog is my study diary: every time I dig into something new — a UNIX syscall, a Spring feature, a kernel concept — I write it down here. Tags keep everything organized by topic, so old notes stay findable when the same question comes back.

To keep the journal tidy I stick to a small set of tags: `java`, `spring`, `quarkus`, `c`, `linux`, `unix`, `docker`, `kubernetes`, `devops` for study topics, plus `meta` and `hugo` for posts about this site itself.

That's it — welcome aboard.
