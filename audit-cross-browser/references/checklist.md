# Quick Reference Checklist — Cross-Browser Compatibility Audit

## CSS Vendor Prefixes
- [ ] `backdrop-filter` has `-webkit-backdrop-filter`
- [ ] `position: sticky` has `-webkit-sticky`
- [ ] `-webkit-line-clamp` used with `-webkit-box` and `-webkit-box-orient`
- [ ] `-webkit-appearance: none` on form elements before custom styling
- [ ] `-webkit-user-select` alongside `user-select`

## CSS Feature Fallbacks
- [ ] `100dvh` has `100vh` fallback on line before
- [ ] `gap` in Flexbox verified — margin fallback if Safari < 14.1 needed
- [ ] `aspect-ratio` has padding-top fallback if Safari 14 required
- [ ] `backdrop-filter` has solid background fallback via `@supports not`
- [ ] `scroll-behavior: smooth` accepted as progressive enhancement
- [ ] No individual `translate`/`rotate`/`scale` — use `transform` shorthand
- [ ] Custom scrollbar includes Firefox `scrollbar-width`/`scrollbar-color`

## Image Formats
- [ ] All AVIF images have WebP fallback
- [ ] All WebP images have JPEG/PNG fallback
- [ ] `<picture>` element used for format serving

## JavaScript APIs
- [ ] `navigator.clipboard` has `execCommand` fallback
- [ ] `localStorage` wrapped in try/catch
- [ ] `scrollIntoView` smooth has `scrollBehavior` feature check
- [ ] `NodeList`: only `forEach` used directly — `.map`/`.filter` on Arrays only
- [ ] `IntersectionObserver` has feature detection and visible fallback

## HTML Features
- [ ] `<dialog>` has functional fallback if used
- [ ] `type="date"` inconsistency accepted or replaced
- [ ] HTML5 form validation differences accepted

## Safari-Specific
- [ ] Modal scroll uses `position: fixed` — not `overflow: hidden` on body
- [ ] `overflow: hidden` + `border-radius` uses `isolation: isolate`
- [ ] No `position: fixed` inside elements with `transform`
- [ ] All inputs `font-size: 1rem` minimum — prevents iOS zoom
- [ ] Scroll snap has `-webkit-overflow-scrolling: touch`

## Progressive Enhancement
- [ ] Advanced CSS wrapped in `@supports`
- [ ] Core content accessible without JS
- [ ] Layout intact when advanced features absent

## Testing
- [ ] Tested in Chrome latest
- [ ] Tested in Safari latest (macOS)
- [ ] Tested in Safari on iOS
- [ ] Tested in Firefox latest
- [ ] No console errors in any browser
- [ ] Layout verified at all breakpoints in all browsers