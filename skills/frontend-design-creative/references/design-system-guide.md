# Design System Guide

Complete reference for defining the design system in Phase 5. Every value must be intentional and traceable to the stated intent from Phase 3.

## Table of Contents
- [Token Architecture](#token-architecture)
- [Typography](#typography)
- [Color Commitment](#color-commitment)
- [Depth Strategy](#depth-strategy)
- [Dark Mode Structure](#dark-mode-structure)

---

## Token Architecture

Token names must evoke the product's world — not generic scales.

```css
/* ✅ Evocative */
--ink: #1a1a2e;
--parchment: #f5f0e8;
--accent-ember: #c0392b;

/* ❌ Generic */
--gray-900: #1a1a2e;
--surface-1: #f5f0e8;
--accent: #c0392b;
```

Define tokens across five primitive categories:

```css
:root {
  /* Foreground — 4 levels minimum */
  --text-primary: ;
  --text-secondary: ;
  --text-tertiary: ;
  --text-muted: ;

  /* Background — surface elevation */
  --bg-canvas: ;
  --bg-surface: ;
  --bg-elevated: ;
  --bg-overlay: ;

  /* Border — separation hierarchy */
  --border-subtle: ;
  --border-default: ;
  --border-emphasis: ;
  --border-focus: ;

  /* Brand */
  --accent-primary: ;
  --accent-secondary: ;   /* Only if genuinely needed */

  /* Semantic */
  --semantic-success: ;
  --semantic-warning: ;
  --semantic-error: ;

  /* Typography */
  --font-display: ;
  --font-body: ;
  --font-ui: ;
  --font-mono: ;          /* Only if needed */

  /* Spacing scale */
  --space-1: ;            /* 4px */
  --space-2: ;            /* 8px */
  --space-3: ;            /* 12px */
  --space-4: ;            /* 16px — base */
  --space-6: ;            /* 24px */
  --space-8: ;            /* 32px */
  --space-12: ;           /* 48px */
  --space-16: ;           /* 64px */
  --space-24: ;           /* 96px */

  /* Border radius */
  --radius-sm: ;
  --radius-md: ;
  --radius-lg: ;
  --radius-full: 9999px;

  /* Transitions */
  --transition-fast: 150ms ease;
  --transition-normal: 200ms ease;
  --transition-slow: 300ms ease;
}
```

Rename all token names to match the product's world before implementation. The names above are structural placeholders — the final CSS should read like it belongs to this specific product.

---

## Typography

Typography is not a container — it IS the design.

### Rules
- Pair a distinctive display font with a refined body font
- Never use Inter, Roboto, Arial, Space Grotesk, or system fonts as primary display choices
- Build four distinguishable levels using size, weight, AND letter-spacing — not size alone

### Hierarchy Template

```css
.text-display  {
  font-size: clamp(2.5rem, 5vw, 4rem);
  font-weight: 700;
  letter-spacing: -0.03em;
  line-height: 1.1;
}

.text-headline {
  font-size: clamp(1.5rem, 3vw, 2.25rem);
  font-weight: 600;
  letter-spacing: -0.02em;
  line-height: 1.2;
}

.text-body {
  font-size: 1rem;
  font-weight: 400;
  letter-spacing: 0;
  line-height: 1.6;
}

.text-label {
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  text-transform: uppercase;
}

.text-caption {
  font-size: 0.875rem;
  font-weight: 400;
  line-height: 1.5;
}
```

### Font Selection Criteria

When choosing fonts, consider:
- Does this font belong in the product's world? A law firm and a surf shop need different voices.
- Is the display font distinctive enough to pass the Swap Test?
- Does the body font have comfortable reading metrics at 16px?
- Are the two fonts different enough to create contrast but similar enough to feel harmonious?

---

## Color Commitment

Intent must be systemic — not a label:
- If the intent is warm: surfaces, text, borders, accents, and typography must all be warm
- If the intent is dense: spacing, type size, and information architecture must all be dense
- If the intent is calm: motion, contrast, and saturation must all be calm

One accent color used with intention beats five colors without thought.

### Color Application Rules

| Element | Rule |
|---|---|
| Primary action (CTA) | Accent color — one per page, used consistently |
| Secondary action | Border or ghost style — never a second accent |
| Backgrounds | Maximum 3-4 surface levels from canvas to elevated |
| Text | Maximum 4 foreground levels from primary to muted |
| Borders | Derive from text colors at reduced opacity — never independent |
| Semantic colors | Success, warning, error — only where behavior demands it |

### Contrast Verification

Before finalizing:
- Primary text on canvas: must pass 4.5:1 (WCAG AA)
- Secondary text on canvas: must pass 4.5:1
- Large text (display, headline): must pass 3:1
- Accent on canvas: must pass 3:1 for interactive elements
- Text on accent background: must pass 4.5:1

---

## Depth Strategy

Choose ONE and commit — never mix approaches within the same project.

### Option A — Borders Only
Best for: technical, precise, dense interfaces

```css
border: 1px solid rgba(255,255,255,0.08);  /* dark theme */
border: 1px solid rgba(0,0,0,0.08);        /* light theme */
```

### Option B — Subtle Shadows
Best for: approachable, content-forward, editorial

```css
/* Level 1 — cards, containers */
box-shadow: 0 1px 3px rgba(0,0,0,0.08), 0 1px 2px rgba(0,0,0,0.04);

/* Level 2 — dropdowns, popovers */
box-shadow: 0 4px 12px rgba(0,0,0,0.1), 0 2px 4px rgba(0,0,0,0.06);

/* Level 3 — modals, overlays */
box-shadow: 0 12px 40px rgba(0,0,0,0.15), 0 4px 12px rgba(0,0,0,0.08);
```

### Option C — Surface Color Shifts
Best for: dark interfaces, elevation through lightness

```css
--bg-canvas:   hsl(220, 15%, 8%);
--bg-surface:  hsl(220, 15%, 11%);
--bg-elevated: hsl(220, 15%, 14%);
```

### Surface Elevation Rules (all strategies)
- Sidebars: same background as canvas, border separation only
- Dropdowns: one level above parent surface
- Inputs: slightly darker than surroundings — they receive content
- Modals: highest elevation level + overlay on background

---

## Dark Mode Structure

If the project needs both light and dark modes, structure tokens semantically:

```css
:root {
  /* Light mode defaults */
  --text-primary: hsl(220, 15%, 12%);
  --bg-canvas: hsl(0, 0%, 99%);
}

@media (prefers-color-scheme: dark) {
  :root {
    --text-primary: hsl(220, 15%, 90%);
    --bg-canvas: hsl(220, 15%, 8%);
  }
}
```

If only one mode: document the decision in the project's variables.css as a comment so it's not revisited mid-project.
