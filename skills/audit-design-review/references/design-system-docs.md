# Design System Documentation — Full Reference

## DESIGN.md Structure Requirements

### Section 1 — Visual Theme and Atmosphere

Description of mood, density, and aesthetic philosophy. Must use specific language — not generic descriptors like "modern and clean."

- Atmosphere description uses adjectives that could not describe any other product
- Density approach stated: airy, balanced, or dense
- Tonal direction stated: serious, approachable, technical, warm, etc.

### Section 2 — Color Palette and Roles

Each color documented with three elements:
`Descriptive Name (#hexcode) — functional role`
Example: `Slate Midnight (#1a2332) — primary background surface`

- Every color used on the site is documented
- Each entry has name, hex, and role
- Names are descriptive — not "dark blue" or "accent color"
- Roles explain what the color does, not just where it appears

### Section 3 — Typography Rules

Font families, weight usage, and letter-spacing per hierarchy level:

- Display/heading font: weight and tracking for headlines
- Body font: weight and size for paragraph text
- Label treatment: UI labels and metadata
- Number/data treatment: monospace or tabular figures if used

### Section 4 — Component Styling

Surface treatment for main component types:

- Buttons: shape, color assignment, behavior
- Cards/containers: corner roundness, background, shadow depth
- Inputs/forms: stroke style, background treatment
- Navigation: background, active state, hover state

### Section 5 — Layout Principles

- Base spacing unit
- Primary grid or layout structure
- Section spacing approach
- Maximum content width or container width

## Screen Generation Best Practices

When using design system documentation to generate new screens:

**Before generating:**
- Read the full documentation — don't rely on memory
- Identify which section type the new screen belongs to
- Note specific components that will appear

**Writing effective prompts:**
- Lead with atmosphere: reference mood words before describing functionality
- Specify colors by name: "Slate Midnight" not "the dark color"
- Reference component patterns explicitly
- State what must remain consistent: typography, spacing, depth strategy
- State what can vary: layout arrangement, section order, content emphasis

**Common failures to avoid:**
- Describing only content without referencing the visual system
- Using generic descriptors ("make it look like the rest") without specifics
- Omitting the color palette — may introduce colors that break the system
- Not specifying border radius — component shapes may become inconsistent

**After generating:**
- Run swap test: does generated output match existing screens?
- Run token test: do colors and treatments match documented palette?
- Check all component states are present
- Evaluate new patterns: add to documentation or reject

**When to update documentation:**
- Component used across 2+ pages → document
- New recurring pattern established → document
- Previous decision intentionally revised → update
- One-off variation or experiment → do not document