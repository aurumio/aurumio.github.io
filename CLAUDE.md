# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Static one-page website for Aurumio AB (IT consulting, Stockholm), hosted on GitHub Pages at `aurumio.com` (configured via `CNAME`).

## Structure

- `index.html` — the entire site (single HTML file, one-page layout with anchor navigation)
- `index.md` — Markdown version of the page's content for AI agents; update it whenever the copy in `index.html` changes
- `privacy.html` — Legal's privacy policy, same layout as the home page; `privacy.md` is its Markdown twin — keep both in sync with Legal's text
- `privacy.md` — Markdown version of the privacy policy for AI agents
- `llms.txt` — llms.txt index pointing at `index.md` and `privacy.md`
- `theme/` — Bootstrap-based CSS theme, fonts, and images; treat as vendor assets

## Development

No build step, package manager, or test suite. Edit `index.html` directly and preview by opening it in a browser or serving locally:

```bash
python3 -m http.server 8080
```

## Deployment

Push to `main` — GitHub Pages auto-deploys. The `CNAME` file maps the custom domain `aurumio.com`.

## Page sections

The single page is divided into anchor-linked sections: `#slider` (hero), `#services`, `#pricing`, `#contact`. Navigation uses `.nav-onepage` scroll behavior driven by the theme's JS.

The contact form (`action="php/contact.php"`) is hidden (`display:none`) — it requires a PHP backend that is not present in this repo.
