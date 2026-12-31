---
name: brent-infographic-style
description: Brent's infographic/page format — dense pastel sketchnote, handwritten Kalam/Caveat, colored-pencil scenes (no illustrator figure, no robots), light+dark AA, shared GitHub Pages header. Use whenever Brent asks for an artifact, webapp, page, infographic, poster, or illustrated explainer.
version: 2026-12-31
---

# Brent Infographic Style (updated 2026-12-31)

Standing rule: EVERY artifact/webapp/page Brent asks for gets this format AND the shared
GitHub Pages header automatically, without being asked.

## What changed 2026-12-31 (read first)
- **NO illustrator figure.** Brent: "remove the person drawing from the illustrations—they
  seem to take away from the intent." Supersedes the old human-field-illustrator character
  rule. No person drawing/sketching, no recurring character, no people unless the subject
  itself requires specific people. Scenes carry the mechanism themselves.
- **Illustration production method (proven on ai-capex-scoreboard v11.2):** generate each
  scene as ONE diptych image — top half warm-white paper, bottom half deep-navy paper, exact
  same scene, clean horizontal divide — then split top/bottom into light/dark webp files
  (width ~900, quality ~82) in an `art/` folder, swap by theme in CSS. Never base64-embed
  scene images in HTML; never CSS-invert a light scene to fake dark.
- **Labels are HTML, never baked into the image.** Overlay highlighter chips:
  `position:absolute; font:700 clamp(15px,2.6vw,23px)/1.05 Kalam; color:#101B45;
  background:#FFE34D; padding:1px 8px 3px; border-radius:8px; transform:rotate(-1.2deg)`
  (alt chips `#FFFDF7`, rotate +1deg). Position by % left/top over the scene.
- **Data diagrams stay coded.** Charts/diagrams carrying exact numbers or labels (layer
  stacks, deal structures, FCF bars) remain hand-coded SVG/HTML — do not convert them to
  generated scenes; the numbers would be lost.

## Illustration rules
- Medium: **colored pencil** — visible pencil grain, directional hatching/cross-hatching,
  layered translucent strokes, paper showing through, unfinished edges. NOT watercolor,
  NOT acrylic/oil, no impasto, no photoreal, no flat digital fill, no clip-art/emoji icons.
- **NO ROBOTS** anywhere, even when the subject is AI agents. No robot mascots, screen
  faces, antennae, chrome/circuit characters.
- **No text/letters/numbers in generated scenes** — prompt must say so explicitly; documents
  in-scene show only scribble lines, price tags blank.
- Scene prompt template: "Two stacked versions of the exact same scene, top half on
  warm-white paper, bottom half on deep navy paper, separated by a clean horizontal divide.
  Colored-pencil field illustration, visible pencil grain and cross-hatching, layered
  translucent strokes, paper showing through, unfinished edges, NOT watercolor, NOT acrylic,
  no photoreal, no clip-art, no robots, no people or human figures at all, absolutely no
  text or letters or numbers. Scene: <concrete mechanism scene: objects, flow arrows, coin
  stacks, gates, racks, cranes — the illustration must EXPLAIN, not decorate>."
- Every panel/section gets a distinct scene; never repeat a motif. Fill the frame, dense
  sketchnote detail, sky wash, ground strip, hatching shadows.
- Dark rendition: same scene on deep-navy `#0E1633`-family paper, light pencil strokes,
  grain still visible. Swap via `[data-theme="dark"]` AND `prefers-color-scheme` under Auto.
  No light paper cards floating on dark panels.
- Verify by reading every generated image: no people, no text, no robots, pencil grain
  visible. Regenerate failures; disclose any that survive.

## Shared GitHub Pages header (mandatory)
- Topbar: left `github.com/btaira` (→ https://github.com/btaira); right "All sites"
  (→ https://btaira.github.io/ai-github-pages/), "GitHub" (→ the page's own repo),
  Light/Dark/Auto theme select. Icons-only nav ≤760px.
- Theme: `bt-theme` localStorage (shared across btaira.github.io), `?theme=light|dark`
  param, pre-paint script (no flash), MutationObserver so a saved choice wins.
- Verbar under topbar: version tag + date/status + weak-spot + next-refresh spans.
  Bump version on every change; verify the live page serves the new version before
  reporting done (GitHub Pages lags ~1–2 min).
- Header text handwritten like the body (Kalam; Caveat for display).

## Typography & palette
- Caveat 700 display/headings; Kalam body/UI/header/verbar. No Patrick Hand. Monospace only
  for literal code. Minimum 14px anywhere incl. SVG labels at 390px width; body 16–18px.
- Embed Kalam 300/400/700 + Caveat 600/700 as base64 @font-face (viewers block Google
  Fonts; fallback sans in screenshot = FAIL).
- Light: paper `#FFFDF7`, ink `#101B45`, panels sky `#BFE9FD` / mint `#C9F0CB` / gold
  `#FFE3A0` / coral `#F9BFC0` / lavender `#E1D6FA`, highlighter `#FFE34D`.
- Dark: bg `#0E1633`, ink `#FFF6E0`, panels `#173A5E/#173D2A/#4A3810/#4A2230/#32265A`,
  accents `#6EC1FF/#5FD68A`. Highlighter stays `#FFE34D` with navy text, FULL-height swash
  in dark (lower-half leaves navy-on-navy).
- WCAG AA both modes, ratios computed not rounded. Distinct hexes ≤30, listed with roles.

## Density & furniture (one-page overview)
- 1,850–2,050 visible words, ≥600 digit characters, 8–9 panels, script-counted (strip
  style/script/comments/header/verbar; SVG text counts). Estimated counts = FAIL.
- Mandatory: hero + highlighter, By the Numbers, timeline/process rail with own SVG,
  ≥10 green checkmarks, worked numeric example (cited or labeled illustrative), footer
  synthesis, sources line with ≥1 load-bearing verified figure, rest labeled.
- Explanation goes INSIDE the infographic; no summary poster, no thin original-but-empty.

## Verification gate (hard, before "done")
Rendered screenshots in BOTH light and dark, read at full size: handwriting rendering,
dark scenes actually swapped in, pencil grain on navy, highlights full-height navy-on-yellow,
no overlap/clipping, labels ≥14px at 390px, AA pairs. Code inspection or "theme unchanged"
does not pass. Report what was and was not validated.
