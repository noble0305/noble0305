---
version: alpha
name: noble0305 Technical Editorial
description: Quiet, high-signal visual and content system for @noble0305's GitHub Profile and personal developer showcase.
---

# Design System — `@noble0305` Personal Space

## Direction & Principles

- **Aesthetic**: Technical Editorial / Quiet Craft. Clarity and engineering signal over decorative badges or animated widgets.
- **Dual-Mode Compatibility**: Every surface, diagram, and markdown table must remain legible on both GitHub Light (`#ffffff`) and GitHub Dark (`#0d1117`).
- **Voice**: Direct, grounded backend-to-AI-Agent builder tone. Zero buzzwords or hype.

## Colors

```yaml
colors:
  primary: "#1f2328"
  secondary: "#59636e"
  accent: "#0969da"
  surface: "#ffffff"
  surfaceMuted: "#f6f8fa"
  border: "#d1d9e0"
  darkSurface: "#0d1117"
  darkSurfaceMuted: "#161b22"
  darkAccent: "#4493f8"
  darkBorder: "#30363d"
```

## Typography

```yaml
typography:
  h1:
    fontFamily: Mona Sans, -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.25
    letterSpacing: -0.02em
  body:
    fontFamily: -apple-system, BlinkMacSystemFont, Segoe UI, sans-serif
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  mono:
    fontFamily: JetBrains Mono, ui-monospace, SFMono-Regular, Menlo, monospace
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.45
```

## Spacing & Radii

```yaml
spacing:
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
rounded:
  sm: 6px
  md: 10px
  lg: 14px
```
