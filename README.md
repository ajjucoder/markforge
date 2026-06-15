# 🅰️ logo-maker

**An [Agent Skill](https://www.anthropic.com/news/skills) that designs real logos — not AI slop.**

Most AI logo output is slop: a letter in a system font on a rainbow gradient, or a
glossy rounded-square "app tile" that means nothing. `logo-maker` makes an agent
work like a disciplined studio instead:

1. **Understand the project first** — read its code, README, purpose and audience,
   and distil it to *one* core idea.
2. **Build an Apple-simple mark** — instantly legible, often abstract but always
   meaningful, from clean geometry with a single accent color.
3. **Generate many, ship few** — produce a dozen candidates, screenshot and judge
   every one, cut the failures, and recommend a single best pick.

Invoke it as **`/logo-maker`** (or just ask "design a logo for …"). It is
model-agnostic — the skill is plain Markdown that works in Claude Code,
Claude.ai, or any agent runtime that reads the Agent Skills format.

---

## The rules it enforces

- **Free-standing first** — a bare letterform/monogram that stands on any surface;
  the rounded-square bezel is only for actual OS app icons (otherwise it's a
  widget, not a logo).
- **Flat, two colors** — ink + paper + exactly **one** accent that carries meaning.
- **One letter, owned** — the strongest tech marks are one charged letterform.
- **One idea per mark** — panels, a single stroke, a scan slice, a fold — never
  decoration for its own sake.
- **Verify by looking** — headless-Chrome screenshot, the Apple test, the 16px row.
- **The slop test** — reject system-font letters, rainbow gradients, clip-art
  objects (book/bubble/globe/rocket), app-tile widgets, and anything that could
  belong to any product in any industry.

## What it produces

A numbered identity showcase (`01`–`07`) and the assets behind it:

1. Philosophy · 2. The mark (light + dark) · 3. The construction grid ·
4. Variations (each a meaning) · 5. Wordmark · 6. 16px legibility · 7. Palette

See [`examples/azure-scans.html`](examples/azure-scans.html) — a worked output for
a manga/manhwa reader: ten free-standing "A" constructions, each one idea, one
azure accent. The flagship technique (the "A" built from stacked manga panels) is
the recommended pick.

## Install

**Claude Code** (personal or per-project skill):

```bash
git clone https://github.com/ajjucoder/logo-maker.git ~/.claude/skills/logo-maker
# or per-project:
git clone https://github.com/ajjucoder/logo-maker.git .claude/skills/logo-maker
```

Then:

> **/logo-maker** — design a logo identity for &lt;product&gt;.

**Other runtimes:** point your agent at `SKILL.md`; it links the reference files
and the fill-in template as needed.

## Repository layout

```
SKILL.md                       the skill (read first)
references/
  construction.md              the grid, primitives, the 10 worked letterform ideas, verify loop
  palette-and-type.md          color rationing + type pairings
  output.md                    exporting SVG / favicon / PWA / .icns
assets/
  identity-template.html       the numbered 01–07 showcase, with {{tokens}}
examples/
  azure-scans.html             a complete worked identity
```

## License

MIT © 2026 — see [LICENSE](LICENSE).
