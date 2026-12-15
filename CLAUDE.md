# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A one-page static website for Angie Castro, a wedding photographer based in Querétaro. The page is in Spanish (`lang="es"`), and the user writes in Spanish. It has no build step, no package manager and no tests. The whole site is `index.html` plus `assets/` (a vendored design kit) and `photos/`.

It deploys through **GitHub Pages from `main` at the repo root**: https://mrjack07.github.io/angiecastro/. Every push to `main` republishes it, and the repo is public.

## Running it locally

`index.html` loads ES modules, so serve it over http (not `file://`) with any static server. On the original machine, `.claude/serve.mjs` serves the folder on 127.0.0.1:5173 (the `angie-site` launch config). `.claude/` is gitignored, so a fresh clone won't have it.

## The design kit (`assets/`): do not edit

`assets/` is a copy of the **taste-skill 2.5.1** kit: `system.css`/`system.js` (tokens, grid, nav, forms), `motion/`, `layout/`, `moments/`, `ui/` and more. Treat it as vendored and never edit it; all site-specific styling goes in `index.html`. Folders with a leading `_` (demos, labs) and `starter.html` are kit samples the page doesn't use.

How the page uses the kit:
- `<html data-type="service" data-radius data-buttons="tonal" data-motion>` plus the `site-kind`/`page-type` metas drive kit behaviour. For example, `layout.css` stops the hero's status-dot pulse when `site-kind` is `other`.
- The **first `<style>` in `<head>`** is the palette and font block (`--p-*` tokens, Source Serif 4 / Libre Franklin), with colours taken from Angie's own photos. The **second `<style>`** is all the page-specific CSS.
- `system.js` loads `assets/moments/moments.js` because of `[data-moment]`. The page has two scroll moments: `word-highlight` in `#angie` and `photo-chapters` in `#boda` (a pinned, four-screen section). The hero enters on load through `data-enter`.
- Layout is the kit grid: `main > section.section > .wrap`, `.grid` with `span-N`/`start-N`. Section height is `--h` (screens on desktop) and `--hm` (screens on a phone); `g2`/`g2m` split a section into two screen-groups.
- A comment at the top of `<body>` records the design choices the kit "dealt" (hero, nav, footer, palette, moments). Keep it in sync when they change.

## Layout rules the page is held to

These come from taste-skill's house rules and are checked by its scripts:
- **Section height:** every section is exactly 1 or 2 screens at 1440×900 (`#boda` is 4). The hero fills the first screen alone.
- **Smaller screens:** on tablet (640–1023) and phone, sections grow instead of overlapping.
- **Content edges:** content sits on the `.wrap` lines, with equal left and right edges.
- **Photos:** no captions under photos, and no invented facts (prices, testimonials, figures).

The page CSS has width-specific rules that exist only to meet these constraints. Re-measure at several widths after any layout change:
- **Short laptops** (`min-width:1280px and max-height:860px`): `#preguntas`, `#destinos` and `#consulta` grow past one screen.
- **Tablet:** `#consulta` is 2 screens (form, then photo), and `#preguntas` is 1 screen with its photo flexing into the leftover space.
- **Under 1023px:** the last tile of each `#bodas`/`#destinos` grid stretches to the screen's foot (`contain: size` stops the image from inflating the row).

## Photos

All photos are Angie's own, from her Behance (`data-source="client"`):
- **Originals:** `photos/hd/*.webp`, 1400px wide.
- **Responsive copies:** `photos/hd/s/NAME-{480,800,960,1100,1200,1400}.jpg`, not every width for every photo. They were made with macOS `sips` (`sips -s format jpeg -s formatOptions 60 --resampleWidth 1100 in.webp --out out.jpg`) because the machine has no cwebp, ImageMagick or ffmpeg.
- **`srcset`/`sizes`:** every `<img>` lists them, tuned so object-fit crops aren't upscaled on a phone and images aren't oversized at 1440. Below-the-fold images use `loading="lazy"`. After adding or re-cropping a photo, update its `srcset`/`sizes` and re-run the perf and consistency checks.
- **Unused files:** `photos/*.jpg` are the Behance covers and the page doesn't reference them.

## Checks (taste-skill scripts)

The scripts live in the installed plugin, not in the repo. On the original machine, `S=~/.claude/plugins/cache/taste-skill/taste-skill/2.5.1/skills/taste-skill`. Run them one at a time, in the foreground. Each starts its own headless Chrome; use `--profile .taste-skill/chrome-check`.

```bash
node $S/scripts/copy-lint.mjs index.html --kind service
node $S/scripts/consistency.mjs index.html --quick --widths 1440,390 --profile .taste-skill/chrome-check --page service --category "Fotografía editorial de bodas" --primary "Consultar tu fecha"
node $S/assets/layout/check.mjs --url index.html --profile .taste-skill/chrome-check --sizes 1440x900,1024x768,820x1180,768x1024,390x844 --shots shots/layout
node $S/scripts/perf.mjs index.html --profile .taste-skill/chrome-check
node $S/scripts/moments.mjs check index.html --page service
node $S/scripts/gate.mjs --start index.html --kind service --category "Fotografía editorial de bodas" --primary "Consultar tu fecha"   # arm a build
node $S/scripts/gate.mjs index.html                                                                                              # finish: GATE: PASS
```

`.taste-skill/` (gate state, reports, waivers) and `shots/` are gitignored. One gate waiver is expected:
- **What:** `copy-fact` on `h1#hero-h`.
- **Why:** its place pattern only recognises English prepositions, so it misses "en Querétaro".
- **Fresh clone:** recreate it in `.taste-skill/waivers.json` as `[{"check","target","reason"}]`.

The impeccable design-hook detector's suppressions are committed in `.impeccable/config.json`, each with the measured evidence.

## Stand-ins still waiting on the client

- **Form:** it uses `mailto:hola@angiecastro.example` in place of a real address or form endpoint.
- **Domain:** there is none yet. The `<link rel="canonical">` is commented out and `og:image` is the relative `share.jpg`. When the domain arrives, make both absolute and add it under GitHub Pages → Custom domain.
- **Content:** no portrait of Angie, no prices and no testimonials. Don't invent them.
