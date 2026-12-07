# AGENTS.md — Distinct Designs Construction

Landing pages for a licensed luxury home builder. **Pure HTML / CSS / vanilla JS —
no frameworks, no build step, no dependencies.** Deployed as a static site on Vercel
(push to `main` → production, PRs → preview URLs).

Read [`README.md`](README.md) for the project overview and
[`custom-home-build-meta-form/README.md`](custom-home-build-meta-form/README.md) for the full design-system
docs (tokens, classes, image slots, gotchas). This file captures the durable rules an
agent must not break.

## Run / preview locally

No build step. Serve the repo root with a static server:

```bash
python3 -m http.server 8000
# → http://localhost:8000/
```

Use a server, not `file://` — the root-relative links to the page folders only
resolve over HTTP. Test in Chrome and verify the hero CTAs, scroll reveals, FAQ
accordion, mobile nav, sticky CTA bar, project lightbox, and form validation.

## Architecture

- Each landing page folder (`custom-home-build-meta-form/`, etc.) is **self-contained**: its own
  `index.html`, `styles.css`, `script.js`, and `images/`. Keep pages independently
  deployable — never make one page depend on another's files.
- `styles.css` inside a page folder is a **shared design system** driven by `:root`
  tokens. Rebrand/retune by editing tokens, not individual rules.
- **Every landing page carries its lead form in the hero.** The folders use the
  `-meta-form` suffix (renamed from `-hero-form` at the client's request). The old
  `-hero-form` URLs are still in use (ads, and image URLs in GHL pages pasted before
  the rename), so `vercel.json` 308-redirects each old page URL to its `-meta-form`
  page and rewrites old asset paths to the new folder. Keep those rules. The standard
  versions, with the form in the closing section, were removed; do not rename the
  folders again or re-add them without being asked.
- `distinct-designs-landing-pages.html` holds the **source copy** for all three pages
  (custom home build, whole-home remodel, custom ADU) as semantic `<article>` blocks.

## Adding a landing page

Follow the recipe in `custom-home-build-meta-form/README.md`. In short: copy
`custom-home-build-meta-form/`,
swap the copy from the matching `<article>` in `distinct-designs-landing-pages.html`,
update `<title>`, `<meta name="description">`, `<link rel="canonical">`, the Open Graph
tags, and both JSON-LD blocks (FAQ and LocalBusiness), then flip its hub card in the root `index.html` from a disabled
`<div class="hub-card__link" aria-disabled="true">` to
`<a class="hub-card__link" href="/<slug>/">`, and swap its `hub-card__status` to
`hub-card__status--live` with the label `Live`. Keep clean in-page anchor ids
(`#process`, `#projects`, `#why-us`, `#faq`, `#areas-served`, `#form`) so the nav,
footer, sticky CTA, and `script.js` keep working — the `-remodel`/`-adu` id suffixes in
the source-copy file exist only to disambiguate the three articles in one document.

## Conventions worth preserving

- **Copy is client-supplied and used verbatim.** Do not paraphrase or condense body copy.
  Exceptions on record: the entry price for custom homes was changed from $870K to
  $1M on every page, at the user's request, to match the main site. Em dashes were removed from all three landing pages at the client's
  request, each replaced with the punctuation its sentence needed. Wording is unchanged.
  Keep new copy dash-free; en dashes in numeric ranges are fine.
- **FAQ JSON-LD must stay in sync** with the visible FAQ copy on each page, or the rich
  snippet becomes invalid.
- **Scroll reveal fails open.** Content is visible by default; the hidden start-state is
  only armed by `html.js-reveal` (inline script in `<head>`). Never put `opacity: 0` on a
  bare `.reveal` — a JS failure must still render the full page.
- **Contrast is WCAG AA verified.** `--color-text-muted` is tuned to pass on both the page
  and sand backgrounds. Scrims over photography (hero + project tiles) are sized by
  measurement, not by eye; the tile scrim uses pixel gradient stops on purpose. Re-measure
  if you change text size/position over imagery.
- **The projects bento expects exactly 4 tiles** — placement is by `:nth-child`. Changing
  the count means updating those rules or you get empty cells.
- **Reduced motion** is honored globally and in `script.js` (`prefers-reduced-motion`).
- **Keep the hero's `width`/`height` + `fetchpriority="high"`** (protects CLS/LCP);
  below-the-fold images use `loading="lazy"`.
- **Placeholder images** are marked `data-placeholder="true"` with an HTML comment saying
  what belongs there. Find them all: `grep -rn 'data-placeholder' --include='*.html' .`
- **Reusing an image filename does not bust caches.** Verify a swap by checking the file
  on disk / intrinsic size, not by trusting a screenshot; hard-reload before assuming a
  swap failed.
- **The lead form POSTs to a GoHighLevel inbound webhook** (`LEAD_WEBHOOK_URL` in
  `script.js`). One webhook serves all three pages: each payload carries `page` and
  `variant`, read from the DOM at runtime so all three `script.js` files stay
  byte-identical. Verify the URL by confirming a contact lands in GHL, never by the
  HTTP response: the endpoint returns `{"status":"Success: test request received"}`
  with 200 for any id, including ones that do not exist.
- **Tracking mirrors the main site.** The three landing pages and `thank-you/` load the
  Google tag (GA4 `G-ZN3C7W7TY1` plus `GT-PLHFGS6K`) and the Meta pixel
  (`2036241113908440`), copied from distinctdesignsconstruction.com, alongside
  WhatConverts on the landing pages. A second Meta pixel (`1152869053765727`, the
  client's ads pixel) is initialized on the same loader on all four pages, and
  `thank-you/` fires `fbq("track","Lead")` after PageView, which reaches both pixels. The hub is internal and carries no tags. If the
  main site's IDs change, change them here too.
- **The form has a honeypot** (`company_website`): off-screen, `tabindex="-1"`,
  inside an `aria-hidden` wrapper, and never `display: none`, which some bots detect.
  A submission with a value in it is dropped silently. A failed POST keeps what the
  visitor typed and tells them to call, rather than clearing the form.
- **URLs end in a slash** (`trailingSlash: true` in `vercel.json`). Never flip it: the
  pages use relative asset paths that break on a slashless URL.
- **Each landing page is self-canonical** on
  `https://distinct-designs-construction.vercel.app/<slug>-meta-form/`, and `sitemap.xml`
  lists those three URLs. `go.distinctdesignsconstruction.com` is attached to the Vercel
  project and its DNS resolves (CNAME, verified), but canonicals and the sitemap
  stay on the `vercel.app` URLs until the client asks to move them.
  On that host only the bare root `/` redirects (307) to
  `https://distinctdesignsconstruction.com/` (host-scoped rule in `vercel.json`); every
  inner path keeps serving. The hub stays reachable on the `vercel.app` host.
  Do not add or remove `noindex` on the three landing pages: the client still has to
  choose between leaving them indexable and `noindex` plus a canonical to the main
  site `/services/` pages. The hub and thank-you page stay `noindex` and must not be blocked in
  `robots.txt`.
- **LocalBusiness JSON-LD carries only client-published facts.** Do not add an address,
  hours, ratings or prices that the client has not supplied.
- **Internal files are excluded by `.vercelignore`** (source copy, `GHL-landings/`,
  `AGENTS.md`, every `README.md`). Add any new internal file there.
- **Fonts are self-hosted per page folder** (`fonts/`, declared in section 0 of
  `styles.css`). Do not reintroduce a render-blocking third-party stylesheet or a
  synchronous script in `<head>`.
- **Do not add Feedbucket.** The review widget was removed from every page.
- **Everything committed to this repository is written in English**: code, comments,
  documentation and commit messages.
