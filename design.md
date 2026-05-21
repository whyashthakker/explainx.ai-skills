---
name: explainx.ai
colors:
  background: "#fafafa"
  foreground: "#141418"
  muted: "#52525b"
  border: "#d4d4d8"
  card: "#f4f4f5"
  accent: "#ededf0"
  brand: "#0f766e"
  brand-hover: "#115e59"
  dark:
    background: "#09090b"
    foreground: "#fafafa"
    muted: "#71717a"
    border: "#27272a"
    card: "#111113"
    accent: "#18181b"
    brand: "#00ff88"
    brand-hover: "#5dffc4"
typography:
  fontFamily:
    mono: 'var(--font-geist-mono), "Fira Mono", "Courier New", monospace'
    sans: 'var(--font-geist-sans), ui-sans-serif, system-ui'
  body:
    fontFamily: mono
    fontSize: 14px
    fontWeight: 400
  heading:
    fontFamily: mono
    fontWeight: 700
  label:
    fontFamily: mono
    fontSize: 12px
    fontWeight: 500
    textTransform: uppercase
rounded:
  sm: 4px
  md: 6px
  lg: 8px
spacing:
  unit: 4px
  section: 48px
  card-padding: 24px
---

# Design System: explainx.ai

## Overview

explainx.ai is a terminal-inspired, clean, and highly functional registry for AI agents and skills. The aesthetic is **Modern Terminal** — combining the precision of developer tools with modern web clarity.

This `DESIGN.md` follows the [Stitch / Google Labs open spec](https://stitch.withgoogle.com/docs/learn/design-md/) (YAML tokens + markdown rationale). Design agents read it to generate on-brand UI for ExplainX surfaces, docs, and artifacts.

**Registry:** https://explainx.ai/designs  
**Generator:** https://explainx.ai/generate/design-md  
**Canonical template:** [design-md-templates-skills/explainx.ai](https://github.com/whyashthakker/design-md-templates-skills/tree/main/.agents/designs/explainx.ai)

## Design Philosophy

1. **Developer first** — Monospace fonts, code-like structures, keyboard-centric metaphors.
2. **High signal, low noise** — Borders over shadows. High contrast. Dense but scannable.
3. **Reactive feedback** — Glowing focus states and brand-green accents for active/powered-on elements.
4. **Registry clarity** — Rankings, install counts, and CLI commands are first-class UI patterns.

## Colors

### Light mode
- **Background** (`#fafafa`): Page canvas
- **Foreground** (`#141418`): Primary text
- **Muted** (`#52525b`): Secondary text, metadata
- **Border** (`#d4d4d8`): Cards, inputs, dividers
- **Brand** (`#0f766e`): CTAs, active states, links — deep teal for trust

### Dark mode (default for marketing)
- **Background** (`#09090b`): Near-black canvas — makes accents pop
- **Foreground** (`#fafafa`): Primary text on dark
- **Brand** (`#00ff88`): Neon mint — "powered on" / terminal active state
- **Brand hover** (`#5dffc4`): Lighter glow on interaction

### Semantic roles
- **Brand green** = active, installed, success, primary CTA
- **Muted** = install counts, timestamps, secondary labels
- **Border** = separation (never drop shadows for cards)
- **Error**: Use `#ffb4ab` on dark surfaces for destructive actions

## Typography

- **Primary (mono):** Geist Mono for body, headings, buttons, terminal blocks — reinforces registry/CLI identity.
- **Secondary (sans):** Geist Sans for long-form prose only (blog excerpts, course descriptions).
- **Headings:** Mono, bold (700). Large hero text may use tight line-height and uppercase tracking.
- **Labels:** Mono, 12px, medium weight, uppercase for section headers (`SKILLS REGISTRY▌`, `COURSES▌`).
- **Body:** Mono, 14px, regular — matches terminal output density.

## Layout

- **Max content width:** 1200px for registry tables; 720px for long-form docs
- **Grid:** 40px subtle linear grid on hero backgrounds (`.grid-bg`)
- **Density:** Registry listings favor compact rows with rank, name, install count
- **Terminal blocks:** Dark card (`#111113`) with monospace command + blinking cursor (`▌`)

## Components

### Buttons
- **Primary (`.btn-green`):** Solid brand green. Text `#09090b` on green for WCAG contrast. Dark mode: `box-shadow: 0 0 20px rgba(0, 255, 136, 0.25)` on hover.
- **Ghost:** Transparent, 1px border, mono label. For secondary actions (`Contact Sales`, `Browse registry`).

### Inputs (`.input-terminal`)
- Monospace, subtle card background
- Focus: brand green border + `0 0 12px` green glow
- Placeholder in muted color

### Cards
- No elevation. 1px border only.
- Background: `card` token. Padding: 24px.
- Used for skill listings, course tiles, feature blocks.

### Terminal / CLI preview
- `$` prompt prefix in muted color
- Command in foreground
- `✓` success lines in brand green
- Blinking block cursor `▌` at active line

### Registry table row
- Rank number (muted) → skill name (foreground, link on hover) → install count (muted, right-aligned)
- Hover: subtle accent background, no shadow

## Visual Effects

- **Terminal grid:** 40px gradient grid on heroes
- **Glows:** Low-opacity green box-shadow on buttons, inputs, focus rings
- **Scanlines:** Optional subtle animation on large containers (marketing only — not in docs)
- **Animations:** Fade-up entries; cursor blink for terminal loading states

## Do's and Don'ts

### Do
- Use brand green sparingly — one primary CTA per viewport
- Keep monospace dominant on registry, skills, MCP, and CLI surfaces
- Show real install commands (`npx skills init`) in terminal-styled blocks
- Maintain 4.5:1 contrast for body text; 3:1 for large headings
- Use borders and background contrast instead of shadows

### Don't
- Mix rounded and sharp corners in the same view (stick to 4–8px radius)
- Use generic Bootstrap-style buttons or purple AI-gradient clichés
- Apply drop shadows to cards
- Use sans-serif for registry tables or CLI output
- Overuse glow effects outside interactive/focus states

## Application to This Repository

When generating UI for `explainx.ai-skills` (docs site, landing pages, canvas artifacts):

| Surface | Mode | Notes |
|---------|------|-------|
| Skills catalog pages | Dark | Terminal blocks for install commands |
| Course / University pages | Light or dark | Sans allowed for long descriptions |
| Architecture docs | Light | Readable prose; code blocks in mono |
| Marketing heroes | Dark | Grid bg, neon green accent, bold mono headlines |

Pair with `SKILL.md` files for agent behavior; `DESIGN.md` defines how outputs **look**, skills define how agents **work**.

## Related Files

| File | Audience | Purpose |
|------|----------|---------|
| [README.md](README.md) | Humans | What this repo is |
| [architecture.md](architecture.md) | Engineering agents | Skills architecture decisions |
| `SKILL.md` (per skill) | Coding agents | Task workflows and triggers |
| **DESIGN.md** (this file) | Design agents | Visual identity and tokens |

## Validation

Validate tokens against the spec:
- ExplainX generator: https://explainx.ai/generate/design-md
- Stitch docs: https://stitch.withgoogle.com/docs/learn/design-md/
- Design registry: https://explainx.ai/designs
