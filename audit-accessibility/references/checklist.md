# Quick Reference Checklist — Accessibility Audit

## Perceivable
- [ ] All informative images have descriptive alt text
- [ ] All decorative images have `alt=""`
- [ ] All functional images describe the action
- [ ] No filename or "image of" used as alt text
- [ ] Primary text contrast ≥ 4.5:1
- [ ] Secondary text contrast ≥ 4.5:1
- [ ] Large text contrast ≥ 3:1
- [ ] UI components contrast ≥ 3:1
- [ ] Information not conveyed by color alone
- [ ] Links distinguishable from body text by more than color
- [ ] Error states include icon or text, not only color
- [ ] Decorative SVGs have `aria-hidden="true"` and `focusable="false"`
- [ ] Meaningful SVGs have `aria-label` and `role="img"`

## Operable
- [ ] All interactive elements keyboard accessible
- [ ] No `<div>` or `<span>` with click handler without role and tabindex
- [ ] No `<a href="javascript:void(0)">`
- [ ] No `<a>` wrapping `<button>`
- [ ] Focus indicator visible on all interactive elements
- [ ] No `outline: none` without alternative focus style
- [ ] `:focus-visible` used instead of `:focus` where appropriate
- [ ] No positive tabindex values
- [ ] DOM order matches visual reading order
- [ ] Skip link present as first focusable element on every page
- [ ] Skip link target exists with `tabindex="-1"`
- [ ] No keyboard traps except modals
- [ ] Modals trap focus correctly and release on close
- [ ] Escape closes modals and dropdowns
- [ ] `prefers-reduced-motion` media query present in CSS
- [ ] All animations disabled or reduced under prefers-reduced-motion

## Understandable
- [ ] `<html lang="">` with correct language code present on every page
- [ ] One and only one `<h1>` per page
- [ ] No skipped heading levels
- [ ] Headings describe content — not used for visual sizing
- [ ] Every form input has an associated `<label>`
- [ ] No placeholder used as only label
- [ ] Required fields indicated in text, not only color
- [ ] Error messages specific and associated via `aria-describedby`
- [ ] Errors use `role="alert"` for automatic announcement
- [ ] Focus moves to first invalid field on form submit
- [ ] Errors communicated through text, not only color

## Robust
- [ ] No duplicate `id` attributes on any page
- [ ] No invalid HTML nesting
- [ ] `<!DOCTYPE html>` present on every page
- [ ] No redundant ARIA on native elements
- [ ] All interactive states defined — hover, focus, active, disabled
- [ ] Disabled states use `disabled` attribute not only visual styling
- [ ] Loading states use `aria-busy`
- [ ] Dynamic content uses `aria-live` region with `aria-atomic="true"`
- [ ] aria-live regions cleared before updating content
- [ ] `requestAnimationFrame` used when updating aria-live regions
- [ ] `.sr-only` class defined in base.css
- [ ] `aria-current="page"` on active navigation link
- [ ] Icon-only buttons have `aria-label`