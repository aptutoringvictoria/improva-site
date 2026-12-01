# Improva — launch website

A small, self-contained **static website** for the Improva iOS app:
a marketing landing page plus the three App-Store-required pages (Privacy,
Terms, Support). Hand-coded HTML/CSS, **no framework, no build step, no
trackers**. Works with JavaScript disabled.

## Files

```
website/
  index.html      Landing page (one feature per band + JSON-LD + optional notify)
  privacy.html    Privacy Policy (generated from the app's Markdown, see below)
  terms.html      Terms of Service (generated from the app's Markdown, see below)
  support.html    Support / contact + FAQ
  404.html        Friendly styled 404 (Vercel serves it for unknown paths)
  robots.txt      Allow all + sitemap pointer
  sitemap.xml     index / support / privacy / terms
  style.css       Shared theme, light only (the app's ContrastPalette colours and washes)
  assets/         Icon files, homepage screens (webp), share image, fonts (see assets/README.txt)
    fonts/          Archivo SemiExpanded ExtraBold + Archivo SemiBold (woff2, self-hosted, OFL)
    app-store-badge-black.svg / -white.svg  Apple's official badge, for launch (see the comment in index.html)
    README.txt      What to add / swap before launch
  README.md       This file
  vercel.json     Security headers and the /support rewrite
```

All pages are static HTML/CSS, work with JavaScript disabled, and carry a
consistent header/footer, a health/fitness disclaimer, and `theme-color` /
canonical / Open Graph / Twitter meta. The landing page adds `SoftwareApplication`
+ `Organization` JSON-LD for richer search results.

There is no build step. Open `index.html` in a browser to preview locally, or
run a tiny static server from the `website/` folder:

```bash
python3 -m http.server 8000   # then visit http://localhost:8000
```

## How the site is deployed

improva.fit is served by Vercel from its own GitHub repository,
`aptutoringvictoria/improva-site` (Vercel project `improva-site`, branch `main`,
static, no build step; domains improva.fit and www.improva.fit). GitHub Pages on
that repo is switched off.

This folder in the app repo is the master copy. To publish a change:

1. Copy the contents of this folder (everything except `.claude-flow`),
   including `vercel.json`, into a local clone of `improva-site`.
2. Commit there and push `main`. Vercel deploys it automatically.
3. Run `scripts/check_live_site.sh` from the app repo: it fetches every page
   and asset from improva.fit and fails on any difference from this folder.

`vercel.json` sets the security headers (a Content-Security-Policy with
`default-src 'none'`, HSTS and the rest) and rewrites `/support` to
`support.html`, the address the Privacy Policy gives for EU and UK
representatives. Because of that CSP, pages can't use inline styles or
scripts, or load anything from another origin.

`privacy.html` and `terms.html` are generated: their `doc-content` bodies come
from `FitnessLocker/Resources/PRIVACY_POLICY.md` and `TERMS_OF_SERVICE.md` via
`pandoc -f markdown -t html --wrap=none` (see `CLAUDE_REFERENCE.md` section 24).
Never edit them by hand; `HostedLegalParityTests` fails on any drift.

## Find-replace TODO list (before launch)

Everything not yet finalised is a clearly-marked placeholder. Search the whole
`website/` folder for `TODO` to find each one. In order:

1. **Domain — DONE 2026-09-10 (`https://improva.fit`).** Was: replace the placeholder domain
   everywhere — canonical links + Open Graph / Twitter URLs + JSON-LD `url`s in
   `index.html`, plus `robots.txt` (the `Sitemap:` line) and `sitemap.xml` (the
   `<loc>` entries). One find-replace covers most; check `robots.txt` /
   `sitemap.xml` separately.
2. **Support email — DONE 2026-09-10 (`support@improva.fit`).** Was: confirm or replace the placeholder (footer +
   support page mailto + the optional notify mailto). Matches the app's
   `LegalLinks` placeholder.
3. **Brand assets — DONE.** The real app icon (`logo.png`, `favicon.png`,
   `apple-touch-icon.png`) and the share image (`og-image.png`, redrawn in the
   new look 2026-11) are in. The generated placeholder SVGs were removed.
4. **Screens - DONE.** The homepage uses the Nov 2026 captures: `hero-tiles`, `blocking-toggle`,
   `lock-card`, `done-card`, `spare-key-card`, `coach-intake`, `coach-plan`, `micronutrients`,
   `meal-week`, `shopping-list` (all `.webp`; see assets/README.txt). A paired-state Spare Key
   capture can replace `spare-key-card.webp` later.
5. **App Store link.** Once the app is live, replace the "Coming to the App
   Store" text in `index.html` with Apple's official badge: the markup is
   already there, commented out under it, and the badge files are in
   `assets/`. Put the App Store URL in its `href`.
6. **Legal copy - DONE.** `privacy.html` / `terms.html` are generated from the
   app's Markdown (see "How the site is deployed"); move each page's
   "Last updated" line and its `sitemap.xml` `lastmod` with the effective date.
7. **Optional — notify at launch.** `index.html` has a "Get notified at launch"
   section using a `mailto:` (no backend). To collect emails instead, uncomment
   the Formspree `<form>` and set a real form ID, or delete the section. No
   trackers either way.

## No analytics — by design

The site ships with **no analytics, no trackers, no third-party scripts, and no
cookies**, to match the app's local-only / no-tracking ethos and keep the
Privacy Policy honest. If you ever want traffic stats, a privacy-friendly,
cookieless option such as [Plausible](https://plausible.io) could be added — but
the site ships with none.
