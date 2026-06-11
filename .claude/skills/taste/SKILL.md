---
name: taste
description: Quality enforcement layer for eliminating generic AI aesthetics in frontend code. Use when building or reviewing UI components, pages, or applications to ensure premium visual quality, authentic content, and distinctive design that avoids common AI-generated patterns. Activate when starting any new page or component from scratch, reviewing existing UI before shipping, auditing for AI-generated aesthetic patterns, or implementing animations and micro-interactions.
---

# Taste — Anti-Slop Frontend Skill

> frontend-design = "what to build" (creative direction, brand lock, aesthetic choice)
> taste = "how to build it with premium quality" (anti-slop rules, detail enforcement, interaction fidelity)

---

## Section 0 — Brief Inference First

Before writing a single line of code, declare a **design read** in one sentence:

> "This is a [page type] for [audience], going for [vibe], referencing [signals], constrained by [limits]."

This prevents defaulting to generic AI aesthetics. Never skip this step.

---

## Section 1 — The Three Dials

All design decisions are governed by three tunable parameters. State them explicitly before building.

| Dial | Range | Default | Controls |
|------|-------|---------|----------|
| **DESIGN_VARIANCE** | 1–10 | 6 | Layout symmetry (1=symmetric grids, 10=collage/editorial) |
| **MOTION_INTENSITY** | 1–10 | 5 | Animation complexity (1=static, 10=cinematic) |
| **VISUAL_DENSITY** | 1–10 | 4 | Content spacing (1=ultra-spacious, 10=information-packed) |

Adjust dials based on brief analysis, not personal preference. Justify every deviation from defaults.

---

## Section 2 — Typography Discipline

- **Banned default fonts:** Inter, DM Sans, Fraunces, Instrument Serif — reach for Geist, Outfit, Cabinet Grotesk, or category-appropriate alternatives
- Sans-serif by default; serif only when explicitly justified by brief/audience
- Display headings: tight letter-spacing (≥–0.04em), never loose
- Cap body line length at **65–75 characters**
- Use `text-wrap: balance` on h1–h3; `text-wrap: pretty` on prose
- Hero: max 2-line headlines, ≤20-word subtext, max four text elements (eyebrow + headline + subtext + CTAs)
- Enforce italic descender clearance in display type
- No all-caps body copy; uppercase reserved for short labels and badges only

---

## Section 3 — Layout Hard Rules

- Heroes must fit initial viewport
- Navigation: single line at desktop, max 80px height
- No more than two consecutive "image + text" zigzag sections
- Bento grids: exact cell count must match content
- One theme (light/dark) locked across entire page
- Flexbox for 1D layouts; CSS Grid for 2D
- Responsive grids without breakpoints: `repeat(auto-fit, minmax(280px, 1fr))`
- Cards only when they're the best affordance — nested cards are always wrong
- Vary spacing for rhythm; no symmetric padding throughout

---

## Section 4 — The AI Tells (Absolute Bans)

These patterns immediately reveal AI generation. Refuse and rewrite:

### Visual Bans
- Equal-width columns across all layouts
- Cards forced to identical heights
- Centered body text (headlines and CTAs only are acceptable)
- Uniform shadow application everywhere
- Side-stripe borders (`border-left/right` >1px as accent on cards/lists/callouts)
- Gradient text (`background-clip: text` with gradients)
- Glassmorphism used decoratively as default
- Hero-metric template (big number + small label + stats + gradient accent)
- Identical card grids (same-sized cards with icon + heading + text repeated endlessly)
- Over-rounded cards (`border-radius: 32px+`; cap at 12–16px, full-pill for tags/buttons only)
- Hand-drawn SVG illustrations (sketchy/doodle-style reads amateurish)
- Stripe backgrounds (`repeating-linear-gradient()` diagonals)
- Ghost cards: `border: 1px solid` + `box-shadow: 0 Npx Mpx` (M ≥16px) on same element — pick one

### Layout Bans
- Predictable section sequencing
- Three-column equal feature grids as default pattern
- Eyebrow on every section (max one per three sections)
- Numbered section markers 01/02/03 unless order carries real information
- Fake visuals — never use div-based mock product UIs; use real images or generated content

### Content Bans (Absolute)
- **Em-dash ban:** Zero em-dashes (`—`) anywhere on the page. Use commas, colons, semicolons, periods, parentheses
- Generic section headings: "How It Works," "Features," "Why Choose Us"
- Superlatives: "Revolutionary," "Game-changing," "Seamlessly," "World-class," "Transform," "Unleash"
- Vague social proof and round-number claims
- Lorem ipsum or placeholder text
- Meta-criticism copy: "X theater," "actually X," "not just X, it's Y"
- Photo credits, version labels, locale strips as decoration
- Button labels: use verb + object ("Save changes"), never vague ("OK," "Click here")

### Color Bans
- Default AI palette: cream/sand/beige body backgrounds paired with warm-neutral palette
- Saturated AI defaults: avoid as starting point
- Pure black (#000) or pure white (#fff) — use near-black/near-white
- Flat gray on colored backgrounds — use darker hue shades or transparent text

---

## Section 5 — Color Strategy

Build a **color strategy** before picking any colors:

| Strategy | When to use |
|----------|------------|
| **Restrained** | Neutrals + one accent (SaaS dashboards, tools) |
| **Committed** | One saturated color 30–60% of surface area |
| **Full Palette** | 3–4 defined roles (marketing, portfolios) |
| **Drenched** | Surface IS the color (bold campaigns) |

- Use **OKLCH** color space for all color decisions
- Build tinted shadows (brand-color influenced, never generic grey)
- Verify contrast: body text ≥4.5:1; large text ≥3:1; placeholder ≥4.5:1
- `gray-on-color`: use darker shades of the background's hue

---

## Section 6 — Motion Standards

- **MOTION_INTENSITY ≤ 3:** Static only, no transitions except opacity
- **MOTION_INTENSITY 4–6:** Subtle transitions, enter/exit animations, hover feedback
- **MOTION_INTENSITY 7–10:** Rich choreography, stagger, spring physics, parallax

### Always
- Animate only `transform` and `opacity` (GPU-only — never layout properties)
- Use exponential ease-out curves (ease-out-quart/quint/expo); no bounce or elastic in product UI
- Staggered reveals for lists and grids (30–80ms between items)
- Tactile feedback through spring physics on interactive elements
- Buttons: `transform: scale(0.97)` on `:active`
- Never animate from `scale(0)` — start from `scale(0.95)` + `opacity: 0`
- Skeleton loaders must match actual content shapes

### Never
- Animate keyboard-initiated actions (used 100+ times/day)
- Animate CSS layout properties (`height`, `width`, `padding`, `margin`)
- Use ease-in for UI entrance animations (feels sluggish)
- Animate `<img>` elements directly on hover — animate card backgrounds, borders, or shadows instead
- Gate content visibility on transitions (reveal animations must enhance an already-visible default)

### Mandatory Accessibility
```css
@media (prefers-reduced-motion: reduce) {
  /* Reduce or remove motion; keep opacity transitions that aid comprehension */
}
```
Required when `MOTION_INTENSITY > 3`. No exceptions.

---

## Section 7 — One System Per Project

Either use an official design system OR build from scratch. Never mix.

| Context | System |
|---------|--------|
| Microsoft/Enterprise | Fluent UI |
| Google-adjacent | Material Web 3 |
| IBM Analytics | Carbon |
| Shopify | Polaris |
| GitHub | Primer |
| Public-sector | GOV.UK / USWDS |
| Modern SaaS | shadcn/ui + Tailwind v4 |

---

## Section 8 — Performance Guardrails

- Animate only `transform` and `opacity`
- Strict z-index discipline: content (0–9) → dropdown (10–49) → sticky (50–99) → modal-backdrop (100–149) → modal (150–199) → toast (200–249) → tooltip (250+)
- Optimize images with `next/image` or equivalent
- Preload critical fonts
- Dual dark/light mode from the start

---

## Section 9 — The AI Slop Test

If someone could identify the interface as AI-generated without doubt, it has failed.

**Two-altitude check:**
1. **First-order:** If theme + palette are guessable from category alone → rework scene and color strategy
2. **Second-order:** If aesthetic family is guessable from category + anti-references → rework until both answers are non-obvious

---

## Pre-Flight Checklist

Before delivering any output, verify:

- [ ] Zero em-dashes anywhere
- [ ] One accent color used consistently
- [ ] Button text readable (WCAG AA contrast, 4.5:1)
- [ ] Form labels above inputs with helper text
- [ ] Real images or properly generated placeholders (no fake screenshots)
- [ ] Motion motivated and justified in brief
- [ ] Mobile collapse explicit and tested
- [ ] All visible copy grammatically sound and non-AI
- [ ] No banned fonts, patterns, or content formulas
- [ ] prefers-reduced-motion handled if MOTION_INTENSITY > 3
- [ ] No nested cards
- [ ] No em-dashes (check again)

---

## Style Archetypes

| Archetype | VARIANCE / MOTION / DENSITY | Best for |
|-----------|----------------------------|----------|
| **Standard** | 6 / 5 / 4 | Landing pages, portfolios |
| **Soft-Premium** | 4 / 3 / 3 | Checkout, payment flows |
| **Editorial-Minimal** | 7 / 2 / 3 | Blogs, documentation |
| **SaaS Dashboard** | 3 / 4 / 7 | Product UI, admin |
| **Bold Campaign** | 8 / 7 / 5 | Marketing, events |

---

*Source: leadgenjay.com/skills/taste + Leonxlnx/taste-skill (GitHub)*
