---
name: markforge
description: >-
  Use when designing a logo, brand mark, app icon, or visual identity for a
  product or project — including "design a logo", "make an app icon", "create a
  brand identity / mark", "redesign our logo", "logo concepts", or porting the
  feel of one brand's mark onto another. Produces meaning-first, geometry-driven
  marks built from rounded primitives on a parametric grid, plus a numbered
  identity showcase (philosophy → mark → construction → variations → wordmark →
  legibility → palette) and production SVG / favicon / PWA icons. Bias toward
  restraint and meaning over decoration; refuse "AI-slop" gradients-as-decoration.
---

# Markforge — meaningful, geometry-first logo identities

A method for constructing brand marks that look *crafted*, not generated. It
codifies a single repeatable system: derive a design philosophy, build the glyph
from a few disciplined primitives on a fixed grid, ration the color, prove the
mark at favicon size, and present it as a numbered identity page.

## The one rule

**Every glyph must mean something true about the product.** A mark that is just
"a cool letter on a gradient" is rejected. Before drawing, name in one sentence
what the symbol *is* (a panel, a waveform, a quote, a page-spread) and *why it
belongs to this product*. If you cannot, you do not have a mark yet.

## The seven principles

1. **Learn the craft, don't copy the look.** When given a reference brand, study
   its *method* — geometry, structure, color discipline, texture — and re-aim it
   at the new brand. Never lift its palette or its literal glyph.
2. **Build from rounded primitives.** Rounded rectangles (pill radius
   `rx ≈ ½ width`), circles, and simple paths. One **signature tilt** (e.g.
   −15°) gives the whole system a fingerprint. No clip-art, no stock icons.
3. **Bezel → screen → glyph.** The app-icon skeleton: an outer bezel that catches
   top-down light, an inset darker field, one symbol resting on it. Keep the
   bones across every concept; only the glyph changes.
4. **Ration the color.** Ink + paper + **exactly one** accent that carries
   meaning (often the brand's namesake). Color is information, never decoration.
   A second accent must be justified or removed.
5. **One parametric grid.** Everything is placed with round numbers on a fixed
   canvas (default `1024²`) so the mark is reproducible and scalable. See
   `references/construction.md`.
6. **Progressive legibility.** The silhouette must still read at **16px**. Detail
   (text lines, fine texture) may fade out small; the core idea may not. Always
   render a 64→16px row and verify.
7. **Wear the medium's texture.** Borrow the surface of the product's own world
   (paper grain for writing tools, screentone halftone for comics, waveform for
   audio) as a quiet background texture — never as noise.

## Process

Work in this order. Do not skip to drawing.

1. **Interrogate the product.** What does it *do*? What world does it live in?
   List 4–6 concrete nouns from that world — these become candidate glyphs.
2. **Study the reference (if any).** Open the reference's real asset files (SVG,
   icon, site CSS). Extract: glyph geometry, the bezel/screen structure, the
   color count + accent, the type pairing, the texture. Write these down as
   "aspects learned," then translate each to the new brand in a table.
3. **Derive a philosophy.** One short paragraph + the seven principles re-stated
   in the new brand's voice. This is section 01 of the showcase.
4. **Define the palette and type.** Ink, paper, one accent (+ a deep + a bright
   variant for light/dark). A distinctive display + clean sans pairing — never
   Inter/Arial/Roboto. See `references/palette-and-type.md`.
5. **Construct the marks.** Build 3–5 glyphs, **each tied to a named meaning**,
   on the shared grid. Render light ("paper") and dark ("reader") finishes.
   See `references/construction.md` for exact geometry.
6. **Verify visually.** Screenshot with headless Chrome and *look* — do not trust
   the SVG source. Check the 16px row. Iterate until each mark reads. The
   verification loop is in `references/construction.md`.
7. **Assemble the showcase.** Fill `assets/identity-template.html` — the numbered
   01–07 page (philosophy, mark, construction grid, variations, wordmark,
   legibility, palette). Open it in the browser.
8. **Ship production assets.** Export the chosen glyph as clean standalone SVG,
   plus favicon and PWA icons (`144`, `192`, maskable). See
   `references/output.md`.

## Anti-slop checklist (reject if any are true)

- [ ] The glyph is a plain letter set in a system font (Arial/Helvetica/Inter).
- [ ] A multi-stop rainbow gradient is doing the work instead of a shape.
- [ ] More than one accent color, none of which means anything.
- [ ] The mark dissolves into a blob at 16px.
- [ ] The symbol could belong to any product in any industry.
- [ ] Drop-shadows / glows / bevels are hiding a weak silhouette.

## Reference files

- `references/construction.md` — the parametric grid, primitive vocabulary, the
  signature tilt, worked glyph examples, and the headless-Chrome verify loop.
- `references/palette-and-type.md` — color rationing rules and type pairings.
- `references/output.md` — exporting SVG, favicon, and PWA icons.
- `assets/identity-template.html` — the numbered showcase page to fill in.

## Worked example

This skill was distilled from an Azure Scans (manga/manhwa reader) identity that
learned its craft from the Cadence brand: Cadence's two `−15°` quote-pills →
Azure Scans' panel/page/balloon/scroll glyphs; Cadence's warm-paper + single navy
→ a cool manga-page + single azure; Cadence's paper grain → screentone halftone.
Same method, entirely different brand. That is the target outcome.
