# Quick Reference Checklist — Code Consistency Audit

## CSS
- [ ] No hardcoded hex colors outside `variables.css`
- [ ] No hardcoded font families outside `variables.css`
- [ ] No hardcoded spacing values that match the scale
- [ ] No hardcoded transition durations
- [ ] All files respect their designated responsibility
- [ ] No duplicate selectors across files
- [ ] BEM naming used consistently throughout
- [ ] Property order consistent in all rules
- [ ] No `!important` declarations
- [ ] No ID selectors used for styling
- [ ] Specificity stays flat — max 2-3 levels

## JavaScript
- [ ] Constants in `UPPER_SNAKE_CASE`
- [ ] Variables and functions in `camelCase`
- [ ] All functions named with a verb
- [ ] Boolean variables in question form (`is`, `has`, `can`)
- [ ] No single-letter variables outside loop counters
- [ ] No functions longer than 20 lines without strong justification
- [ ] Max 2 levels of nesting — guard clauses used for edge cases
- [ ] No magic numbers or strings — all in named constants
- [ ] All `fetch` calls wrapped in `try/catch` with meaningful error handling
- [ ] No `console.log` in production code
- [ ] No dead functions or unused variables
- [ ] No repeated DOM queries — cached in variables
- [ ] Constants and DOM references at top of file
- [ ] Event listeners grouped at bottom of file

## HTML
- [ ] Same component uses same HTML structure across all pages
- [ ] Heading hierarchy consistent across pages
- [ ] No inline `style` attributes
- [ ] No `<style>` blocks inside HTML files
- [ ] Indentation consistent throughout
- [ ] Same `<head>` structure across all pages
- [ ] Navbar HTML identical across all pages
- [ ] Footer HTML identical across all pages

## Comments
- [ ] No comments that explain what the code does
- [ ] No commented-out code blocks
- [ ] No `TODO` comments without context
- [ ] Comments that exist explain why, not what