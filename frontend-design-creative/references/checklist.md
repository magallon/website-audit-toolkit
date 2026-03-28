# Validation Checklist

Complete checklist for Phase 12. Verify every item before presenting output. Do not deliver with any unchecked item.

---

## Intent and Craft
- [ ] All four domain exploration outputs produced before proposing direction
- [ ] 2-3 direction options presented with trade-offs
- [ ] Direction confirmed by user before coding began
- [ ] All four craft checks passed (Swap, Squint, Signature, Token)
- [ ] Every token name traceable to the product's world — no generic scales

## Design System
- [ ] All colors use CSS variables — no hardcoded hex values anywhere
- [ ] All fonts use CSS variables
- [ ] All spacing uses CSS variables
- [ ] One depth strategy used consistently — no mixing borders/shadows/shifts
- [ ] Four text hierarchy levels implemented with size, weight, AND letter-spacing
- [ ] Dark mode decision documented (even if decision is "light only")
- [ ] One accent color only — second accent has strong written justification if present

## Code Quality
- [ ] Valid and semantic HTML (header, nav, main, section, article, footer)
- [ ] No unused CSS classes
- [ ] No console.log or debug code
- [ ] No declared but unused variables
- [ ] Consistent BEM naming throughout
- [ ] CSS files organized by responsibility (variables, base, components, animations)
- [ ] CSS property order follows the standard (positioning → box model → visual → typography → transitions)
- [ ] JavaScript in strict mode

## Accessibility
- [ ] All images have alt attributes (descriptive for content, empty for decorative)
- [ ] Correct heading hierarchy — no skipped levels (h1 → h2 → h3, never h1 → h3)
- [ ] All interactive elements keyboard accessible
- [ ] Focus visible on all interactive elements with :focus-visible
- [ ] Contrast verified: 4.5:1 for normal text, 3:1 for large text
- [ ] `prefers-reduced-motion` respected for animations
- [ ] Navigation has `aria-label`

## Performance
- [ ] Images in WebP format where possible
- [ ] Images have width, height attributes
- [ ] Below-fold images have `loading="lazy"`
- [ ] Hero/above-fold images do NOT have `loading="lazy"`
- [ ] Fonts loaded with `display=swap`
- [ ] Font domains use `<link rel="preconnect">`
- [ ] Only font weights actually used are loaded
- [ ] Scripts use `defer` or placed at end of `<body>`
- [ ] No external libraries that can be replaced with native CSS/JS
- [ ] CSS and JS minified for production
- [ ] `.htaccess` configured for cPanel cache and compression

## Responsive
- [ ] Reviewed at 375px (mobile)
- [ ] Reviewed at 768px (tablet)
- [ ] Reviewed at 1280px (desktop)
- [ ] No horizontal overflow at any breakpoint
- [ ] No fixed pixel widths on containers
- [ ] All images have `max-width: 100%`

## Content and Meta
- [ ] No placeholder text anywhere
- [ ] No Lorem ipsum
- [ ] Language consistent throughout
- [ ] Open Graph meta tags present (og:title, og:description, og:image)
- [ ] Favicon configured (ico, svg, apple-touch-icon)
- [ ] Page-specific `<title>` and `<meta name="description">` on every page
