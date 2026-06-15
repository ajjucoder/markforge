# Construction — the parametric grid

Every mark is built on one fixed canvas so it is reproducible, scalable, and
favicon-legible. These numbers are the system; reuse them verbatim.

## The canvas

`viewBox="0 0 1024 1024"` — the whole system lives here.

| Element | Geometry | Notes |
|---|---|---|
| **Safe area** | inset 100 → `824²` | nothing structural outside this |
| **Bezel** | `x100 y100 w824 h824 rx184` | catches top-down light (vertical gradient) |
| **Screen** | `x160 y160 w704 h704 rx140` | 60px inset; darker field the glyph sits on |
| **Glyph field** | centred on `(512,512)`, ≈ `424²` | where the meaning lives |

The bezel/screen radii follow Apple's continuous-corner feel: outer `rx184`,
inner `rx140`. Keep the 60px bezel thickness constant.

## Primitive vocabulary

Build glyphs from **only** these:

- **Pill / rounded rect** — `rx ≈ ½ × min(w,h)` for a true pill, or `rx ≈ 0.22 × w`
  for a soft panel. This is the workhorse.
- **Circle** — nodes, bookmark dots, bubbles.
- **Simple path** — gentle cubic Béziers for organic edges (an open book's pages,
  a balloon tail). Keep control points few and symmetric.

### The signature tilt

Pick **one** angle and reuse it everywhere as the system's fingerprint. The
reference example uses **−15°** (Cadence's quote-mark tilt). Apply it to the
accent square in the wordmark, list bullets, and at least one glyph, so the
whole identity rhymes. `transform="rotate(-15 cx cy)"`.

## Light & dark finishes

Produce **two** finishes of every mark:

```
Paper (light UI)                 Reader (dark UI)
  bezel: #FCFDFF → #D9E1F2          bezel: #2b3c6e → #0B1020  (+ 2px light edge stroke @ .25)
  screen: #19234a → #0B1020         screen: #0e1530 → #070b18
  glyph:  pale  #EEF4FF             glyph:  pale  #D6E4FF
  accent: #2563EB                   accent: #3B82F6 (one step brighter)
  tone:   accent @ .16              tone:   accent @ .22
```

The "tone" is the medium's texture as an SVG `<pattern>` — e.g. screentone:

```svg
<pattern id="tone" width="26" height="26" patternUnits="userSpaceOnUse">
  <circle cx="6" cy="6" r="2.4" fill="#2563eb" opacity=".16"/>
</pattern>
```

## Worked glyphs (all on the 1024 grid)

**Panel Page** — a comic page; the azure panel is "the one you're reading":
```svg
<rect x="300" y="300" width="424" height="168" rx="20" fill="#D6E4FF"/>
<rect x="300" y="488" width="202" height="236" rx="20" fill="#D6E4FF"/>
<rect x="522" y="488" width="202" height="236" rx="20" fill="#3B82F6"/>  <!-- 20px gutter -->
```

**Open Book** — two leaves on a spine (the act of reading):
```svg
<path d="M512,398 C566,368 664,362 716,384 L716,628 C664,610 566,616 512,646 Z" fill="#D6E4FF"/>
<path d="M512,398 C458,368 360,362 308,384 L308,628 C360,610 458,616 512,646 Z" fill="#D6E4FF"/>
<rect x="503" y="394" width="18" height="256" rx="9" fill="#3B82F6"/>
```

**Monogram from two pills** — the reference's exact two-pill move, joined to a letter:
```svg
<rect x="474" y="300" width="72" height="424" rx="36" transform="rotate(-14 512 320)" fill="#D6E4FF"/>
<rect x="474" y="300" width="72" height="424" rx="36" transform="rotate(14 512 320)"  fill="#D6E4FF"/>
<rect x="410" y="556" width="204" height="60" rx="30" fill="#3B82F6"/>  <!-- crossbar = accent -->
```

The pattern: **2–4 primitives, one of them the lone accent, all on round-number
coordinates.** If a glyph needs more than ~6 shapes, it is too busy.

## Verify visually — never trust the source

After writing the HTML/SVG, screenshot it and *look*. Iterate until each mark
reads at a glance and survives 16px.

```bash
# full page
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless --disable-gpu --hide-scrollbars \
  --screenshot=/tmp/shot.png --window-size=1200,3400 \
  "file:///ABSOLUTE/PATH/identity.html"

# zoom a region for inspection (needs Pillow)
python3 - <<'PY'
from PIL import Image
im = Image.open('/tmp/shot.png'); w,h = im.size
im.crop((0,int(h*0.6),w,int(h*0.82))).resize((int(w*1.6),int(h*0.22*1.6))).save('/tmp/zoom.png')
PY
```

Then read `/tmp/zoom.png`. Ask of each glyph: *can I name what it is in one word
without the caption?* If not, redraw — do not ship it.
