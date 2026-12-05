# Apex Arcology — blog

Brand-compliant Hugo blog, deployed to GitHub Pages. Currently served at **https://apexarcology.github.io/blogs/**; it will move to **https://blogs.apexarcology.com** once the DNS record is in place (see [DNS](#dns)).

Visuals follow [`asset/BRAND_GUIDELINES.md`](asset/BRAND_GUIDELINES.md) and [`asset/STYLE_RULES.md`](asset/STYLE_RULES.md). The theme is a lightweight in-repo theme (`layouts/`) — no external Hugo theme — so every token, scale and rule stays under version control.

## Quick start

Hugo v0.169 is what CI builds with — use the same version locally, because v0.169's template engine parses `layouts/` differently from the older releases most Hugo documentation describes (see [Template engine notes](#template-engine-notes-hugo-v0169) below).

```sh
hugo server   # local preview at http://localhost:1313
hugo --gc --minify   # production build into public/
```

## Publishing a post

```sh
hugo new posts/my-post.md
# edit content/posts/my-post.md (title, description, date, categories, tags)
git add content/posts/my-post.md
git commit -m "post: my post"
git push
```

The GitHub Actions workflow (`.github/workflows/deploy.yml`) rebuilds and deploys on every push to `main`. Pages are configured with `build_type=workflow`.

Post front matter:

```yaml
---
title: "My post"          # sentence case per brand guidelines
date: 2026-12-05
description: "One-line summary used on cards and in RSS."
categories: [workflows]
tags: [getting started]
draft: false
---
```

Permalinks: posts at `/posts/:year/:month/:slug/`, term pages at `/categories/:slug/` and `/tags/:slug/`.

## DNS

The cutover to the custom domain happens in two steps, in this order.

1. **Add the DNS record** in the `apexarcology.com` zone (do this first):

   | Type | Name | Value |
   |------|------|-------|
   | CNAME | `blogs` | `apexarcology.github.io.` |

   (`blogs` because the record lives under `apexarcology.com`.) Propagation takes a few minutes; check with `dig +short blogs.apexarcology.com`.

2. **Flip the site** — once the record resolves, commit these two changes and push:
   - restore `static/CNAME` containing `blogs.apexarcology.com`
   - set `baseURL = "https://blogs.apexarcology.com/"` in `hugo.toml`

   GitHub then verifies the domain, starts 301-redirecting `apexarcology.github.io/blogs/*` to the custom domain, and provisions HTTPS automatically. The site is served at the **root** of the custom domain, so `baseURL` drops the `/blogs/` path. The HTML references are generated from `relURL` (and the CSS font `url()`s are page-relative), so the same build is correct at the new root — only `baseURL` and the CNAME file change.

Note: the moment `static/CNAME` is deployed, GitHub redirects the `github.io` URL to the custom domain even if DNS hasn't propagated yet — so always land step 1 before step 2.

## Site structure

```
content/posts/            markdown posts
content/categories|tags/  _index.md only (title + description for term index pages)
layouts/                  in-repo theme (baseof, index, list, taxonomy, single, 404, partials)
static/                   css/, fonts/ (Inter woff2 400/600, self-hosted), logo/, favicon.svg (CNAME added at the domain cutover)
hugo.toml                 config: locale, nav, permalinks, outputs, taxonomies, goldmark
```

Pages built: home, `/posts/`, `/categories/` + term pages, `/tags/` + term pages, single posts, 404. RSS feeds are generated for the home, the posts section, both taxonomies and every term page (declared in `[outputs]` — required in this Hugo build).

## Brand compliance

Implemented from the brand docs, with these documented deviations/assumptions:

- **Wordmark** — the brand guidelines describe a wordmark but no master file is in the repo; the wordmark is set in Inter (the brand typeface) at the specified weight/size/letter-spacing.
- **Logo mark** — no PNG/SVG master exists in `asset/`; `static/logo/mark.svg` is an original interpretation of the §4 mark specification. It is *not* "the original master" — swap in the official file if one exists elsewhere.
- **Corner radii** — the guidelines are truncated and do not specify radii; 8px is used for cards and 4px for small elements, consistent with the documented scale.
- **Code highlighting** — treated as "documented interface tokens" (§3 exception): ivory base, comments in ~50% ivory italic, keywords `#F59E0B`, strings in amber-light.
- Contrast ratios verified: ivory/graphite 18.3:1, ivory/slate 15.5:1, accent/graphite 9.0:1, accent/slate 7.6:1; muted text is 72% ivory, which still passes.
- Headings are sentence case; spacing and type scale follow the Inter-based rules in the style doc.

## Template engine notes (Hugo v0.169)

Every template in `layouts/` is verified against Hugo v0.169.0, and CI is pinned to that exact release. v0.169's template engine behaves differently from the older releases that most published Hugo examples describe:

- `.Permalink`, `date`, `align`/`unalign`, `Paginate` are **removed**. Use `.RelPermalink`, `.Date.Format "..."`, and `.Paginator` (works on home, section and term pages).
- **`block` requires a context argument**: `{{ block "main" }}` fails with "missing value for block clause"; write `{{ block "main" . }}`.
- **Pipes in clause positions fail** (`{{ if .Pages | len }}` errors). Hoist the pipe into a variable first: `{{ $count := .Pages | len }}{{ if $count }}`.
- **`site.GetPage` only accepts a plain literal argument**; passing a dynamic expression (e.g. `(printf ...)`) returns a string, not a page. Term links are therefore built directly from the permalink scheme: `relURL (printf "categories/%s/" $slug)`.
- **`relURL` never returns a page-relative path** — it always emits a root-absolute path. And the baseURL sub-folder is only prepended for input **without** a leading slash (`relURL "css/site.css"` → `/blogs/css/site.css`); a leading-slash input like `relURL "/css/site.css"` is treated as server-root-relative and comes back unprefixed. All template literals therefore use slash-less paths. Piping `.RelPermalink` through `relURL` is safe (idempotent), because the permalink already carries the baseURL path.
- **RSS is not generated by default** — it requires the explicit `[outputs]` block in `hugo.toml`.
- **Explicit term content files shadow auto-generated term pages** (a `content/categories/workflows.md` produces an empty `Kind=page` instead of the term). Keep only `_index.md` files under `content/categories/` and `content/tags/`.
- The paginator emits meta-refresh redirect stubs at `/page/1/`, `/posts/page/1/` etc. (canonical → the unpaged URL). They are not linked from the site or the sitemap — they are v0.169's canonicalization redirects.
- **TOML gotcha** that cost a build: keys placed *after* the last `[[params.nav]]` entry belong to that nav item, not `[params]`. Keep scalar params (favicon, logo, repo) above the `[[params.nav]]` blocks.

`deploy.yml` downloads the official v0.169.0 binary directly: the Pages starter template resolves Hugo via `go run github.com/gohugoio/hugo/extended@latest`, which breaks on v0.171+ (that package no longer exists) and would otherwise build the site with a newer, differently-parsing engine.
