# 🔨 markforge

**An [Agent Skill](https://www.anthropic.com/news/skills) for designing meaningful, geometry-first logo identities.**

Most AI logo output is slop: a letter in a system font on a rainbow gradient,
meaning nothing. Markforge is a portable skill that makes an agent design like a
disciplined studio instead — every mark is built from a few rounded primitives on
a fixed grid, uses exactly one accent color, *means something true about the
product*, and is proven legible down to 16px. It ships the marks as a numbered
identity page plus production SVG / favicon / PWA icons.

> It is **model-agnostic** — the skill is just Markdown. It works in Claude Code,
> Claude.ai, or any agent runtime that understands the Agent Skills format.

---

## What it produces

A numbered identity showcase (`01`–`07`) and the assets behind it:

1. **Philosophy** — the principles, in the brand's voice
2. **The mark** — primary glyph in light ("paper") and dark ("reader") finishes
3. **The construction** — the parametric grid the mark is built on
4. **Variations** — 3–5 marks, *each tied to a real meaning*
5. **The wordmark** — display serif + a single accent detail
6. **Legibility** — a 64 → 16px row proving the silhouette survives
7. **The palette** — ink + paper + one accent

See [`examples/azure-scans.html`](examples/azure-scans.html) for a full worked
output (a manga/manhwa reader whose craft was *learned from*, not copied off,
another brand).

## The method in one breath

> **Learn the craft, don't copy the look.** Study a reference's geometry,
> structure, color discipline and texture — then re-aim them at the new brand.
> Build the glyph from rounded primitives on a `1024²` grid with one signature
> tilt. Ration the palette to a single meaningful accent. Make every glyph name a
> real thing about the product. Prove it at 16px. Refuse decoration.

## Install

**Claude Code** (project or personal skill):

```bash
git clone https://github.com/ajjucoder/markforge.git ~/.claude/skills/markforge
# or, per-project:
git clone https://github.com/ajjucoder/markforge.git .claude/skills/markforge
```

The agent will pick it up by its `SKILL.md` frontmatter whenever you ask to
"design a logo / app icon / brand mark." Then just say:

> *Design a logo identity for &lt;product&gt;. Learn the craft from &lt;reference brand&gt;.*

**Other runtimes:** point your agent at `SKILL.md`; it links the reference files
and the fill-in template as it needs them.

## Repository layout

```
SKILL.md                       the skill (read first)
references/
  construction.md              the 1024 grid, primitives, signature tilt, verify loop
  palette-and-type.md          color rationing + type pairings
  output.md                    exporting SVG / favicon / PWA / .icns
assets/
  identity-template.html       the numbered 01–07 showcase, with {{tokens}}
examples/
  azure-scans.html             a complete worked identity
```

## Principles (the short list)

- Meaning over decoration — a mark that means nothing is rejected.
- One accent color, ideally the brand's namesake.
- `bezel → screen → glyph` skeleton; 2–4 primitives per glyph.
- One signature tilt as the system's fingerprint.
- Verify by *looking* (headless screenshot), never by reading SVG source.
- Survive 16px or redraw.

## License

MIT © 2026 — see [LICENSE](LICENSE).
