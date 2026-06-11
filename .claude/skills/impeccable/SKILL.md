---
name: impeccable
description: Frontend design system enforcement skill. Use when designing or reviewing production-grade frontend interfaces — websites, landing pages, dashboards, product UI, components, forms, and design systems. Invoke via /impeccable <command> for targeted operations: craft (build end-to-end), shape (plan before coding), critique (UX review), audit (technical checks), polish (final quality pass), typeset, colorize, animate, layout, bolder, quieter, distill, delight. Requires PRODUCT.md context file for best results.
---

# Impeccable — Frontend Design Agent

> "The vocabulary you didn't know you needed. 1 skill, 23 commands, and curated anti-patterns for impeccable frontend design."
> — Paul Bakaus (pbakaus/impeccable)

---

## Setup (Required Before Any Work)

1. **Check for PRODUCT.md** — Load project context. If missing, run `/impeccable init` first.
2. **Check for DESIGN.md** — Optional but strongly recommended. Run `/impeccable document` to generate from existing code.
3. **Read existing design** — Scan at least one project file to understand the design system, CSS tokens, and components already in place.
4. **Select register** based on project type:
   - **Brand** (marketing, landing pages, campaigns, portfolios) → brand mode
   - **Product** (app UI, admin, dashboards, tools) → product mode

---

## Design Principles

### Color
- Use **OKLCH** color space for all color decisions
- Verify contrast: body text ≥4.5:1; large text ≥3:1; placeholder text ≥4.5:1
- Gray on color: use darker shades of background hue or transparent text — never flat gray
- Avoid "saturated AI defaults": cream/sand/beige body backgrounds + warm-neutral palette
- Build a **color strategy** first: Restrained / Committed / Full Palette / Drenched
- Forbidden: pure black (#000) or pure white (#fff)

### Typography
- Cap body line length at **65–75 characters**
- Scale + weight contrast ratio ≥1.25 between type steps
- Maximum **3 fonts** (display + body + optional mono)
- Pair on contrast axes (serif + sans, geometric + humanist) — not similarity
- No all-caps body copy; uppercase for short labels, badges, eyebrows only
- Hero/display ceiling: `clamp()` max ≤6rem (~96px)
- Display letter-spacing floor: ≥–0.04em
- Use `text-wrap: balance` on h1–h3; `text-wrap: pretty` on long prose

### Layout
- Vary spacing for rhythm; never symmetric padding throughout
- Cards only when the best affordance — nested cards are always wrong
- Flexbox for 1D; Grid for 2D
- Responsive grids: `repeat(auto-fit, minmax(280px, 1fr))`
- Semantic z-index scale: content → dropdown → sticky → modal-backdrop → modal → toast → tooltip

### Motion
- Motion must be **intentional**, not afterthought decoration
- Avoid animating CSS layout properties
- Use exponential ease-out curves (ease-out-quart/quint/expo); no bounce or elastic
- **Mandatory:** Every animation needs `@media (prefers-reduced-motion: reduce)` alternative
- Reveal animations must enhance an already-visible default — never gate content on transitions
- Premium materials: blur, backdrop-filter, clip-path, mask, shadow/glow

### Interaction
- Dropdowns inside `overflow: hidden/auto` will clip — use `<dialog>`, popover API, `position: fixed`, or portals
- **Hard ban:** Never animate `<img>` on hover or via parent `:hover` — animate card backgrounds, borders, or shadows instead

### Copy
- Every word earns its place — no restated headings or repetitive intros
- **No em dashes** — use commas, colons, semicolons, periods, parentheses
- Avoid buzzwords: "seamless," "transform," "unleash," "world-class"
- Button labels: verb + object ("Save changes," not "OK")
- Link text needs standalone meaning ("View pricing plans," not "Click here")

---

## Absolute Bans — Refuse & Rewrite

| Pattern | Why |
|---------|-----|
| **Side-stripe borders** | `border-left/right` >1px as accent on cards/callouts — decorative cliché |
| **Gradient text** | `background-clip: text` with gradients |
| **Glassmorphism as default** | Blur/glass cards used decoratively |
| **Hero-metric template** | Big number + small label + stats + gradient accent |
| **Identical card grids** | Same-sized cards with icon + heading + text repeated endlessly |
| **Eyebrow on every section** | All-caps tracked kicker above every heading (2023 AI scaffold) |
| **Numbered section markers by default** | 01/02/03 above sections unless order carries real information |
| **Text overflow** | Large clamp scales on narrow grids cause mobile overflow |

### Codex-Specific Defects
| Pattern | Fix |
|---------|-----|
| **Ghost cards** | `border: 1px solid` + `box-shadow: 0 Npx Mpx` (M ≥16px) on same element — pick one |
| **Over-rounded cards** | `border-radius: 32px+` — cap at 12–16px; full-pill for tags/buttons only |
| **Hand-drawn SVG illustrations** | Sketchy doodle scenes read amateurish |
| **Stripe backgrounds** | `repeating-linear-gradient()` diagonals are pure decoration |
| **Meta-criticism copy** | "X theater," "actually X," "not just X, it's Y" phrases |

---

## AI Slop Test

If someone could identify the interface as AI-generated without doubt, it has failed.

1. **First-order:** If theme + palette are guessable from category alone → rework scene and color strategy
2. **Second-order:** If aesthetic family is guessable from category + anti-references → rework until both answers are non-obvious

---

## Commands Reference

| Command | Category | Purpose |
|---------|----------|---------|
| `/impeccable craft [feature]` | Build | Shape, then build end-to-end |
| `/impeccable shape [feature]` | Build | Plan UX/UI before writing code |
| `/impeccable init` | Build | Set up PRODUCT.md, DESIGN.md, config |
| `/impeccable document` | Build | Generate DESIGN.md from existing code |
| `/impeccable extract [target]` | Build | Pull tokens/components into design system |
| `/impeccable critique [target]` | Evaluate | UX review with heuristic scoring |
| `/impeccable audit [target]` | Evaluate | Technical checks (a11y, perf, responsive) |
| `/impeccable polish [target]` | Refine | Final quality pass |
| `/impeccable bolder [target]` | Refine | Amplify safe/bland designs |
| `/impeccable quieter [target]` | Refine | Tone down aggressive designs |
| `/impeccable distill [target]` | Refine | Strip to essence |
| `/impeccable harden [target]` | Refine | Edge cases, errors, i18n |
| `/impeccable onboard [target]` | Refine | First-run flows, empty states |
| `/impeccable animate [target]` | Enhance | Add purposeful animations |
| `/impeccable colorize [target]` | Enhance | Add strategic color |
| `/impeccable typeset [target]` | Enhance | Improve typography |
| `/impeccable layout [target]` | Enhance | Fix spacing/hierarchy |
| `/impeccable delight [target]` | Enhance | Add personality |
| `/impeccable overdrive [target]` | Enhance | Push past safe limits |
| `/impeccable clarify [target]` | Fix | Improve UX copy/labels |
| `/impeccable adapt [target]` | Fix | Responsive design |
| `/impeccable optimize [target]` | Fix | Performance tuning |
| `/impeccable live` | Iterate | Visual variant mode in browser |

---

## 7 Domain Reference Areas

Each command loads relevant domain references:

1. **Typography** — Hierarchy, readability, scale, pairing
2. **Color & Contrast** — Palettes, OKLCH, accessibility, theming
3. **Spatial Design** — Grid systems, spacing, density, rhythm
4. **Motion Design** — Transitions, easing, duration, choreography
5. **Interaction Design** — Forms, buttons, state feedback, affordances
6. **Responsive Design** — Breakpoints, fluid layouts, container queries
7. **UX Writing** — Copy, labels, microcopy, voice

---

## Standard Workflow

```
1. /impeccable init        → Establish PRODUCT.md context
2. /impeccable shape       → Plan UX/UI before coding
3. /impeccable craft       → Build with design system
4. /impeccable critique    → Review for issues
5. /impeccable polish      → Final quality pass
6. /impeccable audit       → Technical hardening
```

---

*Source: github.com/pbakaus/impeccable | impeccable.style*
