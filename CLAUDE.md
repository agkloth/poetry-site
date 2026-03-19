# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A static HTML/CSS poetry website. No build step, no framework, no JavaScript — open `index.html` directly in a browser or serve with any static file server.

```bash
# Quick local server (Python)
python3 -m http.server 8000

# Or with Node
npx serve .
```

## Structure

- `index.html` — homepage with hero and a featured poem
- `poems.html` — full poem listing
- `style.css` — all styles; single shared stylesheet for both pages

## Design system

Typography: **Cormorant Garamond** (body, italic poem text, weight 300) + **Cormorant** (headings, display, weight 300) via Google Fonts. The two faces are kept distinct — Cormorant for large display type, Cormorant Garamond for running text.

Key CSS variables:
- `--ink` `#1a1a1a` — primary text
- `--muted` `#888` — labels, metadata, secondary text
- `--rule` `#e0e0e0` — horizontal rules and borders
- `--bg` `#faf9f7` — warm off-white background

Spacing is generous by intent. Sections use `4–8rem` vertical padding. Max content width is `640px`.

## Adding a poem

Add an `<article class="poem-entry">` block to `poems.html`. Each poem uses:
- `.poem-title` — the title (Cormorant display face)
- `.poem-meta` — roman numeral or date (small-caps style)
- `.poem-text > .stanza` — each stanza, rendered italic
