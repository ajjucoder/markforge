# Construction — the grid & primitives

Marks are built on a fixed grid so they are reproducible, scalable, and
favicon-legible. **Default to a free-standing mark.** Only wrap it in the
bezel/screen app-icon skeleton when an actual OS app icon is explicitly required
— a boxed mark reads as a widget, not a logo.

## A. Free-standing mark (the default)

Work in `viewBox="0 0 200 200"`, glyph optically centred. Flat fills, two colors
(ink + one accent). No gradients, no shadows.

### Letterform skeleton (own one letter)

A reusable "A" skeleton — adapt the coordinates to whatever letter the brand owns:

```
apex (100,44) · feet (46,162) & (154,162) · crossbar at y120 · stroke 22 · round caps/joins
```

```svg
<path d="M46 162 L100 44 L154 162" fill="none" stroke="#0D1322" stroke-width="22"
      stroke-linecap="round" stroke-linejoin="round"/>
<path d="M77 120 L123 120" fill="none" stroke="#2563EB" stroke-width="20" stroke-linecap="round"/>
```

### One idea per mark — ten worked "A" constructions

Each is the *same letter* expressed through one distinct idea (from the Azure
Scans study). Steal the technique, not the letter:

| Idea | Technique |
|---|---|
| **Panel / stripes** | clip the filled letter, fill with horizontal bars + gutters; one bar accent |
| **Brushstroke** | curved legs, round caps, an accent swash crossbar — a single gesture |
| **Monogram (A·S)** | the letter in ink + a small second initial in the accent, locked tight |
| **Scanline** | filled letter sliced by thin paper gaps, one slice offset + accent |
| **Two-slab** | two leaning slabs whose negative gutter forms the letter; accent crossbar |
| **Summit** | the letter as a peak, accent "snow" triangle, paper slot opening the legs |
| **Dog-ear** | clean letter + a folded-corner triangle in the accent |
| **Pixel / 8-bit** | the letter built from square modules on a grid, one accent module |
| **Decode** | half solid, half dissolving into pixels — analogue → digital |
| **Knockout** | accent (or ink) solid shape with the letter cut out as negative space |

Filled-letter clip path (for stripe/scanline/pixel/decode ideas):

```svg
<clipPath id="A"><path d="M100 34 L168 170 L32 170 Z M100 96 L132 162 L68 162 Z" clip-rule="evenodd"/></clipPath>
```

The pattern: **2–4 primitives, exactly one of them the accent, on round-number
coordinates.**

## B. App-icon skeleton (only when an OS icon is required)

`viewBox="0 0 1024 1024"`:

| Element | Geometry |
|---|---|
| Bezel | `x100 y100 w824 h824 rx184` (subtle top-down light) |
| Screen | `x160 y160 w704 h704 rx140` (60px inset) |
| Glyph field | centred on `(512,512)`, ≈ `424²` |

Even here, keep it flat-ish and let the free-standing glyph drive — don't pile on
gloss.

## The signature tilt

Pick one angle (e.g. **−15°**) and reuse it as the system's fingerprint — the
wordmark accent square, a list bullet, one glyph. `transform="rotate(-15 cx cy)"`.

## Light & dark

Two finishes of every mark. Free-standing: ink `#0D1322` + accent `#2563EB` on
paper; invert to paper `#EDF2FF` + bright accent `#3B82F6` on `#0B1020`.

## Verify by looking — never trust the source

After authoring, screenshot and *look*. Iterate until each mark passes the Apple
test (one breath / from memory / abstract-but-anchored / survives 16px).

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --hide-scrollbars --force-device-scale-factor=1.5 \
  --screenshot=/tmp/shot.png --window-size=1200,3400 \
  "file:///ABSOLUTE/PATH/identity.html"

python3 - <<'PY'   # zoom a band to inspect glyphs
from PIL import Image
im = Image.open('/tmp/shot.png'); w,h = im.size
im.crop((0,int(h*0.50),w,int(h*0.66))).save('/tmp/zoom.png')
PY
```

Read `/tmp/zoom.png`. For each glyph ask: *can I name what it is in one word
without the caption?* If not, redraw — do not ship it.
