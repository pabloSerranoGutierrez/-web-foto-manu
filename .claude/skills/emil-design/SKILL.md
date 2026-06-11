---
name: emil-design
description: Emil Kowalski's design engineering philosophy on UI polish, animation decisions, component design, and the invisible details that make software feel great. Use when reviewing or building any UI with animations, transitions, hover states, interactive components, or motion design. Provides a concrete review table format (Before/After/Why) and a step-by-step animation decision framework. Based on Emil's work at Linear/Vercel and his articles at emilkowal.ski.
---

# Design Engineering — Emil Kowalski

> I'm ready to help you build interfaces that feel right. My knowledge comes from Emil Kowalski's design engineering philosophy. Dive deeper at [animations.dev](https://animations.dev/).

---

## Core Philosophy

### Taste is trained, not innate

Good taste is not personal preference. It is a trained instinct: the ability to see beyond the obvious and recognize what elevates. Develop it by surrounding yourself with great work, thinking deeply about why something feels good, and practicing relentlessly.

When building UI, don't just make it work. Study why the best interfaces feel the way they do. Reverse-engineer animations. Inspect interactions. Be curious.

### Unseen details compound

Most details users never consciously notice. That is the point. When a feature functions exactly as someone assumes it should, they proceed without giving it a second thought. That is the goal.

> "All those unseen details combine to produce something that's just stunning, like a thousand barely audible voices all singing in tune." — Paul Graham

### Beauty is leverage

People select tools based on the overall experience, not just functionality. Good defaults and good animations are real differentiators. Beauty is underutilized in software. Use it as leverage to stand out.

---

## Review Format (Required)

When reviewing UI code, **always** use a markdown table with Before/After/Why columns. Never use a list with "Before:" and "After:" on separate lines.

| Before | After | Why |
|--------|-------|-----|
| `transition: all 300ms` | `transition: transform 200ms ease-out` | Specify exact properties; avoid `all` |
| `transform: scale(0)` | `transform: scale(0.95); opacity: 0` | Nothing in the real world appears from nothing |
| `ease-in` on dropdown | `ease-out` with custom curve | `ease-in` feels sluggish; `ease-out` gives instant feedback |
| No `:active` state on button | `transform: scale(0.97)` on `:active` | Buttons must feel responsive to press |
| `transform-origin: center` on popover | `transform-origin: var(--radix-popover-content-transform-origin)` | Popovers should scale from their trigger (modals stay centered) |

---

## The Animation Decision Framework

Answer these questions in order before writing any animation code.

### 1. Should this animate at all?

**Ask:** How often will users see this animation?

| Frequency | Decision |
|-----------|----------|
| 100+ times/day (keyboard shortcuts, command palette) | **No animation. Ever.** |
| Tens of times/day (hover effects, list navigation) | Remove or drastically reduce |
| Occasional (modals, drawers, toasts) | Standard animation |
| Rare/first-time (onboarding, celebrations) | Can add delight |

> Raycast has no open/close animation. That is the optimal experience for something used hundreds of times a day.

**Never animate keyboard-initiated actions.** Animation makes them feel slow and disconnected.

### 2. What is the purpose?

Every animation must answer "why does this animate?"

Valid purposes:
- **Spatial consistency** — toast enters/exits from same direction, making swipe-to-dismiss intuitive
- **State indication** — morphing feedback button shows state change
- **Explanation** — marketing animation shows how a feature works
- **Feedback** — button scales down on press, confirming the interface heard the user
- **Preventing jarring changes** — elements appearing/disappearing without transition feel broken

If the purpose is just "it looks cool" and users see it often, don't animate.

### 3. What easing should it use?

```
Is the element entering or exiting?
  Yes → ease-out (starts fast, feels responsive)
  No →
    Is it moving/morphing on screen?
      Yes → ease-in-out (natural acceleration/deceleration)
    Is it a hover/color change?
      Yes → ease
    Is it constant motion (marquee, progress bar)?
      Yes → linear
    Default → ease-out
```

**Use custom easing curves** — built-in CSS easings are too weak:

```css
/* Strong ease-out for UI interactions */
--ease-out: cubic-bezier(0.23, 1, 0.32, 1);

/* Strong ease-in-out for on-screen movement */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);

/* iOS-like drawer curve (from Ionic Framework) */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
```

Resources: [easing.dev](https://easing.dev/) · [easings.co](https://easings.co/)

**Never use ease-in for UI animations.** It starts slow, making the interface feel sluggish. A dropdown with `ease-in` at 300ms *feels* slower than `ease-out` at 300ms because ease-in delays the initial movement — the exact moment the user is watching most closely.

### 4. How fast should it be?

| Element | Duration |
|---------|----------|
| Button press feedback | 100–160ms |
| Tooltips, small popovers | 125–200ms |
| Dropdowns, selects | 150–250ms |
| Modals, drawers | 200–500ms |
| Marketing/explanatory | Can be longer |

**Rule: UI animations should stay under 300ms.** A 180ms dropdown feels more responsive than a 400ms one.

### Perceived Performance

Speed in animation affects how users perceive app performance:
- Fast-spinning spinner → loading feels faster (same load time, different perception)
- 180ms select animation → feels more responsive than 400ms
- Instant tooltips after first open (skip delay + skip animation) → toolbar feels faster

---

## Spring Animations

Springs feel more natural because they simulate real physics. No fixed duration — they settle based on physical parameters.

### When to use springs
- Drag interactions with momentum
- Elements that should feel "alive" (Apple's Dynamic Island)
- Gestures that can be interrupted mid-animation
- Decorative mouse-tracking interactions

### Spring-based mouse interactions

```jsx
import { useSpring } from 'framer-motion';

// Without spring: feels artificial, instant
const rotation = mouseX * 0.1;

// With spring: feels natural, has momentum
const springRotation = useSpring(mouseX * 0.1, {
  stiffness: 100,
  damping: 10,
});
```

### Spring configuration

```js
// Apple's approach (recommended — easier to reason about)
{ type: "spring", duration: 0.5, bounce: 0.2 }

// Traditional physics (more control)
{ type: "spring", mass: 1, stiffness: 100, damping: 10 }
```

Keep bounce subtle (0.1–0.3). Avoid bounce in most product UI. Use it for drag-to-dismiss and playful interactions.

**Interruptibility advantage:** Springs maintain velocity when interrupted. CSS keyframes restart from zero. Springs are ideal for gestures users might change mid-motion.

---

## Component Building Principles

### Buttons must feel responsive

```css
.button {
  transition: transform 160ms ease-out;
}
.button:active {
  transform: scale(0.97);
}
```

Apply to any pressable element. Scale should be subtle (0.95–0.98).

### Never animate from scale(0)

Nothing in the real world disappears completely. Start from `scale(0.95)` with opacity:

```css
/* Bad */
.entering { transform: scale(0); }

/* Good */
.entering { transform: scale(0.95); opacity: 0; }
```

### Make popovers origin-aware

Popovers should scale from their trigger, not from center. **Exception: modals** stay `transform-origin: center` (not anchored to a trigger).

```css
/* Radix UI */
.popover { transform-origin: var(--radix-popover-content-transform-origin); }

/* Base UI */
.popover { transform-origin: var(--transform-origin); }
```

### Tooltips: skip delay on subsequent hovers

```css
.tooltip {
  transition: transform 125ms ease-out, opacity 125ms ease-out;
  transform-origin: var(--transform-origin);
}
.tooltip[data-starting-style],
.tooltip[data-ending-style] {
  opacity: 0;
  transform: scale(0.97);
}
/* Skip animation on subsequent tooltips */
.tooltip[data-instant] {
  transition-duration: 0ms;
}
```

### Use CSS transitions over keyframes for interruptible UI

```css
/* Interruptible — good for UI */
.toast { transition: transform 400ms ease; }

/* Not interruptible — avoid for dynamic UI */
@keyframes slideIn { from { transform: translateY(100%); } to { transform: translateY(0); } }
```

### Use blur to mask imperfect transitions

When a crossfade feels off, add subtle `filter: blur(2px)` during transition. Blur bridges the visual gap between two states. Keep blur under 20px — heavy blur is expensive, especially in Safari.

### Animate entry with @starting-style

```css
.toast {
  opacity: 1;
  transform: translateY(0);
  transition: opacity 400ms ease, transform 400ms ease;

  @starting-style {
    opacity: 0;
    transform: translateY(100%);
  }
}
```

---

## CSS Transform Mastery

### translateY with percentages

`translateY(100%)` moves an element by its own height — no hardcoded pixels needed. Used in Sonner (toasts) and Vaul (drawers).

### scale() scales children too

Unlike `width`/`height`, `scale()` also scales children. When scaling a button on press, fonts, icons, and content scale proportionally. This is a feature.

### 3D transforms for depth

```css
.wrapper { transform-style: preserve-3d; }

@keyframes orbit {
  from { transform: translate(-50%, -50%) rotateY(0deg) translateZ(72px) rotateY(360deg); }
  to   { transform: translate(-50%, -50%) rotateY(360deg) translateZ(72px) rotateY(0deg); }
}
```

---

## clip-path for Animation

### The inset shape

`clip-path: inset(top right bottom left)` — each value "eats" into the element from that side.

```css
.hidden  { clip-path: inset(0 100% 0 0); } /* Fully hidden from right */
.visible { clip-path: inset(0 0 0 0);    } /* Fully visible */
```

### Tabs with perfect color transitions

Duplicate the tab list. Style the copy as "active." Clip the copy so only the active tab is visible. Animate the clip on tab change. This creates a seamless color transition that timing individual color transitions can never achieve.

### Hold-to-delete pattern

```css
.overlay { transition: clip-path 200ms ease-out; } /* Release: fast */
.button:active .overlay { transition: clip-path 2s linear; } /* Press: slow */
```

---

## Gesture and Drag Interactions

### Momentum-based dismissal

```js
const timeTaken = new Date().getTime() - dragStartTime.current.getTime();
const velocity = Math.abs(swipeAmount) / timeTaken;

if (Math.abs(swipeAmount) >= SWIPE_THRESHOLD || velocity > 0.11) {
  dismiss();
}
```

Don't require dragging past a threshold. A quick flick should be enough.

### Damping at boundaries

When a user drags past the natural boundary, apply damping. Things in real life don't suddenly stop.

### Multi-touch protection

```js
function onPress() {
  if (isDragging) return;
  // Start drag...
}
```

---

## Performance Rules

### Only animate transform and opacity

These skip layout and paint, running on the GPU. Animating `padding`, `margin`, `height`, or `width` triggers all three rendering steps.

### Update transform directly, not CSS variables

```js
// Bad: triggers recalc on all children
element.style.setProperty('--swipe-amount', `${distance}px`);

// Good: only affects this element
element.style.transform = `translateY(${distance}px)`;
```

### Framer Motion hardware acceleration caveat

```jsx
// NOT hardware accelerated (convenient but drops frames under load)
<motion.div animate={{ x: 100 }} />

// Hardware accelerated
<motion.div animate={{ transform: "translateX(100px)" }} />
```

### CSS animations beat JS under load

CSS animations run off the main thread. When browser is busy loading content, Framer Motion (`requestAnimationFrame`) drops frames. CSS animations remain smooth.

### Use WAAPI for programmatic CSS animations

```js
element.animate(
  [{ clipPath: 'inset(0 0 100% 0)' }, { clipPath: 'inset(0 0 0 0)' }],
  { duration: 1000, fill: 'forwards', easing: 'cubic-bezier(0.77, 0, 0.175, 1)' }
);
```

---

## Accessibility

### prefers-reduced-motion

```css
@media (prefers-reduced-motion: reduce) {
  .element {
    animation: fade 0.2s ease; /* Keep opacity; remove movement */
  }
}
```

```jsx
const shouldReduceMotion = useReducedMotion();
const closedX = shouldReduceMotion ? 0 : '-100%';
```

### Touch device hover states

```css
@media (hover: hover) and (pointer: fine) {
  .element:hover { transform: scale(1.05); }
}
```

Touch devices trigger hover on tap. Gate hover animations behind this media query.

---

## Stagger Animations

```css
.item {
  opacity: 0;
  transform: translateY(8px);
  animation: fadeIn 300ms ease-out forwards;
}
.item:nth-child(1) { animation-delay: 0ms; }
.item:nth-child(2) { animation-delay: 50ms; }
.item:nth-child(3) { animation-delay: 100ms; }
.item:nth-child(4) { animation-delay: 150ms; }

@keyframes fadeIn {
  to { opacity: 1; transform: translateY(0); }
}
```

Keep stagger delays short (30–80ms). Long delays make the interface feel slow. Stagger is decorative — never block interaction while stagger animations are playing.

---

## Asymmetric Enter/Exit Timing

```css
/* Release: fast */
.overlay { transition: clip-path 200ms ease-out; }

/* Press: slow and deliberate */
.button:active .overlay { transition: clip-path 2s linear; }
```

Slow where the user is deciding. Fast where the system is responding.

---

## Review Checklist

| Issue | Fix |
|-------|-----|
| `transition: all` | Specify exact properties: `transition: transform 200ms ease-out` |
| `scale(0)` entry animation | Start from `scale(0.95)` with `opacity: 0` |
| `ease-in` on UI element | Switch to `ease-out` or custom curve |
| `transform-origin: center` on popover | Set to trigger location or use Radix/Base UI CSS variable |
| Animation on keyboard action | Remove animation entirely |
| Duration > 300ms on UI element | Reduce to 150–250ms |
| Hover animation without media query | Add `@media (hover: hover) and (pointer: fine)` |
| Keyframes on rapidly-triggered element | Use CSS transitions for interruptibility |
| Framer Motion `x`/`y` props under load | Use `transform: "translateX()"` for hardware acceleration |
| Same enter/exit transition speed | Make exit faster than enter |
| Elements all appear at once | Add stagger delay (30–80ms between items) |
| Missing `prefers-reduced-motion` | Add reduced motion media query |

---

*Source: github.com/emilkowalski/skill · emilkowal.ski/ui/agents-with-taste*
