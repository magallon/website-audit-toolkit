# Quick Reference Checklist — Performance Audit

## Core Web Vitals
- [ ] LCP image does NOT have `loading="lazy"`
- [ ] LCP image has `fetchpriority="high"`
- [ ] LCP image preloaded with `<link rel="preload">`
- [ ] All images and videos have explicit `width` and `height`
- [ ] Animations use `transform` and `opacity` only
- [ ] No JavaScript tasks blocking main thread > 50ms

## Page Weight
- [ ] Total page weight < 1 MB (ideal < 500 KB)
- [ ] No single resource > 500 KB
- [ ] Total JS < 300 KB uncompressed
- [ ] Total CSS < 150 KB uncompressed
- [ ] Total inline SVG < 100 KB per page

## Images
- [ ] Hero uses AVIF → WebP → JPEG hierarchy via `<picture>`
- [ ] All images use width descriptors `w` not density descriptors `x`
- [ ] All `<img>` with `srcset` have correct `sizes` attribute
- [ ] `sizes` value matches actual rendered width at each breakpoint
- [ ] LCP image: `loading="eager"` + `fetchpriority="high"`
- [ ] All below-fold images: `loading="lazy"`
- [ ] No `loading="lazy"` on above-fold images
- [ ] All images have explicit `width` and `height`
- [ ] Images in fixed containers use `object-fit`
- [ ] Art direction uses `<picture>` with `media` queries

## CSS
- [ ] All stylesheets loaded in `<head>` with `<link>`, no `@import`
- [ ] No unused CSS files
- [ ] Minified for production
- [ ] No render-blocking CSS (critical CSS preloaded)
- [ ] `transition` specifies properties explicitly, never `all`

## JavaScript
- [ ] All scripts use `defer` or placed at end of `<body>`
- [ ] No unused JS files
- [ ] Minified for production
- [ ] No synchronous DOM queries in loops

## Fonts
- [ ] `<link rel="preconnect">` for font domains
- [ ] Google Fonts loaded with `&display=swap`
- [ ] Only used font weights loaded
- [ ] Critical font preloaded if above-fold

## Loading Strategy
- [ ] `<link rel="preconnect">` for all critical external domains
- [ ] LCP image preloaded
- [ ] `<link rel="dns-prefetch">` for non-critical external domains
- [ ] All below-fold images and iframes use `loading="lazy"`

## cPanel Server
- [ ] `.htaccess` exists at project root
- [ ] GZIP compression configured
- [ ] Cache expiration headers for CSS/JS (1 month)
- [ ] Cache expiration headers for images/fonts (1 year)
- [ ] HTTPS enforcement redirect configured

## HTML Document
- [ ] `<!DOCTYPE html>` as first line
- [ ] `<meta charset="UTF-8">` within first 1024 bytes
- [ ] `<meta name="viewport">` present
- [ ] Resource hints before stylesheets
- [ ] CSS before content
- [ ] Scripts with `defer`
- [ ] `<title>` present and descriptive

## Animation Runtime
- [ ] `will-change` not declared in static CSS — only via JS or conditional class
- [ ] No more than 5 active `will-change` layers simultaneously
- [ ] `backdrop-filter` count < 9 per page
- [ ] No `backdrop-filter` on elements > 50% viewport combined with animation
- [ ] `@supports not (backdrop-filter)` fallback exists

## WebGL & Canvas
- [ ] WebGL `antialias: false` on mobile
- [ ] Canvas DPR capped at 2
- [ ] Animation loop pauses when off-screen (`IntersectionObserver`)
- [ ] `webglcontextlost` event handled
- [ ] No WebGL running without visibility check

## Inline SVG
- [ ] No single inline SVG > 20 KB
- [ ] Total inline SVG < 100 KB per page
- [ ] Static SVG illustrations use `<img>`, not inline
- [ ] `viewBox` (case-sensitive) present on all SVGs
- [ ] No duplicate gradient/filter definitions across SVGs
- [ ] SVG animations respect `prefers-reduced-motion`

## Accessibility & Motion
- [ ] `@media (prefers-reduced-motion: reduce)` covers all animations
- [ ] JS animations check `matchMedia('(prefers-reduced-motion: reduce)')`
- [ ] WebGL/Canvas respects motion preference
- [ ] Scroll-driven animations have static fallback

## Third-Party
- [ ] All external CDN links use HTTPS
- [ ] External scripts use `defer` or `async`
- [ ] No unused external libraries
- [ ] Single font provider