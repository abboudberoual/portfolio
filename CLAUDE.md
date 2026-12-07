# Aboud Beroual – portfolio (notes for Claude Code)

> **Dec 7, 2026: redesign live.** `index.html` is now a self-contained page (its CSS and JS are
> inline; it no longer uses `assets/css/site.css`, `assets/js/site.js` or `assets/js/i18n.js`).
> It is English only and light only for now; French and dark theme are to be restored. Edit
> `index.html` directly. The previous version is kept at the git tag `pre-redesign-2026-12-07`
> (restore with `git checkout pre-redesign-2026-12-07 -- index.html`).
> What changed: full-width chapter openers (own photos, a looping engine video for Hardware,
> credited Unsplash/NASA images for Software, Experience and the footer), a filmstrip of real
> pictures per project, the L1 build as an opt-in scroll sequence, a right-edge "where you are"
> tick rail, alternating project bands, tech-stack logo chips (a 41-icon Simple Icons subset in
> `assets/fonts/si-subset.woff2`) and "More details" toggles. The sections below describe the
> previous version; their content rules (facts, privacy, voice, no placeholders) still apply.
> No impact numbers for the Canadian Space Agency role (owner's request, Dec 2026).

A one-page personal engineering portfolio. Static, no build step, no dependencies.
Live at **https://abboudberoual.github.io/portfolio/** (GitHub Pages project site, so the
page lives under `/portfolio/`: **every URL in the site must be relative**, never start with `/`).

## File map

```
index.html              All content, in English. Sections are marked with comment banners.
assets/css/site.css     All styles. Design tokens (light + dark) at the top.
assets/js/i18n.js       French strings (I18N.fr), grouped by section, plus the few
                        English strings that scripts create (I18N.en).
assets/js/site.js       Language switch, theme switch, lightbox, L1 build slider,
                        Lectern strip arrows, landing toy, VTOL landing-page link, project tiles,
                        contents rail highlighting. Numbered blocks, one job each.
assets/img/             Photos, print time-lapse (mp4 + poster), Lectern screenshots,
                        CAD views and renders (WebP), and:
                        - figures made by the projects' own code: vtol-flight, vtol-montecarlo, vtol-spread,
                          alchemy-sim, h2-map, h2-intensity (see rule 1);
                        - school logos on white: logo-concordia, logo-nus, logo-moncton
                          (no Canadian Space Agency logo: it is a protected Government of
                          Canada mark; the CSA photos are fine);
                        - exchange photos: nus-campus, singapore-marina-night, singapore-ride;
                        - CSA photos: csa-welcome, csa-moon.
assets/favicon.svg      Tab icon (flight arc with the apogee dot).
assets/Aboud_Beroual_Resume.pdf
.nojekyll               Tells GitHub Pages to serve files as they are.
README.md               Short guide for humans.
```

Page order: header, hero (name, one line, photo), then three groups, then Experience
(with Education and Recognition), About, Contact (the footer).

Each group is one `div.tiles` grid; the order inside it is the order on the page:

| Group (`<section class="section group">`) | Flagship row | Rows of three |
|---|---|---|
| Hardware `#hardware` (4) | L1 high-power rocket `#l1-rocket` (`case-wide`) | self-landing rocket `#lander`, Space Concordia structures `#aft-section`, smart trainer controller `#vt-1` |
| Software `#software` (5) | rewards routing `#alchemy`, lecture-notes extension `#lectern` (`case-half`) | CSA document review app `#reviewhub`, AI endurance coach `#cadence`, patents `#patents` |
| Research `#research` (5) | satellite AI study `#alphaearth`, energy transition article `#article` (`case-half`) | hydrogen for GA airports `#hydrogen`, cardiac view classification data `#ultrasound`, spaceport siting `#spaceport` |

## Project tiles (owner's choice, option C, Nov 2026) — the current project layout

Replaces the case cards (option A). The owner disliked cards side by side at different heights.

- **Grid:** six tracks. A normal tile spans two (three per row, all the same height),
  `case-half` spans three, `case-wide` spans the row. Each group leads with its most impressive,
  best documented project: one wide tile when the count leaves one over (4 projects), two half
  tiles when it leaves two over (5), then rows of three. Keep rows full: if a project is added or
  removed, re-pick the flagship row so every row of three stays complete. Two columns below
  900 px (a lone last tile spans the row: site.js marks it `is-last-odd`), one below 600 px.
- **Anatomy of every project**, `<article class="case [case-wide|case-half]" id="X">`:
  1. `div.tile`: `div.tile-fig` (decorative thumbnail, `aria-hidden`, `alt=""`; classes
     `tile-row` for whole photos side by side with `style="--r:w/h"`, `tile-contain` for
     outside figures on white, `tile-phone(s)` for phone screens, `tile-illus` for a copy of the
     token illustration), `ul.chips`, `h3#X-h > a.tile-link[href="#X-d"]` (the `data-i18n` key
     sits on the link, not the h3), `p.lede`, `span.tile-cue` (Details / Close, both translated).
  2. `div.case-detail#X-d` (the panel): `div.dt-gallery` (picture first: `div.dt-row` rows of
     figures whose `style="--r:…"` is the summed width / height of their pictures, so a row
     shares one height and nothing is cropped; at most three per row; `div.dt-block` for the
     build slider, screenshot strips and photo rows), then `div.dt-cols` (Results = `dl.nums`
     with REAL numbers only | What I did = bullets | `div.stack` + `p.actions`; columns
     without content are left out and the class says how many: `dt-cols-2`/`-3`), then
     `div.dt-more` (architecture figure, widgets, extra notes).
- **Behaviour (site.js block 10):** with JavaScript the panels are hidden; choosing a tile moves
  its panel into the grid after the last tile of the same visual row (full width, a small ink
  notch points at the tile), one panel per group, Esc or the close button closes it. Rail,
  "Contents" and shared `#id` links open the project. Without JavaScript every project reads in
  full, one after another. Nothing animates.
- The panel is minimal: no boxes inside it, pictures lead, the one yellow mark is the primary
  button.
- `figure.arch` (self-landing rocket, Alchemy, satellite AI): lanes of nodes, each node a tool logo from
  `assets/img/logos/` (Simple Icons, CC0, applied as a CSS mask so it takes the ink colour in
  both themes), a name and one short line. The agentic workflow is always a lane.
- `figure.illus` is the token-only illustration for projects with no screenshots (the CSA
  review app, patent classification). It is labelled as an illustration.
- Thumbnails and lead pictures: the rocket is shown whole (never cropped); the bike trainer and
  the AI coach lead with their software screens; Alchemy leads with the extension at a fictional
  checkout (`assets/img/alchemy/`, fictional store and cards only; never an image showing a real
  person's name). The OpenRocket profile had its title strip (an internal rocket name) cropped off.
- Spaceport siting (`#spaceport`, repo `canadian-spaceport-siting`, public): Phase 1, no results
  yet, so no numbers; its figures in `assets/img/spaceport/` are the repo's own code output
  (`analysis/orbital_geometry.py`) and its Sentinel-2 scene; the 1968 Churchill photo is a CSA
  image credited in the caption. Add the study page link only once its GitHub Pages URL is confirmed.
- New strings live in `I18N.fr.case` (keys `case.<project>.*`); panel headings in `I18N.fr.projects`.

## Full-bleed design language (owner request, Nov 2026) — overrides older "quiet editorial" notes
- **Hero** (`section.hero#top`, outside the `.page` grid): the Level 1 flight photo
  (`assets/img/bands/hero-launch*.jpg`, cropped from the owner's original) fills the window;
  the text sits on the sky at the left in fixed dark colours (`--sky-ink`, `--sky-muted`), so it
  reads in both themes. Below 760 px the photo sits above the text.
- **Key figures** (`section.keyfigs`): one dark band (`--band-dark`) of four real numbers, each
  also stated in its project card. Yellow appears only as the thin rule beside each number.
- **Chapter bands**: each group opens with `div.band` holding the chapter header in white over
  a photo and scrim (`band-parts`, `band-desert`; Software uses `band-plain`, solid dark). Bands
  run from the content column to the window's right edge from 1100 px (the rail keeps its
  column) and edge to edge below. An About band (`band-swim`) sits before About. Each photo band
  carries a one-line `p.band-credit`. Photos are never recoloured; only the scrim darkens them.
- New projects go in as tiles (see above). The AlphaEarth study (`#alphaearth`) leads
  Research; its figures in `assets/img/alphaearth/` are copied unchanged from the
  `alphaearth-airport-solar` repo's own output (rule 1 applies).

## Contents: the left rail and the "Contents" menu

- **1100 px and up:** `nav#rail`, a sticky left column listing the groups and their projects,
  then Experience, About, Contact. The header then holds only the name and the language and
  theme controls.
- **Below 1100 px:** no rail. The header has a "Contents" disclosure (`details#toc`) with the
  same links; it opens as a panel under the header.
- Both are plain anchor links and work without JavaScript. Block 9 of `site.js` only marks
  where the visitor is (one IntersectionObserver band under the header): `aria-current="location"`
  on the link, `.is-current` on its group. It reads its targets from the links, so it never
  needs editing for a new entry.
- **To add a project to the contents:** give its `<article>` an `id`, then add
  `<li><a href="#id" data-i18n="...">Name</a></li>` under the right group in BOTH lists
  (`ul.toc-list` in the header and `ul.rail-list` in `nav#rail`). Keep the two lists identical
  and in page order. Reuse the project's title key when the label is the title; short labels
  live in `I18N.fr.rail`, group names in `I18N.fr.groups`.
- **The margin column** (`--aside`, section names and project status) sits beside the content
  at 960–1099 px and from 1320 px (rail + margin column + content). From 1100 to 1319 px it
  folds above the content so the rail and the text both have room. Change these breakpoints
  together (`site.css`: "Contents" and "Sections").

## Rules that matter most

Before every publish, scan the rendered page (English and French, `<details>` opened, alt text
included) for placeholder words and for text addressed to the owner; fix any hit before pushing.


1. **Facts.** Never invent or "improve" a number, date, claim, user count, quote or result.
   The text on the page was verified by the owner; treat it as the fact base. You may cut or
   rephrase; anything new must come from the owner. The landing toy is a simplified JavaScript
   illustration and must stay labelled that way; its output is never a project result.
   The two `vtol-*.webp` figures are the opposite: real output of the Python simulator
   (repo `scoudouc`, `sim/examples/land_s2.py`, seed 1), saved from its own Matplotlib
   functions. Regenerate them from the repo; never redraw or restyle them by hand.
   The same goes for the three other code-made figures: `alchemy-sim.webp` (per-profile output
   of the Alchemy simulator, `packages/engine/simulate.py` in the private Alchemy repo),
   `h2-map.webp` and `h2-intensity.webp` (Matplotlib, from the hydrogen dashboard repo's own
   data files and its `get_electricity_kpis` function). They come from the repos' own code and
   data: regenerate them there, never redraw, recolour or crop them, and keep the numbers in
   their captions equal to what the figures show.
2. **English and French move together.** Any change to an English string in `index.html`
   needs the matching change in `assets/js/i18n.js`, in the same commit. New text needs a
   `data-i18n` key and a French entry. Ask the owner (a native French speaker) to proofread.
3. **Privacy.** No phone number anywhere. No internal Canadian Space Agency system names or
   screenshots. The Alchemy repository is private: link only its landing page, never a repo.
   Any Alchemy example shown must use fictional cards and merchants.
   Do not name Yanis Djeridi (or any collaborator) on the page, and do not add "my idea" /
   "mon idée" credit lines (owner's request, Nov 2026).
   **Titles and contents labels are descriptive, never internal names** (owner's request,
   Nov 2026): no "Scoudouc" anywhere visible; Alchemy, Lectern, Cadence, ReviewHub, VT-1 and
   Averell 1 do not appear as titles or rail labels (the product name may appear once in the
   body where it is needed, e.g. the store listing or landing-page link). The ids stay as they are.
4. **The page is published (it is on the owner's LinkedIn). No placeholders, ever.** Nothing
   visible may say "coming soon", "à venir", "TBD", "TODO", "[X]", "pending", "placeholder", or
   show an empty frame or dummy text. If something is not ready, leave it out entirely and add it
   when it exists. Unknown numbers are omitted, not bracketed.
5. **Voice: the owner addressing the public.** All visible text is written by Aboud for visitors:
   first person ("I designed…", "I built…") or neutral project description. Never text addressed
   to the owner (no "check this", "add your…", "replace with…", "you should…", review notes or
   instructions). "You" may only mean the visitor (e.g. "the wallet you already have").
   Instructions for the owner belong in this file, the README or HTML comments, never on the page.
   Alt text may describe him in the third person ("Aboud speaking…"), as alt text conventionally does.
6. **Relative URLs only** for local files (`assets/...`). Absolute URLs are used only for the
   canonical / Open Graph tags in `<head>` and for external links.

## Content and translations

- English is the HTML: it is what works without JavaScript and what search engines read.
- `data-i18n="section.key"` on an element: its inner HTML is replaced by `I18N.fr.section.key`.
  Do not nest a `data-i18n` element inside another one (the outer replaces the inner).
- `data-i18n-attrs="alt:section.key, aria-label:section.key"` translates attributes
  (alt text, aria-labels, titles, and the CSA link `href`).
- Strings built in `site.js` (widget buttons, canvas labels) go through `t('ui.key')` and
  exist in both `I18N.en` and `I18N.fr`.
- `<title>`, meta description and Open Graph text are in `I18N.fr.meta`.
- French style: natural Québec French, not literal. `&nbsp;` before `% $ :` and inside
  numbers (`2&nbsp;100&nbsp;pi`, `8,8&nbsp;%`, `14&nbsp;$`), abbreviated months
  (`janv.`, `oct.`), no space before `;` `?` `!`. Product names and tech terms stay as they are.
- Language choice: saved choice (`localStorage.lang`), else `?lang=fr` / `#fr` deep link,
  else the browser language, else English. The inline script in `<head>` and block 2 of
  `site.js` share these rules; keep them in sync.
- A quick check that every key has a French string: search `index.html` for `data-i18n` keys
  and confirm each exists in `i18n.js` (a missing key silently falls back to English).

## Things the owner edits in one place

- **VTOL landing-page URL:** `VTOL_LANDING_URL` at the top of `assets/js/site.js` (block 0).
  Empty string = nothing is shown (no placeholder). Paste the full `https://` URL and the
  project gets its primary "Landing page" button, in both languages. Nothing else to change.
- **"Last updated"** date: `contact.updated` in `index.html` and in `i18n.js`.
- **A new project:** copy an `<article class="case">` inside its group's `div.tiles` (anatomy
  above), keep the rows full, then add it to the contents (both lists, see above). Images always carry real
  `width`/`height` and `loading="lazy"` (except the hero photo).
- **Charts and maps in an index entry** (must not be cropped): `<div class="row-figs" data-zoom>`
  holding two `<figure class="plot">`, as in the hydrogen entry. A single chart in a featured
  project: `<figure class="plot plot-solo">` with an `a.zoomable` (Alchemy).
- **School logos** (Education): `<span class="logo">` with the image, `alt=""` (the school is
  named beside it), on `li.has-logo`. Small white tile, hairline border, nothing else.
- **Photo strips** (CSA entry, NUS exchange): `<figure class="strip" data-zoom>`; each link's
  inline `flex` value is the photo's width / height, so the photos share one height uncropped.
- **L1 build photos:** the `<ol id="build-list">`; the script builds the slider from it.
- **Phone screenshot strip** (Cadence): the Lectern `.shots` component with `class="shots shots-phone"`; block of `site.js` handles every `.shots` strip. Cadence also has a click-to-play tour video (`assets/img/cadence/tour.mp4`, poster, `loop muted controls`, `preload="none"`); nothing autoplays.
- **Pictures in an index entry:** a `<div class="row-media" data-zoom>` of links to 3:2 images
  (three per line), then a one-line `<p class="row-cap">`.
- **Toy constants:** block 7 of `site.js`. If they change, update the "How the toy works"
  note in `index.html` and `vtol.toyHow` in `i18n.js`.

## Design rules (do not drift)

The look is quiet and editorial: left-aligned, lots of whitespace, few boxes.

- **Tokens** live on `:root` in `site.css`. The dark values appear twice on purpose (system
  preference block and `[data-theme="dark"]` block): change both together. Use tokens, never
  raw colours, in new CSS.
- **Palette:** overcast-sky ground (`--bg`), slate ink (`--ink`), one muted grey (`--muted`),
  hairlines (`--rule`), and ONE accent: flight yellow (`--accent`), from the Averell 1 rocket.
- **Accent usage:** fills and marks only, never text colour. It appears on primary buttons
  (one per project at most: the landing-page / install / read call to action), status dots,
  the apogee dot in the logo, the build slider thumb, the key research bar and link hover. If a new
  element wants the accent, something else should probably lose it.
- **The rail carries no accent.** Its "you are here" mark is a 2 px ink bar on the hairline
  track, plus ink text; the current group's name turns from muted to ink. Do not add a yellow
  dot or highlight there: the status dots sit right next to it.
- **Type:** Radio Canada Big (display: hero line, project titles, big numbers) and Radio
  Canada (everything else), from Google Fonts, with system fallbacks. Two families, no third.
  Sentence case. No all-caps labels, no letter-spaced eyebrows.
- **Spacing:** sections are separated by a hairline and generous padding
  (`clamp()` values in `.section`, `.project`). Wide screens use a 200 px left margin column
  (`--aside`) for section names and project status; keep it. The contents rail (`--rail`)
  sits to its left from 1100 px.
- **Signature details:** the apogee logo (flight arc with the yellow dot) and the filled-dot /
  ring status marks. Keep them few. Do not add more decorative motifs. (The flight-line
  diagram under the hero was removed at the owner's request; do not bring it back.)
- **Hero:** the name is the headline. One short line under it, then the links. Keep it short.
- **Icons:** one set, defined once as CSS masks at the top of `site.css` (16 px grid, 1.5 px
  stroke, text colour). `data-ico="github|linkedin|mail|download|prev|next"` puts one before
  the text; `class="ext"` adds the outbound arrow after it. Add to that set; no icon fonts,
  no second style.
- **Outside figures** (Matplotlib output, CAD views, app screenshots) are shown as they came
  out of the tool, on their own background, inside a hairline border. Do not recolour them.
- **Motion:** nothing moves on its own. Things move only in response to the visitor.
  Respect `prefers-reduced-motion`.
- **Widgets:** three, no more: L1 build slider (with previous / next arrows), Lectern
  screenshot strip, landing toy (now folded inside a disclosure under the real simulator
  figures), plus the lightbox they share. Everything must stay readable with JavaScript off.
  The contents rail / "Contents" menu and the project tiles are navigation, not widgets.
- **Figures and diagrams on the page:**
  - from the projects' own code (white ground, hairline border, zoomable, never redrawn):
    the two VTOL simulator figures, the Alchemy simulator chart (`alchemy-sim.webp`) and the
    two hydrogen dashboard figures (`h2-map.webp`, `h2-intensity.webp`);
  - drawn in the page's own style: the Alchemy confidence-tier bar, the research bars, and
    the Alchemy agent operating model (`<figure class="flow">`: hairline boxes of real text
    joined by small inline-SVG arrows, theme tokens only, every label with a French twin).
    The diagram shows only what the text states: scheduled AI agents (nightly: data
    maintenance, merchant dictionary, retry pass; weekly: orchestrator); data changes are
    committed only if the CI checks (validator and 17 unit tests) pass; code changes arrive
    as pull requests the founders approve. Do not add components to it.
  - the VTOL program architecture (`#lander`): two `figure.flow` diagrams, "How I architected the
    program" (shared library → simulator lane and thrust-stand lane) and "The agents that build it",
    drawn from the scoudouc repo (README, ops/agent-operating-model.md, hardware/test-stand-v3,
    firmware/test-stand), plus `vtol-spread.webp`, real simulator output (sim/examples/t010_spread.py).
    Projects lead their build details with an "Architecture:" line where the repo shows one.
- **Do not drift into:** cream + serif + terracotta; near-black + neon accent; purple/blue
  gradients; Inter or Space Grotesk; emoji; centred everything; rounded shadow cards;
  hatching, title blocks or other "engineering drawing" ornaments (the previous design).
- **Accessibility floor:** semantic landmarks, skip link, visible focus ring, AA contrast in
  both themes, keyboard-operable controls, alt text in both languages, no horizontal scroll
  down to 360 px.

## Theme

No `data-theme` attribute = follow the system. The header control sets
`<html data-theme="light|dark">` and saves it in `localStorage.theme`; "system" removes both.
The inline script in `<head>` applies the saved choice before first paint.

## Preview locally

The page must be served over HTTP. From the folder that *contains* `portfolio/`:

```bash
python -m http.server 8000
# open http://localhost:8000/portfolio/     (French: add ?lang=fr)
```

Or use the VS Code "Live Server" extension on `index.html`. Check light and dark, English
and French, at about 1440 px and 390 px wide before publishing.

## Publish

Commit to `main` and push. GitHub Pages deploys from `main` / root in about a minute.
Do not add a `CNAME` file unless the owner has bought a domain.
