# frontend-com-gosto

An anti-slop frontend skill for coding agents: hierarchy, typography, color,
spacing and states decided before any drawing happens — so the interface stops
looking like an AI-generated template.

[Versão em português](README.md)

## The problem

A coding agent with no design direction ships the same screen every time:
default font, purple-to-blue gradient, three identical cards, the same padding
everywhere, no empty state. It is not a model capability issue. It is missing
recorded decisions.

## What the skill does

Once loaded, the agent works like this:

1. Answers five questions before designing: what it is, who it is for, what
   lands in 5 seconds, which action counts, and what real proof exists.
2. Defines color by role (`--bg`, `--surface`, `--ink`, `--action`...), a single
   action color, a fixed-ratio type scale, and 8px-based spacing.
3. Builds each screen with clear hierarchy: one thing leads, the rest recedes.
4. Covers the states templates forget: loading, empty, error, visible focus.
5. Checks the rendered result at 360px, 390px and desktop, light and dark, and
   runs a fail checklist before calling it done.

## How to use

Copy `SKILL.md` into your agent's skills folder (Claude Code, Codex, or any
agent that reads Markdown skills), or paste its contents into your project
instructions (`AGENTS.md`, `CLAUDE.md`, or equivalent).

Then just ask:

> Build my product landing page using frontend-com-gosto.

> This screen looks AI-generated. Review it with frontend-com-gosto.

## Example

Before — everything competes, nothing leads:

```css
h1 { font-size: 24px; font-weight: 600; }
.btn { background: linear-gradient(90deg, #7c3aed, #2563eb); }
```

After — one voice leads, one color asks for the click:

```css
h1 { font-size: clamp(32px, 5vw, 56px); letter-spacing: -0.02em; }
.btn { background: var(--action); }
```

See `examples/antes-depois.html` for the full side-by-side in a single
dependency-free file: open it in a browser and toggle between versions.

## Files

- `SKILL.md` — the skill itself, ready to install
- `examples/antes-depois.html` — renderable before/after
- `examples/tokens.css` — role-based token starter, light and dark

## License

MIT. Use it, copy it, adapt it.
