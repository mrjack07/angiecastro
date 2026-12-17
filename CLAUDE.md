# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A one-page static website for Angie Castro, a wedding photographer based in Querétaro. The page is in Spanish (`lang="es"`), and the user writes in Spanish. It has no build step, no package manager and no tests. The whole site is `index.html` plus `assets/` (a vendored design kit), `brand/` (her logo) and `photos/`.

It deploys through **GitHub Pages from `main` at the repo root**: https://mrjack07.github.io/angiecastro/. Every push to `main` republishes it, and the repo is public.

## Running it locally

`index.html` loads ES modules, so serve it over http (not `file://`) with any static server. On the original machine, `.claude/serve.mjs` serves the folder on 127.0.0.1:5173 (the `angie-site` launch config). `.claude/` is gitignored, so a fresh clone won't have it.

## The design kit (`assets/`): do not edit

`assets/` is a copy of the **taste-skill 2.5.1** kit: `system.css`/`system.js` (tokens, grid, nav, forms), `motion/`, `layout/`, `moments/`, `ui/` and more. Treat it as vendored and never edit it; all site-specific styling goes in `index.html`. Folders with a leading `_` (demos, labs) and `starter.html` are kit samples the page doesn't use. The page links only the kit files it uses. `backgrounds/backgrounds.css`, `backgrounds/backgrounds.js` and `icons/icon.css` stay in `assets/` but are not linked: a computed-style comparison at 1440, 820 and 390 (December 2026) found no change without them. Link them again only if the page takes a CSS ground (`.bg-*`) or a kit icon (`.ic`).

How the page uses the kit:
- `<html data-type="service" data-radius="soft" data-buttons="solid" data-motion>` plus the `site-kind`/`page-type` metas drive kit behaviour. For example, `layout.css` stops the hero's status-dot pulse when `site-kind` is `other`.
- The **first `<style>` in `<head>`** is the palette and font block, as `start.mjs brand` printed it (Fraunces / Figtree). Its colours come from her logo: bone `#f5f1ee` ground, olive `#716f52` for the action, and ink and surface tones made from them. The **second `<style>`** is all the page-specific CSS.
- **Fraunces weight:** Google serves the same 117 KB file whatever range the link asks for `WONK`. Only dropping the `SOFT` axis shrinks it (to 65 KB), and that would change the headings' letterforms, which the font block sets to `'SOFT' 30`.
- **The look** follows the client's three references (sa-foto, rodo3, Rebekah Photography): a full-bleed photo hero (`hero--photo`, the words in a bone box), a centred nav, and the arc of her logo on one photograph each in `#angie`, `#preguntas` and `#consulta` (`.arch`).
- `system.js` loads `assets/moments/moments.js` because of `[data-moment]`. The page has two moments: `picture-develops` on the arched portrait in `#angie`, and `pinned-chapters` in `#boda` (a held, two-screen section: three steps beside one changing frame). The hero enters on load through `data-enter`.
- A small module right after `system.js` fixes two things in the kit's phone menu without editing the kit. It names the Bodas sub-menu button in Spanish ("Ver enlaces de Bodas"; the kit writes "Show Bodas links"). While the menu is open it makes `main`, the footer and the action bar `inert`, so Tab stays inside the menu.
- Layout is the kit grid: `main > section.section > .wrap`, `.grid` with `span-N`/`start-N`. Section height is `--h` (screens on desktop) and `--hm` (screens on a phone); `g2`/`g2m` split a section into two screen-groups.
- The page gives **weddings and Angie Castro Studio** (family, maternity, newborn, personal brand) equal weight: `#servicios` holds one tile for each, and `#studio` is the Studio's own section.
- A comment at the top of `<body>` records the design choices the kit "dealt" (hero, nav, footer, palette, moments). Keep it in sync when they change.
- **Logo files** (`brand/`): `logo-original.svg` and `logo-inverso.svg` are her own files, kept as given. `logo-horizontal.svg` (the nav) and `logo.svg` (vertical, the footer) were rebuilt from her geometry, with the frames' strokes set to `non-scaling-stroke` so they stay thin at any size. `favicon.svg` is the mark alone.

## Layout rules the page is held to

These come from taste-skill's house rules and are checked by its scripts:
- **Section height:** every section is exactly 1 or 2 screens at 1440×900 (`#boda`, held by its moment, is 2). The hero fills the first screen alone.
- **Smaller screens:** on tablet (640–1023) and phone, sections grow instead of overlapping.
- **Content edges:** content sits on the `.wrap` lines, with equal left and right edges.
- **Photos:** no captions under photos, and no invented facts (prices, testimonials, figures).

The page CSS has width-specific rules that exist only to meet these constraints. Re-measure at several widths after any layout change:
- **1024 and up:** in `#angie` the portrait runs the screen's height and her quote sits at the column's foot. In `#preguntas` the head sits on its own row, the answers spread down the left column and the arched photograph fills the right one, both ending on the section's foot line. In `#boda` the held frame is as tall as the words beside it.
- **`#boda` (pinned-chapters):** from 640 to 1279 the kit gives every section's `.wrap` `flex: 1 0 auto`, which would stretch the held grid over both screens so it never sticks; the page sets it back to `flex: 0 0 auto`. Under 1024 the moment rests: the page keeps the section at two whole screens, the steps stacked, each photograph taking its share of the space the words leave.
- **Short laptops** (`min-width:1280px and max-height:860px`): `#angie`, `#preguntas`, `#destinos` and `#consulta` grow past one screen.
- **Short screens** (found by the impeccable audit, December 2026): a phone held sideways (844×390, 667×375) or a laptop zoomed to 200% (640×400) used to lay the hero's buttons over `#servicios` and the Studio photographs over `#boda`.
  - **640 to 1023:** the hero keeps its screen and grows past it. The `.fill` of `#servicios` and `#studio` counts in its section's height, and the `#servicios` photographs never drop under 200px.
  - **640 to 1023, at most 600px tall:** `#angie` and `#consulta` set their photograph beside the words, the two Studio photographs stand side by side, and `#boda`'s resting photographs keep 220px. These rules sit last in the page CSS so they win over the tablet rules.
  - **1024 and up, too short for the hero's box** (`max-height` 640px up to 1279, 590px from 1280): the hero grows, its box just under the header.
  - **None of these change** the five checked sizes (1440×900, 1024×768, 820×1180, 768×1024, 390×844).
- **Tablet and up (640+):** the two `#servicios` tiles share their rows (`subgrid`), so both photographs end on one line and fill the screen.
- **Tablet:** the hero's photograph layer takes the height its words leave (never less than the kit's own), so the words end near the screen's foot. `#angie` and `#consulta` are 1 screen each, with the photo flexing into the leftover space. `#preguntas` is 1 screen too: its answers go two by two and the photograph (in a plain frame, since an arch needs a tall frame) takes the rest. In the footer her logo sits beside the two link columns, so the close and the links stay on one screen.
- **Phone:** `#servicios`, `#angie`, `#studio`, `#boda`, `#preguntas`, `#consulta` and the footer are 2 screens; their photographs keep a least height, so on a short phone the section grows instead of spilling.
- **Under 1023px:** the last tile of each `#bodas`/`#destinos` grid stretches to the screen's foot (`contain: size` stops the image from inflating the row).

## Photos

All photos are Angie's own, from her Behance (`data-source="client"`):
- **Originals:** `photos/hd/*.webp`, 1400px wide.
- **Responsive copies:** `photos/hd/s/NAME-{480,640,800,960,1100,1200,1300,1400}.jpg`, not every width for every photo. They were made with macOS `sips` (`sips -s format jpeg -s formatOptions 60 --resampleWidth 1100 in.webp --out out.jpg`) because the machine has no cwebp, ImageMagick or ffmpeg.
- **`srcset`/`sizes`:** every `<img>` lists them, tuned so object-fit crops aren't upscaled on a phone and images aren't oversized at 1440. Below-the-fold images use `loading="lazy"`. After adding or re-cropping a photo, update its `srcset`/`sizes` and re-run the perf and consistency checks.
- **Weight:** the kit's `system.js` turns every `loading="lazy"` image eager once the page has loaded (so no frame is ever empty), so a visit downloads every photo: about 3,070 KiB on a phone (DPR 3) and 3,840 KiB on a laptop (DPR 2), measured December 2026. So each `srcset` should offer the lightest file that fills its box:
  - Some originals are far heavier than their copies. `bride-choker.webp` is 777 KB, so its largest choice is `s/bride-choker-1300.jpg` (439 KB); at quality 50 the film grain smooths away.
  - `bride-window` (the Bodas menu card) is hidden below 1024, so its `sizes` gives 150px there.
  - The `#destinos` tiles `details-heel` and `squad-hat` stand two by two on a phone (`calc(50vw - 36px)`).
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

`.taste-skill/` (gate state, reports, waivers) and `shots/` are gitignored. Two waivers are expected:
- **`copy-fact` on `h1#hero-h`:** its place pattern only recognises English prepositions, so it misses "en Querétaro".
- **`forms` on `#consulta form`** (full consistency run only; `--quick` and the gate skip it): when the checker serves the page, it looks for any form action's path as a local file, so the external `wa.me` link always reads as missing. `form-send` passes.
- **Fresh clone:** recreate them in `.taste-skill/waivers.json` as `[{"check","target","reason"}]`.

The impeccable design-hook detector's suppressions are committed in `.impeccable/config.json`, each with the measured evidence.

## Still waiting on the client

- **WhatsApp number:** the `#consulta` form posts to `https://wa.me/524421066223`, Angie's number (52 for Mexico, then her 10 digits), given in December 2026 and possibly not her final one. It lives only in the form's `action`, and an HTML comment marks it. A small script before `system.js` turns the fields into one `?text=` message once the kit's validation passes. If she gives another number, change it there.
- **Domain:** there is none yet. The `<link rel="canonical">` is commented out and `og:image` is the relative `share.jpg`. When the domain arrives, make both absolute and add it under GitHub Pages → Custom domain.
- **Content:** no portrait of Angie, no prices and no testimonials. Don't invent them.
