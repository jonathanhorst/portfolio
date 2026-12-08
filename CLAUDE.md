# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A static mirror of the portfolio site at jonathanhorst.co. The site is a **Webflow export**: every page carries the comment "Last Published: Sat Sep 12 2026". It was downloaded from the live domain because there was no local source.

In production it's served by the Cloudflare Worker named `portfolio`. That Worker has no script, only static files. Its custom domains are `jonathanhorst.co` and `www.jonathanhorst.co`, and the `*.workers.dev` URLs are turned off.

The repo has no `wrangler` config, so it can't deploy to Cloudflare yet. The Cloudflare MCP connector can list the Worker but can't read or upload its files.

## Running it

There's no build, lint or test step. Serve `site/` as static files:

```bash
python3 -m http.server 8787 --directory site
```

`.claude/launch.json` defines the same server as `portfolio-mirror`.

The homepage links to `/archive` without `.html`. Cloudflare's static hosting resolves extensionless URLs like that, but `http.server` returns 404, so this is a local-only difference.

## How the export is built

- **Every page is self-contained.** The 17 pages (`site/*.html` and the case studies in `site/work/*.html`) each carry their own copy of the header, nav, footer and inline scripts. Those scripts are: header hide/show on scroll, lazy-loaded video, the footer year, Hotjar, Google Analytics (`UA-48698625-1`) and the Finsweet Attributes scripts. A change to any shared part has to be made in all 17 files.
- **Paths are relative to each page's folder.** Root pages use `css/…` and `images/…`; pages in `work/` use `../css/…` and `../images/…`. Keep that in mind when moving or adding pages.
- **CSS:**
  - `normalize.css` and `components.css` are Webflow's base styles.
  - `jonathan-horst-portfolio-v3.css` holds the site's own styles. It also declares the local variable fonts Gatwick and Cirka (in `site/fonts/`), twice: at the top and again around line 4330.
  - Space Grotesk loads from Google through the `webfont.js` loader in each page's `<head>`.
- **JS:** `js/jonathan-horst-portfolio-v3.js` is Webflow's minified runtime, including its animation engine (IX2). Don't hand-edit it. Animations are tied to elements through `data-w-id` attributes in the HTML.
- **Images:** Webflow generates resized copies named `-p-500`, `-p-800`, `-p-1080` and so on, and pages pick between them with `srcset`. To replace an image, update every size or rewrite the `srcset`. Many images are `.avif`.
- **Videos** are hosted on Cloudinary (`res.cloudinary.com/jh-work/...`), not in this repo. jQuery, the Finsweet scripts and Google Fonts also load from CDNs.

## Gotchas

- **Re-exporting overwrites hand edits.** The Webflow project (site id `6293d4de18370bfb8446207b`) is the original source. If the site is exported from Webflow again, it will overwrite anything edited by hand here.
- **Known bug:** the footer-year inline script calls `document.querySelector('.colophon-wrapper')`, but no page has that element. It throws a `TypeError` on every page, live and local.
