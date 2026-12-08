# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

The portfolio site at jonathanhorst.co. It started as a **Webflow export** (pages still carry the comment "Last Published: Sat Sep 12 2026"), mirrored from the live domain. **This repo is now the source**: the site is no longer edited or exported from Webflow, so edit the files here. A conversion to Astro is planned once the static clean-up is deployed.

In production it's served by the Cloudflare Worker named `portfolio`. That Worker has no script, only static files from `site/`. Its custom domains are `jonathanhorst.co` and `www.jonathanhorst.co`, and the `*.workers.dev` URLs are turned off. `wrangler.jsonc` describes it. The plan is for Cloudflare Workers Builds to deploy on every push to `main`. The Cloudflare MCP connector can list the Worker but can't read or upload its files.

## Running it

There's no build, lint or test step. Run the site the way Cloudflare serves it:

```bash
npm install
```

```bash
npm run dev
```

That's `wrangler dev` on port 8787; `.claude/launch.json` defines it as `portfolio`. Deploying by hand is `npm run deploy`. `wrangler` is pinned in `package.json`, and `allowScripts` there approves the install scripts for `esbuild` and `workerd`.

## URLs

- Pages are served at clean URLs: `site/about.html` is `/about`, `site/work/faire.html` is `/work/faire`. Requests for `.html` or a trailing slash get a 307 redirect (`html_handling: auto-trailing-slash`). Unknown paths get `site/404.html` with a 404 status.
- Internal links use root-relative clean URLs (`/about`, `/work/faire`), matching each page's canonical tag and `og:url`. Asset paths (CSS, JS, images, fonts) stay relative to the page's folder: root pages use `css/…`, pages in `work/` use `../css/…`.
- `site/sitemap.xml` lists the 16 public pages; add new pages to it. `site/llms.txt` is a plain-text summary with links to every case study, written for AI tools; keep it in step when case studies change. `site/robots.txt` points to it and sets content signals: search and AI answers yes, AI training no. The 404 page is `noindex` and has no canonical.

## How the site is built

- **Every page is self-contained.** The 17 pages (`site/*.html` and the case studies in `site/work/*.html`) each carry their own copy of the header, nav, footer and inline scripts. Those scripts are: header hide/show on scroll, lazy-loaded video, the footer year, Hotjar (`913236`), Google Analytics 4 (`G-YPBWF4GPPP`) and the Finsweet Attributes scripts. A change to any shared part has to be made in all 17 files; a small Python script with exact-match replacements and a count check per page is the safe way.
- **Head metadata:**
  - Every public page has a title, description, canonical, `og:*` tags including `og:url`, and Twitter card tags with `twitter:creator` `@jonathanhorst`.
  - Share images (`og:image`, `twitter:image`) and structured-data images are absolute `https://jonathanhorst.co/images/share/…` URLs, because social sites need full URLs.
  - Search results cut titles at about 60 characters and descriptions at about 155.
- **Structured data (JSON-LD):** one `@graph` block per page, just before `</head>`.
  - The homepage defines the `WebSite` and the `Person` (`https://jonathanhorst.co/#person`) inside a `ProfilePage`.
  - Every other page refers to the Person by `@id`. About is an `AboutPage`; Work and Archive are `CollectionPage`s.
  - Each case study has a `WebPage`, a `CreativeWork` (client, year, services from the page's Services/Year block) and a `BreadcrumbList`.
- **CSS**, loaded in this order:
  - `normalize.css` and `components.css`: Webflow's base styles.
  - `jonathan-horst-portfolio-v3.css`: the site's own styles. It declares the local variable fonts Gatwick and Cirka (`.ttf`) and Space Grotesk (`.woff2`, split into latin, latin-ext and vietnamese), all in `site/fonts/`. Every page preloads the latin Space Grotesk file.
  - `theme.css`: color variables, light/dark `color-scheme`, header sizing and transitions. Webflow used to paste this inline into every page. It's linked last, just before `</head>`, so it keeps winning over the other files. It also sets `:where(img[width][height]) { height: auto; }`.
- **Rich text:** case-study copy sits in `fs-richtext-element="rich-text"` blocks. Webflow stored some headings and paragraphs as escaped text (`&lt;h2 …&gt;`) for the Finsweet rich-text script to turn into HTML in the browser. They're now real HTML, so crawlers that don't run JavaScript see proper headings. Write new copy as real HTML too.
- **Alt text:** every image has descriptive alt text. Give new images alt text too.
- **JS:** `js/jonathan-horst-portfolio-v3.js` is Webflow's minified runtime, including its animation engine (IX2). Don't hand-edit it. Animations are tied to elements through `data-w-id` attributes in the HTML. jQuery 3.5.1 is served from `js/jquery-3.5.1.min.js`, and its `integrity` hash still matches.
- **Images:**
  - Webflow generated resized copies named `-p-500`, `-p-800`, `-p-1080` and so on, and pages pick between them with `srcset`. To replace an image, update every size or rewrite the `srcset`. Many images are `.avif`.
  - Every `<img>` has `width`/`height` matching its `src` file, so the layout doesn't jump while images load. The `theme.css` rule above keeps that from distorting images. Set both attributes on new images.
- **Videos** are hosted on Cloudinary (`res.cloudinary.com/jh-work/...`), not in this repo. Each `<video>` has a single MP4 source. WebM was tried and measured lower quality (VMAF ~94 vs 96–98), and quality matters most on this portfolio. Sources use `data-src` and are loaded by the lazy-load script.

## Footer

The footer has two separate lines:
- **Copyright:** `© <span class="footer_year">…</span> Jonathan Horst LLC`. A script fills in the current year.
- **"Last updated <Month Year>":** written by hand when the site's content changes. Never automate it, and never change its wording without proposing it to the user first.
