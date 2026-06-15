# Palette & type

## Color rationing

The whole system is **ink + paper + one accent**. That is the discipline that
separates a crafted mark from AI slop.

- **Ink** — a near-black with a hint of the accent's hue (e.g. indigo-black
  `#0D1322`, not pure `#000`). Used for text and dark fields.
- **Paper** — an off-white tuned to the brand's temperature: warm cream for
  literary tools, cool blue-white for tech/comics. Never `#FFFFFF` flat.
- **Accent** — **one** color, ideally meaningful (the brand's namesake, the
  product's signal color). Define three steps:
  - base (light UI), e.g. `#2563EB`
  - deep (text/borders on light), e.g. `#1E40AF`
  - bright (glyph on dark UI), e.g. `#3B82F6`

Derive a small neutral ramp from the ink (muted, faint) for body copy and
hairlines. A second hue must earn its place — if it is decorative, delete it.

### Picking the accent

Let the product name or function choose it: "Azure" → azure; an audio tool →
a signal teal; a finance tool → a single confident green. Resist the urge to use
two "to add energy." Energy comes from contrast and restraint, not more hues.

## Type pairing

A **distinctive display/serif** + a **clean grotesk sans**. Never default to
Inter, Arial, Roboto, or Helvetica.

Good pairings (all free on Google Fonts):

| Display / serif | Sans | Feel |
|---|---|---|
| Instrument Serif | Space Grotesk | editorial, modern |
| Fraunces | Spline Sans | warm, literary |
| Newsreader | IBM Plex Sans | journalistic |
| Libre Caslon Display | Hanken Grotesk | classic, premium |
| Zilla Slab | Söhne / Inter-alt | technical, sturdy |

Rules:
- The **wordmark** is the display face, with a single accent detail — a colored
  word, an accent period, or the signature-tilt square as a "tick."
- The **UI / labels** are the sans, often uppercase with wide letter-spacing
  (`.16–.34em`) for kickers and captions.
- Italics of the display face make an elegant accent for one word in a headline.

## Texture

One quiet background texture borrowed from the product's world, at very low
opacity — a dot-grid, paper grain (SVG `feTurbulence`), or screentone halftone.
It should be felt, not seen. Never a loud pattern behind content.
