# Bob's Data — site skeleton

Hugo static site. See `drafts/blog-plan.md` for the content plan and
`AGENTS.md` for the editorial workflow.

## Layout mapping

This is the PUBLIC repo. The private editorial workspace lives in `../writing/`
(drafts, reviews, editorial rules) and must never be committed here.

| Path | Role |
|---|---|
| `posts/` | Hugo content directory (published posts). `contentDir = "posts"` in `hugo.toml` |
| `assets/` | Images and diagrams |
| `layouts/`, `static/` | Site templates and CSS (no external theme) |
| `../writing/drafts/` | Staging area (private repo). Draft -> review -> author accepts -> move to `posts/` |

## Local development

```bash
hugo server        # dev server with live reload at http://localhost:1313
hugo               # build to public/
```

Post front matter:

```yaml
---
title: "Post title"
date: 2026-12-31
draft: false
description: "One-line summary (also used for meta description)"
---
```

## Deployment: Cloudflare Pages

1. Push this repo to GitHub.
2. Cloudflare Pages -> connect the repo.
3. Build command: `hugo` — output directory: `public`.
   Cloudflare Pages provides Hugo in its build image; pin `HUGO_VERSION`
   as an env var if a specific version is needed.
4. Add the custom domain `bobsdata.dev` in the Pages project settings.
   `.dev` requires HTTPS, which Pages serves automatically.

## TODO

- [ ] Confirm site title (`hugo.toml`) and add `params.tagline` / `params.description`.
- [ ] Enable giscus comments: set up a GitHub discussions repo, fill in
      `layouts/partials/comment.html`, remove the `{{ if false }}` guard.
- [x] Buy `bobsdata.dev` (done, on Cloudflare — 2026-12).
- [x] Deploy: Cloudflare Pages project `bobsdata` (build `hugo`, output `public`,
      GitHub source `regbit/bobsdata`), live at bobsdata.pages.dev and
      bobsdata.dev (CNAME, active — 2026-12-31).