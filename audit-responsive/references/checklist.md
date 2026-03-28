# Quick Reference Checklist — Responsive Design Audit

## Mobile-First Foundation
- [ ] All base styles target mobile
- [ ] All media queries use `min-width`
- [ ] No desktop-first `max-width` overrides
- [ ] Consistent breakpoint scale — no arbitrary values
- [ ] No common styles duplicated across breakpoints

## Fluid Typography and Spacing
- [ ] All headings use `clamp()` — no fixed `px`
- [ ] All `clamp()` values include `rem` — no `vw` alone
- [ ] Body text minimum `1rem` (16px) on mobile
- [ ] Small text minimum `0.875rem` (14px)
- [ ] Form inputs `font-size: 1rem` — prevents iOS zoom
- [ ] `line-height: 1.5` on body text
- [ ] `line-height: 1.2` on headings
- [ ] `max-width: 65ch` on paragraph text
- [ ] Section spacing uses `clamp()`

## Viewport Units
- [ ] No `100vh` on full-screen sections — use `100dvh`
- [ ] `vh` fallback present before `dvh`

## Layout
- [ ] All containers use `width: 90%` + `max-width` + `margin-inline: auto`
- [ ] No fixed `px` widths wider than 320px without `max-width`
- [ ] Grid items wrap correctly at all breakpoints
- [ ] Flex items wrap with `flex-wrap: wrap` and `flex: 1 1 minpx`
- [ ] No horizontal overflow at any breakpoint
- [ ] `overflow-wrap: break-word` on all text containers
- [ ] Tables wrapped in scrollable container
- [ ] Main content appears before sidebar on mobile

## Navigation
- [ ] Mobile toggle present and functional
- [ ] Toggle updates `aria-expanded` on click
- [ ] Desktop navigation hidden on mobile via `display: none`
- [ ] Mobile menu keyboard accessible
- [ ] Active page indicated in mobile navigation

## Touch Targets and Interactions
- [ ] All buttons minimum 44×44px
- [ ] All navigation links minimum 44px height
- [ ] All form controls minimum 44px height
- [ ] Minimum 8px spacing between interactive elements
- [ ] Icon-only buttons have 44px tap area via padding or `::after`
- [ ] All `:hover` effects wrapped in `@media (hover: hover)`

## Viewport Configuration
- [ ] `viewport-fit=cover` in meta viewport tag
- [ ] No `user-scalable=no`
- [ ] Content usable at 200% zoom
- [ ] Fixed bottom elements use `env(safe-area-inset-bottom)`

## Images
- [ ] `max-width: 100%` and `height: auto` on all images globally
- [ ] Hero images use `dvh` for height
- [ ] Images in fixed-height containers use `object-fit`
- [ ] Card images use `aspect-ratio` instead of fixed height
- [ ] Background images change per breakpoint when art direction needed
- [ ] No images with fixed `px` width wider than mobile viewport

## Testing
- [ ] Tested at 320px, 375px, 414px, 768px, 1024px, 1280px, 1440px
- [ ] Tested in portrait and landscape orientations
- [ ] No horizontal scrolling at any viewport
- [ ] No content cut off by fixed navbar
- [ ] No z-index stacking problems on mobile