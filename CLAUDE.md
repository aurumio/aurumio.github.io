# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static one-page website for Aurumio AB (IT consulting, Stockholm), hosted on GitHub Pages at `aurumio.com` (configured via `CNAME`).

## Structure

- `index.html` — the entire site: one self-contained HTML file (inline CSS, no JavaScript, no `theme/` references). Dark terminal-style design; anchor navigation to `#slider` (hero), `#services`, `#ai-first`, `#pricing`, `#contact`. The OpenStreetMap map is the static image `map-solna.png` at the repo root.
- `privacy.html` — Legal's privacy policy, restyled with the same inline-CSS header and footer as `index.html`; keep Legal's policy text unchanged.
- `index.md` / `privacy.md` — Markdown twins of the two pages for AI agents; update them together with `index.html` / `privacy.html` whenever the copy changes.
- `llms.txt` — llms.txt index pointing at `index.md` and `privacy.md`.
- `map-solna.png` — the static OSM map strip used by `index.html`.
- `logo.svg` — the Aurumio logo used in both page headers and as the SVG favicon.
- `apple-touch-icon.png` — the 180×180 Apple touch icon rendered from `logo.svg` on a dark background.
- `theme/` — the old Bootstrap-based theme bundle, removed from the repo after the redesign (no page referenced it); the files remain in git history.

## Development

No build step, package manager, or test suite. Edit the HTML directly and preview by serving locally:

```bash
python3 -m http.server 8080
```

The pages make no third-party requests (no scripts, no CDN fonts, no `theme/` assets); the local assets are `map-solna.png`, `logo.svg`, and `apple-touch-icon.png`.

## Deployment

Push to `main` — GitHub Pages auto-deploys. The `CNAME` file maps the custom domain `aurumio.com`.

## Notes

- The page carries no contact form: contact is by email (`info@aurumio.com`) or phone (`+46708860288`), shown in the `#contact` section and the footer. The old hidden form (`action="php/contact.php"`) required a PHP backend that is not present in this repo, so it was dropped in the redesign.
- The pricing "Learn More" buttons and "Get Started" point at the `#contact` section.
- Both pages honour `prefers-reduced-motion` (the hero cursor blink stops, smooth scroll is disabled).