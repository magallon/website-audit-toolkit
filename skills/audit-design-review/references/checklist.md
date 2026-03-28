# Pre-Launch Design Review Checklist

## Critical — Fix Before Launch
- [ ] All CSS color values are custom property references — no hardcoded hex
- [ ] One depth strategy committed to and applied consistently
- [ ] All interactive elements have all five required states
- [ ] Demo area has loading, empty, and error states
- [ ] Swap test passes: typeface and layout feel different from generic alternatives
- [ ] No generic font family as sole display choice

## High — Fix Before Launch
- [ ] Token naming evokes the product — token test passes
- [ ] Squint test passes on homepage and demo page
- [ ] Signature test passes: five specific elements identified
- [ ] Typography hierarchy has four distinct levels
- [ ] Spacing system consistent — no arbitrary values
- [ ] Border radius scale consistent across component types

## Medium — Fix Before Launch
- [ ] Design system documentation exists and covers all five sections
- [ ] Surface elevation applied correctly: nav, dropdowns, inputs, sidebars
- [ ] All anti-patterns checked and clear
- [ ] Contact form has success and error states

## Screen Generation — Before New Screens
- [ ] Documentation reviewed and current before generation
- [ ] New screens reviewed against swap and token tests after generation
- [ ] New patterns evaluated for addition to documentation

## Anti-Patterns to Detect

### Visual
- [ ] No border as first visual element perceived
- [ ] No dramatic surface elevation jumps
- [ ] No inconsistent spacing values
- [ ] No mixed depth strategies
- [ ] No decorative gradients without semantic meaning
- [ ] No multiple accent colors for interactive elements
- [ ] No different hues for different surfaces — lightness shifts only

### Typography
- [ ] No generic font as primary display choice
- [ ] No fewer than four hierarchy levels
- [ ] No size-only hierarchy — weight and tracking also vary
- [ ] No font pairing where both fonts feel identical

### Components
- [ ] No interactive element missing required states
- [ ] No data-dependent element missing loading/empty/error state
- [ ] No unstyled native select or date input where custom styling needed
- [ ] No purely decorative icons — each adds meaning
- [ ] No mixed icon sets

### Animation
- [ ] No spring/bounce easing in professional B2B context
- [ ] No dramatic entrance animations on every element
- [ ] No micro-interaction over 400ms duration
- [ ] Animations respect prefers-reduced-motion (see Audit 06)