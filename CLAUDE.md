# Chalkboard Research — Brand & Technical Reference

This document is the source of truth for all brand assets and the working conventions
for this repo. It is loaded automatically by Claude Code at the start of every session.

## Working conventions

- **Everything committed here is published.** Cloudflare Pages serves the whole repo,
  so every committed file is publicly downloadable at chalkboard-research.com/<path>.
  Client content, client document builders, and private tooling never go in this repo —
  they live in chalkboard-core (private) or the client's own repo.
- **Render assets (Kary's step):** `docker run --rm -v "$(pwd):/work" chalkboard-render` from the repo root.
  One-time build: `docker build -t chalkboard-render .` Rendering is Kary's step, run in her
  own Terminal. Agent sessions edit the SVG sources and render.py, then stop and give Kary
  the render command in one copyable block (starting with `cd ~/Codebase/chalkboard-research-site`),
  and never run docker themselves. Docker Desktop must be running
  when Kary renders. After she renders, a session may view the output PNGs with the Read
  tool and check their dimensions against the "Per-asset render settings" table.
- **Git:** agent sessions commit locally and never push; Kary pushes. The site auto-deploys on push via Cloudflare Pages.
- **og-image versioning:** if LinkedIn caches a stale og-image, increment the filename
  (og-image-v3.png → og-image-v4.png) and update the reference in index.html, apps/index.html, render.py, and this file.

---

## Business

**Name:** Chalkboard Research LLC  
**Service mark:** Chalkboard Research℠ (in use since June 2026; Wayback Machine snapshot on file)  
**Tagline:** Drawing Insights from Your Data  
**Owner:** Kary Myers, PhD  
**Email:** kary@chalkboard-research.com  
**Location:** Santa Fe, New Mexico  
**Website:** https://chalkboard-research.com  
**GitHub repo:** km3uandrew/chalkboard-research-site (Cloudflare Pages, auto-deploys on push to main)

---

## Brand Colors

| Name    | Hex       | Use |
|---------|-----------|-----|
| Blue    | `#56B4E9` | Center boxplot IQR outline; accent |
| Pink    | `#CC79A7` | Left boxplot IQR outline |
| Green   | `#009E73` | Right boxplot IQR outline; email link color |
| Charcoal| `#2b2b2b` | Wordmark, name, whiskers, medians |
| Readable gray | `#4a4a4a` | Body text, tagline, secondary text in rendered images |
| Background | `#ffffff` | White — all assets use white background |

These are colorblind-friendly (Wong palette).

---

## Typography

The brand sans-serif is **Jost** (a Futura revival; Google Fonts, OFL). It replaced
Josefin Sans on 2026-07-17. The wordmark weight is **Jost wght 600** — approved from a
weight-ladder render of static instances. Body serif remains **Lora**.

**Two-font reality:** the web page uses Google-Fonts-served variable Jost, where numeric
weights (300/400/600) work normally in browsers. Rendered images cannot reach weight 600
through `font-weight` (see Rendering Pipeline), so the Docker image builds a static
wght-600 instance registered under the family name **"Jost W600"**; wordmark-weight text
in the SVG sources uses `font-family="Jost W600"` with no font-weight attribute, and
lighter text uses plain `font-family="Jost"` (renders as Regular).

**Historical note:** assets rendered before 2026-07-17 were effectively Josefin Sans
wght 700 despite the documented "SemiBold 600" (the old pipeline silently snapped 600 to
Bold), so old renders should not be used as weight references.

### Web (index.html)
- **Headlines / wordmark:** Jost weight 600, all-caps, letter-spacing 0.1em
- **Tagline:** Jost Regular (weight 400), all-caps, letter-spacing 0.18em, padding-left 5px (optical compensation for round left edge of "C" in wordmark above vs straight "D" in tagline)
- **Body text:** Lora Regular (weight 400), 18px, line-height 1.75
- **Name (Kary Myers, PhD):** Jost weight 600, 15px, all-caps
- **Contact / location:** Jost, 15px / 14px, all-caps
- **Footer (LLC line):** 11px, color `#c0c0c0`
- **"Let's talk" button (in the header):** Jost weight 600, 14px, all-caps, charcoal text, 2px sky outline, sharp corners, no fill; it fills with sky under a pointer. Text is never sky on white, because the contrast is only 2.3 to 1
- Google Fonts import: Jost (300, 400, 600) + Lora (400)

### Rendered images (cairosvg)
All rendering is done via Docker — see the Rendering Pipeline section. Font handling is
managed inside the Docker image (including the "Jost W600" static instance built by
`instance_fonts.py`); no local font installation is required.

---

## Logo: The Boxplot Mark

The logo is three boxplots (Concept 2: colored IQR outlines, charcoal whiskers and median).
The mark geometry is embedded directly in each asset SVG in `_source/`, the inline SVG in
`index.html`, and `deck/mark.svg`.

**Cross-repo duplicate:** the lockup geometry in `_source/signature-logo.svg` was historically
duplicated by `draw_lockup()` in chalkboard-core's reportlab module, now retired and frozen
at the Josefin-era render. This SVG is the sole live source of the regular lockup, and
that module needs no sync unless it is revived (chalkboard-core carries a gated backlog
entry for that case). The small-size lockup (`_source/chalkboard-lockup-small.svg`,
below) holds its own copy of this SVG's mark and divider, and Chalkboard Research's apps
hold a copy of that file.

### Design rules (hard-won):
1. **Drawing order:** all whisker lines and median lines draw BEFORE the rect (box outline),
   so the box stroke renders on top, cleanly covering line endpoints.
2. **Uniform stroke widths:** all elements (whiskers, medians, box outlines) use the same
   stroke width per boxplot. No heavier medians or thicker boxes.
3. **Median reach:** median x-coordinates match the box's nominal edges exactly
   (e.g. left box: x1=7, x2=32.2). The box stroke's half-width covers the endpoints.
   Do NOT extend beyond nominal edges (overcorrection) or pull in (too short).
4. **Whisker length:** top whisker ends at (box_top - half_stroke_width) so it doesn't
   enter the box interior. Bottom whisker starts at (box_bottom + half_stroke_width).
5. **No fill** on any box — stroke only, fill="none".
6. **Optical alignment:** tagline "DRAWING INSIGHTS FROM YOUR DATA" is nudged 2-3px right
   relative to "CHALKBOARD RESEARCH" to compensate for the round left edge of "C" vs "D".

### Master logo coordinates (112×95 viewBox):

Pixel-snapped 2026-07-07: every stroke-width is 2 and every centerline/edge coordinate
is an integer, so strokes land exactly on pixel boundaries at 1× (and any integer
scale). Box widths are even so the whisker centerline is an integer at the box center.
Do not reintroduce fractional coordinates or stroke widths.

**Left boxplot — pink (#CC79A7), stroke-width 2:**
- Top whisker vertical: x=20, y1=14, y2=24
- Top whisker cap: x1=10, x2=30, y=14
- Median: x1=7, x2=33, y=42
- Bottom whisker vertical: x=20, y1=65, y2=78
- Bottom whisker cap: x1=10, x2=30, y=78
- IQR rect: x=7, y=25, width=26, height=39

**Center boxplot — blue (#56B4E9), stroke-width 2:**
- Top whisker vertical: x=56, y1=6, y2=19
- Top whisker cap: x1=43, x2=69, y=6
- Median: x1=41, x2=71, y=43
- Bottom whisker vertical: x=56, y1=74, y2=88
- Bottom whisker cap: x1=43, x2=69, y=88
- IQR rect: x=41, y=20, width=30, height=53

**Right boxplot — green (#009E73), stroke-width 2:**
- Top whisker vertical: x=92, y1=17, y2=27
- Top whisker cap: x1=82, x2=102, y=17
- Median: x1=79, x2=105, y=46
- Bottom whisker vertical: x=92, y1=63, y2=76
- Bottom whisker cap: x1=82, x2=102, y=76
- IQR rect: x=79, y=28, width=26, height=34

(The signature-logo lockup uses its own slightly different integer geometry —
see `_source/signature-logo.svg` — with the same design rules.)

### Lockup text block (signature-logo.svg)

The lockup stacks the wordmark over the tagline, matching the web header and the
og-image. Proportions were derived from `og-image.svg` so all three read as the
same lockup at different sizes:

- Wordmark: `font-family="Jost W600"`, font-size 26, letter-spacing 3, x=146, baseline y=47
- Tagline: `font-family="Jost"`, font-size 11, letter-spacing 2 (0.18em, matching the
  web tagline's tracking), fill `#4a4a4a`, x=149, baseline y=67
- The 20px baseline-to-baseline gap and the tagline's 0.68× width relative to the
  wordmark both match the og-image ratios. Cap height in Jost is 0.7em, so the
  block spans y 28.8–67 and centers on 47.9 against the 96-tall canvas.
- The tagline's +3px x offset is the design-rule optical nudge (round "C" above vs
  straight "D" below), scaled down from og-image's +5px at font-size 46.

The tagline was added 2026-08-28. Because the deck lockup renders from this same
source, `deck/lockup.pdf` and `deck/lockup-2x.png` carry the tagline too.

### Small-size lockup

`_source/chalkboard-lockup-small.svg` is the side-by-side lockup for small sizes on
screen, designed 2027-01-01. The design is final.

- Use it where the lockup shows at about 260 to 360px wide, as in Chalkboard Research's
  apps. There the regular tagline is too small to read. The email signature and the
  slide decks keep the regular lockup.
- It is drawn for light backgrounds. The background is transparent.
- The mark and divider are copied from `_source/signature-logo.svg`. If the mark
  changes, regenerate this file too.
- The text is outlined paths, not live text, so it can't be edited as text and needs
  no fonts.
- viewBox: `12 3 528 90`. The text coordinates below are in `signature-logo.svg`'s own
  coordinates.
- Build values:

  | Line | Font | Size | Tracking | x | Baseline y | Color |
  |------|------|------|----------|---|------------|-------|
  | CHALKBOARD RESEARCH | Jost 600 | 26 | 3 | 146 | 45.8 | `#2b2b2b` |
  | SM | Jost 500 | 10.5 | none | 523.9 | 34.9 | `#4a4a4a` |
  | DRAWING INSIGHTS FROM YOUR DATA | Jost 400 | 14.5 | 1.89 (0.13em) | 149 | 68.2 | `#4a4a4a` |

- It differs from the regular lockup on purpose: the tagline is 14.5 instead of 11,
  about a third larger, with tighter tracking so it stays shorter than the name. Both
  lines moved by about a unit so the text block stays centered on y 47.9. Don't
  "correct" it to match.
- The service mark symbol is the letters S and M, with their tops level with the name's
  capitals. It is larger and heavier than the website's (0.32em), which was too faint at
  this size. Of the logo files here, only this one carries the symbol. If the service
  mark symbol ever changes, change it here as well as on the website.

### Square lockups

Two square versions of the stacked lockup (mark over wordmark over tagline), designed
2026-12-20: `_source/chalkboard-lockup-square.svg` (general use, close to the stacked
mobile layout on the website) and `_source/chalkboard-lockup-square-invoice.svg`
(QBO invoices only). The designs are final.

- The mark geometry comes from `deck/mark.svg`. If the mark changes, these two SVGs
  must be regenerated too.
- The text is outlined paths, not live text, so it can't be edited as text and needs
  no fonts at render time. The invoice tagline uses Jost 500, which the Docker image
  doesn't provide as a static instance.
- Build values, on a 600×600 canvas. Widths are ink widths, each line is centered on
  x=300, the whole block is centered vertically, and gaps run from the bottom of the
  element above to the cap top:

  | Version | Mark scale | Wordmark | Tagline |
  |---------|-----------|----------|---------|
  | Regular | 3.0 | Jost 600, size 39.5, tracking 0.1em, width 552, gap 54, `#2b2b2b` | Jost 400, size 19.7, tracking 0.18em, width 450, gap 24, `#4a4a4a` |
  | Invoice | 4.2 | Jost 600, size 41.8, tracking 0.1em, width 584, gap 46, `#2b2b2b` | Jost 500, size 26.1, tracking 0.14em, width 584, gap 24, `#2b2b2b` |

- The invoice tagline departs from the brand spec on purpose, for small-size
  legibility (wider, bolder, darker). Don't "correct" it, and don't use the invoice
  version anywhere but invoices.
- The service mark symbol is left off both, because it would be illegible at small size.
- SVGs downloaded from claude.ai arrive with an embedded C2PA content-credentials
  block, which changes their checksum; it was removed from these two files on
  2026-12-20, by Kary's choice.
- QBO note (2026-12-20): a 1200×1200 JPG of the regular version looked too
  low-resolution on an invoice; the 3000×3000 JPG of the invoice version looks good.
  Design and pixel size changed together, so which one fixed it is unknown.

---

## Asset Inventory

Assets are organized by use: `web/` (site images), `linkedin/`, `signature/`, `deck/`,
`square/`, with SVG sources in `_source/`. The whole repo is served by Cloudflare Pages, so every
file has a URL at its repo path. `index.html` and the favicon trio stay at the repo
root — browsers and iOS request `/favicon.ico` and `/apple-touch-icon.png` at the root
path by convention, often ignoring the HTML link tags.

### Web assets (served at chalkboard-research.com)

| File | Dimensions | Purpose |
|------|-----------|---------|
| `index.html` | — | Landing page |
| `apps/index.html` | — | Page for people who come from a Chalkboard Research app, or from a figure or file made with one |
| `favicon.svg` | 32×32 viewBox | Browser tab icon (SVG, modern browsers); root by convention |
| `favicon.ico` | 16+32px | Browser tab icon (legacy fallback); root by convention |
| `apple-touch-icon.png` | 180×180px | iOS home screen icon; root by convention |
| `web/og-image-v3.png` | 1200×630px | Open Graph / link preview image (v3 = Jost rebrand, 2026-07-17) |

**`/apps` is a permanent address.** It is printed in saved figures and Excel files,
so `apps/index.html` can change but must never move or be removed. Its header
content, "Let's talk" button, contact block and colors are shared with
`index.html`, so a change to one of those must be made in both. The page sizes are
not shared: this page deliberately uses smaller sizes and tighter spacing than the
home page, because it has much more text. (The button's own styles are the same on
both pages, and it shows without scrolling because it is in the header.) Don't copy
page sizes from one page to the other.

### Signature assets (signature/ folder)

| File | Dimensions | Purpose |
|------|-----------|---------|
| `signature/signature-logo.png` | 548×96px | Email signature image, 1× legacy; wordmark over tagline |
| `signature/signature-logo-2x.png` | 1096×192px | Email signature image for high-DPI displays — the one referenced in the Proton Mail signature; wordmark over tagline |
| `signature/email_signature.html` | — | The signature HTML pasted into Proton Mail's editor (HTML mode); logo linked to the site at width 400 |

### Deck assets (deck/ folder, transparent backgrounds)

For slide decks and handouts. Light backgrounds only — strokes and text are `#2b2b2b`,
and the lockup's divider line (`#d0d0d0`) washes out on mid-tone fills.

**Using these assets from other sessions:** prefer the vector files (`mark.svg`,
`lockup.pdf`) where the tool accepts them; use the transparent 2× PNGs otherwise.
Claude Code sessions on this machine read them from this repo directly
(`~/Codebase/chalkboard-research-site/deck/`).
Sessions without filesystem access (e.g. Claude Chat) fetch the public URLs — the
whole repo is served by Cloudflare Pages:
`https://chalkboard-research.com/deck/mark.svg`, `.../deck/lockup.pdf`,
`.../deck/mark-2x.png`, `.../deck/lockup-2x.png`. When prompting a session that
cannot read this file, restate the constraint: transparent background, charcoal
`#2b2b2b` strokes and text, light slide backgrounds only.

| File | Dimensions | Purpose |
|------|-----------|---------|
| `deck/mark.svg` | 106×90 viewBox | Tight-cropped three-box mark, vector (insert directly into Keynote/PowerPoint/Google Slides) |
| `deck/mark-2x.png` | 636×540px | Raster fallback for the mark |
| `deck/lockup.pdf` | 548×96pt | Vector lockup (wordmark over tagline) with fonts embedded (SVG text would require the Jost W600 instance installed, so the vector lockup ships as PDF) |
| `deck/lockup-2x.png` | 1096×192px | Raster fallback for the lockup |

### LinkedIn assets (upload manually)

| File | Dimensions | Purpose |
|------|-----------|---------|
| `linkedin/linkedin-logo-3box-300.png` | 300×300px | Company Page profile/logo slot |
| `linkedin/linkedin-banner.png` | 1128×191px | Company Page cover/banner image |

### Square lockups (square/ folder)

Mark over wordmark over tagline, on a square canvas. See "Square lockups" in the Logo
section for how they were built.

| File | Dimensions | Purpose |
|------|-----------|---------|
| `square/chalkboard-lockup-square.png` | 1200×1200px | White background. General use where a square logo is shown at a larger size |
| `square/chalkboard-lockup-square-invoice-3000.jpg` | 3000×3000px | White background. QuickBooks Online (QBO) invoices only; uploaded by hand |

### SVG sources (_source/ folder)

| File | Purpose |
|------|---------|
| `og-image.svg` | Source for og-image-v3.png |
| `linkedin-banner.svg` | Source for linkedin-banner.png |
| `linkedin-logo-sq.svg` | Source for linkedin-logo-3box-300.png |
| `signature-logo.svg` | Source for signature-logo.png |
| `favicon.svg` | Served directly; also source for favicon.ico and apple-touch-icon.png |
| `chalkboard-lockup-square.svg` | Source for square/chalkboard-lockup-square.png (text outlined) |
| `chalkboard-lockup-square-invoice.svg` | Source for square/chalkboard-lockup-square-invoice-3000.jpg (text outlined; invoice use only) |
| `chalkboard-lockup-small.svg` | Used directly, not rendered by render.py; text outlined; small sizes on screen only |

---

## Rendering Pipeline

All PNGs and the invoice JPG are rendered from SVG sources using cairosvg via Docker. Docker provides a
Linux/FreeType rendering environment that matches the environment where the original
assets were produced, avoiding macOS CoreText font weight discrepancies.

Renders are Kary's step, run in her own Terminal — see "Render assets" under Working conventions.

### Rendering environment

**One-time setup:**
```bash
cd ~/Codebase/chalkboard-research-site
docker build -t chalkboard-render .
```

**Re-render all assets** (from the repo root):
```bash
docker run --rm -v "$(pwd):/work" chalkboard-render
```

The image is reused on every subsequent run. Only rebuild if `Dockerfile` changes.

Every full render rewrites `deck/lockup.pdf` with a new creation date, so it shows as
modified even when the logo hasn't changed. If the lockup wasn't edited, restore it
with `git restore deck/lockup.pdf` before committing.

### How cairosvg handles font weight (verified 2026-07-17)

cairosvg has **no Pango code path** — it renders text through cairo's "toy" font API,
which supports only Normal and Bold. The rule is binary: numeric `font-weight` >= 550
selects the family's Bold face (which fontconfig resolves from a variable font as
wght 700); anything below 550 selects Regular. Intermediate weights are unreachable via
`font-weight`.

Verified in the production image (cairosvg 2.9.0): renders of signature-logo.svg with
`font-weight="600"` vs `"700"` are **byte-identical** (md5 `65a0070d5ca7654080f99d93f9aa76d3`).
The earlier belief that Pango packages made numeric weights work was wrong; those
packages were inert and have been removed from the Dockerfile.

Consequences:
- To render an intermediate weight, a static instance must be built at Docker build time
  with fonttools instancer and registered under its own family name. `instance_fonts.py`
  builds Jost wght 600 as family **"Jost W600"** (usWeightClass 400, so the toy API's
  Normal maps to it). The instance lives only inside the image — never commit it to this
  repo (publicly served; renamed modified fonts raise OFL Reserved Font Name questions).
- Wordmark text in SVG sources: `font-family="Jost W600"`, **no font-weight attribute**.
  Writing `font-family="Jost" font-weight="600"` would silently render wght 700 — the
  weight explicitly rejected as too heavy.
- Lighter text (weights 300/400) uses `font-family="Jost"`; the toy API renders the
  variable font's Regular regardless of the number written.

### Per-asset render settings

| Asset | SVG source | Output dimensions | Notes |
|-------|-----------|------------------|-------|
| web/og-image-v3.png | og-image.svg | 1200×630 | 144 DPI |
| linkedin/linkedin-banner.png | linkedin-banner.svg | 1128×191 | 144 DPI |
| linkedin/linkedin-logo-3box-300.png | linkedin-logo-sq.svg | 300×300 | 144 DPI |
| signature/signature-logo.png | signature-logo.svg | 548×96 | render at scale=1 (700×96), crop to (0,0,548,96); 72 DPI. Wordmark uses `font-family="Jost W600"` (see font-weight section above) |
| signature/signature-logo-2x.png | signature-logo.svg | 1096×192 | supersampled from a 4× render; 144 DPI |
| deck/mark-2x.png | deck/mark.svg | 636×540 | transparent; scale=6 |
| deck/lockup.pdf | signature-logo.svg | 548×96pt | white rect stripped and canvas narrowed at render time (see render_deck_assets) |
| deck/lockup-2x.png | signature-logo.svg | 1096×192 | transparent; supersampled from 4×; same source transform as lockup.pdf |
| square/chalkboard-lockup-square.png | chalkboard-lockup-square.svg | 1200×1200 | 300 DPI; supersampled 2× |
| square/chalkboard-lockup-square-invoice-3000.jpg | chalkboard-lockup-square-invoice.svg | 3000×3000 | 300 DPI; JPG quality 95, no chroma subsampling (DPI set by Pillow, since set_dpi() is PNG-only) |
| apple-touch-icon.png | favicon.svg | 180×180 | 144 DPI |
| favicon.ico | favicon.svg | 16+32px | Pillow ICO format |

---

## Open Issues / Active Threads

- **Gmail signature:** signature-logo.png (548×96) is hosted at chalkboard-research.com/**signature/**signature-logo.png. Insert via Gmail Settings → Signature → image icon → URL. (The bare root path this note used to give — `/signature-logo.png` — has not existed since the assets moved into `signature/`; Cloudflare Pages answers it with the fallback HTML page under a 200, so it fails as a broken image rather than a 404. Verified 2026-08-28.) Sizing behavior is inconsistent across Gmail contexts; this is a known Gmail limitation.
- **LinkedIn OG cache:** the Jost rebrand bumped the og-image to og-image-v3.png (2026-07-17) — run LinkedIn Post Inspector (linkedin.com/post-inspector) after pushing to pick it up. In general: if LinkedIn caches a stale og-image, rename to the next version (og-image-v4.png) and update the og:image meta tags in index.html, apps/index.html, render.py, and CLAUDE.md. Post Inspector rendered blank even when logged in, July 2026; ?query-string re-scrape worked as fallback.
- **Jost migration follow-ups (2026-07-17) — done.** `linkedin/linkedin-banner.png`
  was re-uploaded to the Company Page in July 2026 (the square logo has no text and
  was unchanged), and the Wayback snapshot for the service-mark file was taken
  2026-07-28: https://web.archive.org/web/20260728230156/https://chalkboard-research.com/
  (verified 2026-08-28). Note the snapshot predates the 2026-08-28 signature-tagline
  and email-hyphen changes, so it captures the Jost rebrand as first published.
  (chalkboard-core's reportlab lockup module was retired rather than migrated — see
  the Cross-repo duplicate note above.)
- **LinkedIn mobile banner overlap:** banner wordmark starts at x=420 to clear the square logo overlay on mobile. May need further adjustment if LinkedIn changes its mobile layout.
- **Signature tagline (2026-08-28, resolved):** the lockup now carries the tagline.
  Proton kept serving the old tagline-free logo from the bare URL — it proxies remote
  images through its own cache, which does not inherit the origin's 4h `max-age`. The
  origin was verified correct (live bytes identical to the repo file), so this was
  purely a downstream cache. **A `?v=2` query string fixed it**, and
  `signature/email_signature.html` now carries that URL — keep the query string when
  editing that file. No rename or re-render was needed; the query string is the
  cheapest cache-buster and is preferred over versioning the filename here (same
  trick that worked for the LinkedIn scrape). Bump to `v=3` if the logo is revised
  again and Proton serves a stale copy.
- **Email hyphen (2026-08-28):** Jost's hyphen is 3.0px wide by 1.1px tall at 15px —
  barely wider than the 1.65px period, so the domain hyphen read as a dot. `.contact
  .dash` in index.html wraps the hyphen in an inline-block and applies
  `transform: scaleX(1.9)`, lengthening the bar without thickening it. The text node
  is untouched, so `textContent`, selection, and the mailto: href all still carry the
  literal address. The margins give back the space the stretched glyph eats, since the
  inline-block keeps its unscaled advance width, and they are **deliberately
  asymmetric** (`0 0.15em 0 0.1em`): making the span an atomic inline costs it the
  0.08em of letter-spacing Blink would otherwise place between the dash and the "r"
  (Blink adds no letter-spacing after an atomic inline), and Jost gives "r" a 1.2px
  left sidebearing against "d"'s 0.6px right one. With equal margins the dash lands
  0.72px closer to the "r" — visible at 15px. The extra 0.05em on the right evens it
  out: 2.14px of ink-to-ink white on the left, 2.17px on the right. Every term scales
  with font-size, so the balance holds at any size. If the brand font changes again,
  re-derive both the scale factor and the right margin from the new hyphen, "d" and
  "r" metrics.
  (Unrelated and pre-existing: `text-transform: uppercase` on `.contact` means a
  copied selection comes out uppercase. The href is correct lowercase, and mail
  domains are case-insensitive, so this has been left alone.)
- **Previewing the site:** `.claude/launch.json` defines a `site` config
  (`python3 -m http.server 8765`) so the page can be opened in a real browser —
  needed for anything font- or CSS-dependent, since Google Fonts will not load
  over `file://`.
- **Dark mode:** index.html does not implement prefers-color-scheme. White background is intentional; page will look the same in dark mode browsers.

---

## Infrastructure

- **Domain:** chalkboard-research.com (Cloudflare DNS)
- **Hosting:** Cloudflare Pages, connected to GitHub repo km3uandrew/chalkboard-research-site
- **Deploy:** automatic on push to main branch
- **Email:** kary@chalkboard-research.com via Cloudflare Email Routing → Gmail
- **SSL:** Cloudflare-managed, confirmed active
