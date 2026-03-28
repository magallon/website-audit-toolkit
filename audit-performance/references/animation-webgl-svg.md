# Animation Runtime, WebGL/Canvas & Inline SVG — Full Reference

## CSS Animations
```css
/* ❌ Triggers layout — expensive */
.card {
  transition: all 0.3s ease;
}
.card:hover {
  margin-top: -4px;
  width: 105%;
}

/* ✅ GPU-accelerated — cheap */
.card {
  transition: transform var(--transition-normal),
              opacity var(--transition-normal);
}
.card:hover {
  transform: translateY(-4px);
}
```

## will-change Management

`will-change` creates a new compositor layer and consumes GPU memory. Declaring it permanently in CSS wastes resources on elements that may never animate.
```css
/* ❌ Permanent will-change — wastes GPU memory */
.animated-element {
  will-change: transform;
}

/* ✅ Applied only when needed */
.animated-element.is-animating {
  will-change: transform;
}
```
```javascript
// ✅ JS-managed will-change
element.addEventListener('mouseenter', () => {
  element.style.willChange = 'transform';
});
element.addEventListener('transitionend', () => {
  element.style.willChange = 'auto';
});
```

## backdrop-filter Performance

`backdrop-filter: blur()` is GPU-intensive. Each instance creates a stacking context and requires the browser to sample and blur all pixels behind the element every frame.
```css
/* ❌ backdrop-filter on large animated element */
.hero-overlay {
  width: 100%;
  height: 100vh;
  backdrop-filter: blur(20px);
  animation: fadeIn 1s ease;
}

/* ✅ Static backdrop-filter on small element with fallback */
.nav-dropdown {
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
}

@supports not (backdrop-filter: blur(12px)) {
  .nav-dropdown {
    background: rgba(10, 10, 10, 0.98);
  }
}
```

## WebGL Context
```javascript
// ❌ WebGL runs forever, even when off-screen
function animate() {
  requestAnimationFrame(animate);
  gl.drawArrays(gl.TRIANGLE_STRIP, 0, 4);
}
animate();

// ✅ Pauses when not visible
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    isVisible = entry.isIntersecting;
    if (isVisible && !animationId) animate();
    if (!isVisible && animationId) {
      cancelAnimationFrame(animationId);
      animationId = null;
    }
  });
});
observer.observe(canvasContainer);
```

**Additional WebGL checks:**
- WebGL context created with `{ alpha: true, antialias: false }` on mobile — `antialias: true` doubles GPU work
- Shader complexity — flag fragment shaders with > 3 nested loops
- `webglcontextlost` event handled gracefully

## Canvas Resolution
```javascript
// ❌ No DPR handling — blurry on retina, or too heavy
canvas.width = container.offsetWidth;
canvas.height = container.offsetHeight;

// ✅ Capped DPR — sharp without excessive GPU load
const dpr = Math.min(window.devicePixelRatio || 1, 2);
canvas.width = container.offsetWidth * dpr;
canvas.height = container.offsetHeight * dpr;
canvas.style.width = container.offsetWidth + 'px';
canvas.style.height = container.offsetHeight + 'px';
gl.viewport(0, 0, canvas.width, canvas.height);
```

## Canvas 2D

- `getContext('2d')` calls are not repeated — context is cached
- Complex paths use `Path2D` objects instead of rebuilding every frame
- `clearRect` uses exact canvas dimensions, not oversized values
- Offscreen canvas used for static elements that don't change every frame

## Inline SVG Size and Complexity

Only inline SVGs that require CSS animation, JS interaction, or dynamic styling. SVGs used as static illustrations should be external `<img>`, not inline.

**SVG optimization checks:**
- SVGs are optimized (no editor metadata, no empty groups, no unused `<defs>`)
- Precision reduced to 1–2 decimal places for path data
- No duplicate gradient/filter definitions across SVGs — use shared `<defs>`
- `viewBox` attribute present (case-sensitive — not `viewbox`)

## SVG Animations
```html
<!-- ❌ SVG animation runs forever regardless of visibility -->
<svg>
  <animate attributeName="opacity" dur="2s" repeatCount="indefinite" />
</svg>

<!-- ✅ CSS animation that respects reduced motion -->
<svg class="animated-svg">
  <path class="svg-animated-path" />
</svg>
```
```css
@media (prefers-reduced-motion: reduce) {
  .animated-svg * { animation: none !important; }
  .animated-svg animate,
  .animated-svg animateTransform,
  .animated-svg animateMotion { display: none; }
}
```

- SMIL animations paused when off-screen
- No `<animate>` elements with `repeatCount="indefinite"` on off-screen SVGs
- Flag SVGs with > 10 simultaneous animation elements — Medium severity

## prefers-reduced-motion — Full Implementation
```css
/* ✅ Complete reduced motion handling */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }

  .reveal, .reveal-scale {
    opacity: 1;
    transform: none;
    visibility: visible;
  }

  .card:hover {
    transform: none;
  }
}
```
```javascript
// ✅ JS respects motion preference
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)');

if (!prefersReducedMotion.matches) {
  startAnimation();
}

prefersReducedMotion.addEventListener('change', (e) => {
  if (e.matches) stopAnimation();
  else startAnimation();
});
```