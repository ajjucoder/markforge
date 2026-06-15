# Output — production assets

Once a glyph + finish is chosen, ship clean, standalone assets. Strip showcase
chrome; keep only the mark.

## 1. Master SVG

Export the chosen glyph as its own file on the `1024` grid, gradients and
patterns defined in `<defs>`. Two files: `logo-paper.svg`, `logo-reader.svg`.
Keep coordinates as authored — do not flatten to a single path; the primitives
are the brand.

## 2. Favicon

- `favicon.svg` — the reader finish, bezel `rx220` (slightly rounder reads better
  at tab size), no fine detail that dies below 16px.
- Generate `favicon.ico` (16/32/48) from it:
  ```bash
  # with rsvg-convert + imagemagick
  for s in 16 32 48; do rsvg-convert -w $s -h $s favicon.svg -o /tmp/f$s.png; done
  magick /tmp/f16.png /tmp/f32.png /tmp/f48.png favicon.ico
  ```

## 3. PWA / app icons

Match the target project's manifest. Common set:

| File | Size | Purpose |
|---|---|---|
| `icon-192x192.(svg\|png)` | 192 | `any maskable` |
| `icon-512x512.png` | 512 | splash |
| `apple-touch-icon.png` | 180 | iOS home screen (no transparency) |

For **maskable** icons keep the glyph inside the 100px safe-area inset — the
grid already guarantees this. Update `manifest.json` `theme_color` to the accent
and `background_color` to the reader ink.

## 4. macOS `.icns` (optional, for desktop apps)

```bash
mkdir icon.iconset
for s in 16 32 128 256 512; do
  rsvg-convert -w $s   -h $s   logo-reader.svg -o icon.iconset/icon_${s}x${s}.png
  rsvg-convert -w $((s*2)) -h $((s*2)) logo-reader.svg -o icon.iconset/icon_${s}x${s}@2x.png
done
iconutil -c icns icon.iconset -o AppIcon.icns
```

## Handoff

Deliver: `logo-paper.svg`, `logo-reader.svg`, `favicon.svg`, the PWA set, and the
filled `identity.html` showcase so the team can see the system, not just the file.
