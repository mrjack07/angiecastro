# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A one-page static website for Angie Castro, a wedding photographer based in Querétaro. The page is in Spanish (`lang="es"`), and the user writes in Spanish. It has no build step, no package manager and no tests. The whole site is `index.html` plus `assets/` (a vendored design kit), `brand/` (her logo) and `photos/`.

The live site is **https://angiecastro.mx/**, on **Vercel** (project `angiecastro`, no build step, connected to GitHub): every push to `main` publishes it to production. The domain's DNS is managed outside Vercel. `www.angiecastro.mx` redirects to the bare domain (set on the Vercel project). `.vercelignore` keeps the working notes (`CLAUDE.md`, `PRODUCT.md`, `.impeccable/`) off the live site; add any new internal file there. GitHub Pages also republishes each push at https://mrjack07.github.io/angiecastro/; its canonical points to the domain. The repo is public.

## Running it locally

`index.html` loads ES modules, so serve it over http (not `file://`) with any static server. On the original machine, `.claude/serve.mjs` serves the folder on 127.0.0.1:5173 (the `angie-site` launch config). `.claude/` is gitignored, so a fresh clone won't have it.

## The design kit (`assets/`): do not edit

`assets/` is a copy of the **taste-skill 2.5.1** kit: `system.css`/`system.js` (tokens, grid, nav, forms), `motion/`, `layout/`, `moments/`, `ui/` and more. Treat it as vendored and never edit it; all site-specific styling goes in `index.html`. Folders with a leading `_` (demos, labs) and `starter.html` are kit samples the page doesn't use. The page links only the kit files it uses. `backgrounds/backgrounds.css`, `backgrounds/backgrounds.js` and `icons/icon.css` stay in `assets/` but are not linked: a computed-style comparison at 1440, 820 and 390 (December 2026) found no change without them. Link them again only if the page takes a CSS ground (`.bg-*`) or a kit icon (`.ic`).

How the page uses the kit:
- `<html data-type="service" data-radius="sharp" data-buttons="block" data-motion>` plus the `site-kind`/`page-type` metas drive kit behaviour. For example, `layout.css` stops the hero's status-dot pulse when `site-kind` is `other`.
- The **first `<style>` in `<head>`** is the palette and font block, as `start.mjs brand` printed it (Hanken Grotesk for both display and text). Its colours come from her logo: bone `#f5f1ee` ground, olive `#716f52` for the action, a near-black ink `#1f1e18` and a stone surface `#ebe7e0`. The **second `<style>`** is all the page-specific CSS.
- **The look** (redesign, December 2026) follows the client's references: the Varelle Framer template and the Canva template "Wedding Photography Website in White Sleek and Simple Style" for the style, and the Cinemaflow Webflow template for the animations. Her photographs lead every section:
  - **Hero:** `hero--photo` with `data-box="none" data-tone="dark"`: the words on the photograph's foot over a dark gradient (`.hero--show::after`, 1024 and up). Four photographs take turns every 6 s. The first is the kit's one `img.hero__bg` layer. The other three wait in `<template data-slides>` inside `.hero-text`, and the script swaps the layer's `src`, `srcset`, `alt` and `--ly-pos` vars with a dip to black. A slow zoom animates `object-view-box`, never `transform`, so the layer never grows past the hero (the checker fails a hero layer that leaves its box). There is a pause button: its label is Spanish ("Pausar las fotos"), so it carries `aria-pressed` and the class `show__pause`, which is how the checker's `loop-pause` recognises a pause control. Off screen the slideshow keeps its time but skips the change and its download; the script reads the hero's position at each change, with no `IntersectionObserver`: with one on the hero, the checker reads any bar restart near a scroll as a scroll reveal and fails it. The controls (`.show__ui`) sit on the buttons' line at 1024 and up (cols 10–12 of a 12-col grid on `.hero-text`; from col 8 up to 1279, because three columns there are narrower than the controls), and on the photograph's foot below 1024. A press while a photograph is changing is kept and runs after it.
  - **Index lines:** `[data-idx]` on a section's `.wrap` draws "01 / Servicios" on a hairline above its h2 (Varelle's numbered labels). They are static: the checker fails anything that reveals on scroll, so Cinemaflow's scroll reveals were left out.
  - `#servicios`: two rows (weddings, Studio) on the left. Hovering or focusing a row uncovers its photograph in the frame on the right (`.peek`). Below 1024 both photographs show, and both names are in the ink (the muted name marks the hidden photograph, so it only applies from 1024).
  - `#bodas`: the reel, a carousel of six recent weddings and sessions. Names on the left; the frame on the right wipes in each photograph from the side it comes from and links to that gallery on Behance. Arrows, the names and a swipe drive it. The swipe needs `touch-action: pan-y pinch-zoom` on the frame: without it the browser takes the finger and the swipe never ends. On a phone the names rest under script, and the controls show the current name.
  - `#angie`: facts and her Behance link ("Ver su Behance", kept short so it stays under half the phone's width) beside a portrait. `#frase` is a statement: her own words from Behance.
  - `#boda`: photo-chapters on the dark band (three photographs the width of the page).
  - `#studio`: two frames of the Oli session.
  - `#destinos`: a 3×2 gallery (2 columns on a tablet, 1 on a phone). Each photograph opens the full-screen view: a `<dialog class="lb">` built on first use, with arrows, keys, swipe, a counter and "Ver la galería en Behance". Once the visitor pinches in (`html.is-zoomed`), the finger moves the page and the swipe stands aside. The tiles have no background, so the checker doesn't read them as copies of one card.
  - `#preguntas`: the four answers beside a photograph. `#consulta`: the WhatsApp form.
  - Footer: `footer--dark` with `close--type` and `brand/logo-claro.svg` (her vertical logo in bone). On a phone the logo, Sitio and Redes sit in one row (3, 4 and 5 of the twelve columns), so the footer stays one screen. Two side-by-side columns alone would fail one checker or the other: `check.mjs` places columns with the phone grid's 12px gutter, while `consistency.mjs` `split-pair` measures splits with 24px.
  - The primary button's darker fill sweeps in from the left on hover (Cinemaflow). It needs `overflow: hidden`, which lets a flex column press a button flat, so the footer's big button carries `flex: none`.
  - **Focus ring:** olive on the bone ground (the kit's), and the ground's own light ink on the hero, the dark grounds and the full-screen view, where olive fades.
- `system.js` loads `assets/moments/moments.js` because of `[data-moment]`. The page has two moments: `word-highlight` in `#frase` and `photo-chapters` in `#boda` (three screens at 1440, held by the moment). The hero enters on load through `data-enter`.
- **Kit quirk on the photo hero below 1024:** the kit's `[data-box="none"][data-tone="dark"]` rule outweighs its own tablet/phone colours, so the h1, lead and secondary button would stay white on the bone ground. The page sets them back to the ink at that width.
- A small module right after `system.js` fixes two things in the kit's phone menu without editing the kit. It names the Bodas sub-menu button in Spanish ("Ver enlaces de Bodas"; the kit writes "Show Bodas links"). While the menu is open it makes `main`, the footer and the action bar `inert`, so Tab stays inside the menu.
- Layout is the kit grid: `main > section.section > .wrap`, `.grid` with `span-N`/`start-N`. Section height is `--h` (screens on desktop) and `--hm` (screens on a phone); `g2`/`g2m` split a section into two screen-groups.
- The page gives **weddings and Angie Castro Studio** (family, maternity, newborn, personal brand) equal weight: `#servicios` holds one row for each, and `#studio` is the Studio's own section.
- A comment at the top of `<body>` records the design choices the kit "dealt" (hero, nav, footer, palette, moments). Keep it in sync when they change.
- **Logo files** (`brand/`): `logo-original.svg` and `logo-inverso.svg` are her own files, kept as given. `logo-horizontal.svg` (the nav) and `logo.svg` (vertical) were rebuilt from her geometry, with the frames' strokes set to `non-scaling-stroke` so they stay thin at any size. `logo-claro.svg` is `logo.svg` with the olive swapped for bone, for the dark footer. `favicon.svg` is the mark alone.
- **What the checker forbids, and so the page avoids** (even where a reference does it): scroll reveals, sideways scrollers or strips, `scroll-snap`, a hero with more than one background layer or controls beside its `.wrap`, and splits whose columns are off the page's one split line (`span-6`/`start-7`), or that don't start with text on the left.

## Layout rules the page is held to

These come from taste-skill's house rules and are checked by its scripts:
- **Section height:** every section is exactly 1 or 2 screens at 1440×900 (`#boda`, held by its photo-chapters moment, is 3). The hero fills the first screen alone.
- **Smaller screens:** on tablet (640–1023) and phone, sections grow instead of overlapping.
- **Content edges:** content sits on the `.wrap` lines, with equal left and right edges.
- **Photos:** no captions under photos, and no invented facts (prices, testimonials, figures).

The page CSS has width-specific rules that exist only to meet these constraints. Re-measure at several widths after any layout change:
- **1024 and up:** `#servicios`, `#bodas` and `#angie` are text-left, photo-right splits on `span-6`/`start-7`. The words run down the left column to the section's foot, and the frame on the right fills the screen's height. In `#preguntas` the head sits on its own row, and the answers spread down the left column beside the photograph.
- **1024 to 1279:** the reel's names and `#angie`'s facts sit closer. At 1024×768, `#angie` (782), `#preguntas` (1052) and `#consulta` (860) still grow past the screen; `check.mjs` reports no finding there.
- **Short laptops** (`min-width:1280px and max-height:860px`): `#angie`, `#preguntas`, `#consulta` and the footer grow past one screen when their content needs it (at 1280×720 the footer is 1.06 screens). From 1024, at most 860px tall, the footer's rows sit closer.
- **Short screens:** from 640 to 1023 the hero keeps its screen and grows past it. From 1024, a hero too short for its words grows. From 640 to 1023 and at most 600px tall, `#angie` and `#consulta` set their photograph beside the words. The `#destinos` photographs fill their tiles and give them no height, so the gallery's rows keep a least height from 640 to 1023 (160px, and 220px at most 600px tall); without it the six photographs close up to nothing on a phone held sideways. These rules sit last in the page CSS. Measured at 844×390, 667×375 and 640×400 (December 2026): no overlap, no spill and no sideways scroll. There `check.mjs` still lists `screen-height`, `hero-fold` and `hero-maxchars`, which are expected: sections grow past two such short screens.
- **Below 1024:** the photo hero's photograph is a layer under the header, and the words sit below it on the bone ground. `#servicios` shows both photographs, positioned absolutely (side by side on a tablet, stacked on a phone), so their own heights never push the section. `#bodas` stacks head, frame, controls and names (`.reel__side` is `display: contents`).
- **Phone:** the hero's photograph is 38svh, so both buttons end on the first screen. `#servicios`, `#angie`, `#destinos`, `#preguntas` and `#consulta` are 2 screens (`--hm: 2`); `#bodas` and `#studio` are 1. `#studio` is one screen because its two photographs are landscape: in two screens each frame stood 592px tall and showed a blurred slice. Its rows are at least 188px, so it grows on a short phone.

## The form (`#consulta`)

The kit validates the fields; the page adds the rest, in the last block of its own CSS and the small script before `system.js`:
- **Status line:** `data-fix` holds the "Datos por completar: {n}." text. The kit writes the count once, on send, so the script keeps it in step with the fields. When WhatsApp opens, the script writes the success text there.
- **Photograph:** from 1024 it runs to the section's foot, so at 1440×900 the errors under the fields don't resize it. On a shorter screen the section grows with them.
- **Phone:** the action bar hides while the form has focus, so it never covers a field or the send button.
- **Select:** the arrow is drawn by the page (`.field:has(> select)::after`), because the browser's own sat against the edge.

## Line breaks

`&nbsp;` holds together the words that read badly when a line splits them ("Las Vegas", "Angie Castro Studio", "y de estudio", the couples' names). Look at 1440, 1024, 820, 390 and 320 before adding one: in the hero's h1 a longer unbreakable group adds a third line at 820, and in a long paragraph it leaves a ragged gap.

## Photos

All photos are Angie's own, from her Behance (`data-source="client"`):
- **Originals:** `photos/hd/*.webp`, 1400px wide.
- **Responsive copies:** `photos/hd/s/NAME-{480,640,800,960,1100,1200,1300,1400}.jpg`, not every width for every photo. They were made with macOS `sips` (`sips -s format jpeg -s formatOptions 60 --resampleWidth 1100 in.webp --out out.jpg`) because the machine has no cwebp, ImageMagick or ffmpeg.
- **`srcset`/`sizes`:** every `<img>` lists them, tuned so object-fit crops aren't upscaled on a phone and images aren't oversized at 1440. Below-the-fold images use `loading="lazy"`. After adding or re-cropping a photo, update its `srcset`/`sizes` and re-run the perf and consistency checks.
- **Crops:** `--pos` (or `object-position`) on each photograph was set by eye against the frames at 1920, 1440, 1366, 1024, 820 and 390. The `#destinos` tiles go from 1.2:1 to 2:1, so hats and faces near a photograph's top edge need a low vertical value. `squad-group` and `kp-veil` have no heads in her own framing.
- **Wide screens:** from 1600px a frame beside the words is 628 wide and up to 890 tall, so the landscape photographs ask for more there (`(min-width: 1600px)` in their `sizes`).
- **Weight:** the kit's `system.js` turns every `loading="lazy"` image eager once the page has loaded (so no frame is ever empty), so a visit downloads every photo: about 4,335 KiB on a phone (DPR 3) and 4,205 KiB on a laptop (DPR 2), measured on the redesign in December 2026. So each `srcset` should offer the lightest file that fills its box:
  - Some originals are far heavier than their copies. `bride-choker.webp` is 777 KB, so its largest choice is `s/bride-choker-1300.jpg` (439 KB); at quality 50 the film grain smooths away.
  - `bride-window` (the Bodas menu card) is hidden below 1024, so its `sizes` gives 150px there.
  - The redesign added copies sized to the checks: `bride-chair-800` and `bride-choker-800` (quality 45 and 50), `oli-face-800`, `kp-confetti-1300` (quality 50; the 1400 is 373 KB), `lm-groom-750`, `kp-veil-780`, `kp-confetti-780` (the photo-chapters frames on a phone), `lm-dance-1100`, `ma-kiss-800` and `ma-kiss-1100`.
  - Measured by `perf.mjs` (DPR 1), December 2026: images 2,231 KiB at 1440 and 1,357 KiB at 390. The hero's three waiting photographs load only when the slideshow reaches them.
  - `perf.mjs` fails an image over 2.2× its shown width, while the consistency check fails one that a crop blows up. On a phone the photo-chapters frames (342×496) need about 744px, so their `sizes` is `190vw` there (and `185vw` on a tablet, where the frames stand taller than wide). The `#preguntas` and `#consulta` photographs are `190vw` on a phone, and `#preguntas` asks for 1100px from 1024 to 1279.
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

`.taste-skill/` (gate state, reports, waivers) and `shots/` are gitignored. The redesign passed the gate (`GATE: PASS`, December 2026) with no waiver in use. Two waivers are kept:
- **`copy-fact` on `h1#hero-h`:** its place pattern only recognises English prepositions, so it misses "en Querétaro". The redesign's first screen no longer trips it.
- **`forms` on `#consulta form`** (full consistency run only; `--quick` and the gate skip it): when the checker serves the page, it looks for any form action's path as a local file, so the external `wa.me` link always reads as missing. `form-send` passes.
- **Fresh clone:** recreate them in `.taste-skill/waivers.json` as `[{"check","target","reason"}]`.

The impeccable design-hook detector's suppressions are committed in `.impeccable/config.json`, each with the measured evidence.

## Still waiting on the client

- **WhatsApp number:** the `#consulta` form posts to `https://wa.me/524421066223`, Angie's number (52 for Mexico, then her 10 digits), given in December 2026 and possibly not her final one. It lives only in the form's `action`, and an HTML comment marks it. A small script before `system.js` turns the fields into one `?text=` message once the kit's validation passes. If she gives another number, change it there.
- **Content:** no portrait of Angie, no prices and no testimonials. Don't invent them.
