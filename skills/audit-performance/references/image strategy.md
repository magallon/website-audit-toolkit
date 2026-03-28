# Image Strategy — Full Reference

## Format Hierarchy

Every image must use the most efficient format available with proper fallbacks.
Recommended strategy: AVIF → WebP → JPEG/PNG
```html
<!-- ✅ Full format hierarchy with fallback -->
<picture>
  <source
    srcset="assets/images/hero-800.avif 800w,
            assets/images/hero-1200.avif 1200w,
            assets/images/hero-1600.avif 1600w"
    sizes="100vw"
    type="image/avif">
  <source
    srcset="assets/images/hero-800.webp 800w,
            assets/images/hero-1200.webp 1200w,
            assets/images/hero-1600.webp 1600w"
    sizes="100vw"
    type="image/webp">
  <img
    src="assets/images/hero-1200.jpg"
    alt="Hero description"
    width="1600"
    height="900"
    loading="eager"
    fetchpriority="high">
</picture>
```

| Format | Quality | File Size | Browser Support | Use Case |
|--------|---------|-----------|-----------------|----------|
| AVIF | Excellent | Smallest | ~90% | First choice with fallback |
| WebP | Excellent | Small | ~97% | Second choice |
| JPEG | Good | Medium | 100% | Fallback for photos |
| PNG | Lossless | Large | 100% | Fallback for logos/transparency |
| SVG | Vector | Tiny | 100% | Icons, logos, illustrations |

## Width Descriptors vs Density Descriptors
```html
<!-- ❌ Density descriptors — browser ignores viewport size -->
<img
  src="image.jpg"
  srcset="image.jpg 1x, image@2x.jpg 2x"
  alt="Image">

<!-- ✅ Width descriptors — browser considers viewport + DPR -->
<img
  src="assets/images/card-600.jpg"
  srcset="assets/images/card-300.jpg 300w,
         assets/images/card-600.jpg 600w,
         assets/images/card-900.jpg 900w"
  sizes="(max-width: 768px) 100vw,
        (max-width: 1024px) 50vw,
        33vw"
  alt="Card description"
  width="900"
  height="600"
  loading="lazy">
```

**Exception:** density descriptors (`1x`, `2x`) are acceptable for fixed-size images like logos or icons with known display dimensions.

## The sizes Attribute

`sizes` tells the browser how wide the image will be displayed before it downloads it — enabling optimal image selection. Without `sizes`, the browser assumes `100vw` and downloads oversized images.

**Verify sizes matches actual layout:**
```html
<!-- Full-width image -->
sizes="100vw"

<!-- Content-width image with max constraint -->
sizes="(max-width: 768px) 100vw, 800px"

<!-- 2-column grid -->
sizes="(max-width: 768px) 100vw, 50vw"

<!-- 3-column grid -->
sizes="(max-width: 768px) 100vw,
       (max-width: 1024px) 50vw,
       33vw"

<!-- Fixed sidebar element -->
sizes="300px"
```

Flag every `<img>` with `srcset` but without `sizes`. Flag every `sizes` value that does not match the actual rendered width at each breakpoint.

## Dimensions and Aspect Ratio
```html
<!-- ❌ Missing dimensions — causes CLS layout shift -->
<img src="assets/images/photo.webp" alt="Photo" loading="lazy">

<!-- ✅ Explicit dimensions — browser reserves space before load -->
<img
  src="assets/images/photo.webp"
  alt="Photo"
  width="800"
  height="600"
  loading="lazy">
```
```css
/* ❌ Image distorts when container dimensions differ */
.card__image {
  width: 100%;
  height: 200px;
}

/* ✅ object-fit preserves aspect ratio */
.card__image {
  width: 100%;
  height: 200px;
  object-fit: cover;
}
```

| Value | Behavior | Use Case |
|-------|----------|----------|
| `cover` | Fills container, crops edges | Card images, hero backgrounds |
| `contain` | Fits inside, preserves all content | Logos, product photos |
| `fill` | Stretches to fill | Avoid unless required |
| `scale-down` | Smaller of contain or original size | Mixed content sizes |

## Art Direction

When the image crop must change between mobile and desktop — not just the size — use `<picture>` with media queries:
```html
<picture>
  <source
    media="(max-width: 640px)"
    srcset="assets/images/hero-portrait-400.webp 400w,
            assets/images/hero-portrait-800.webp 800w"
    sizes="100vw">
  <source
    media="(min-width: 641px)"
    srcset="assets/images/hero-landscape-800.webp 800w,
            assets/images/hero-landscape-1200.webp 1200w,
            assets/images/hero-landscape-1600.webp 1600w"
    sizes="100vw">
  <img
    src="assets/images/hero-landscape-1200.jpg"
    alt="Hero description"
    width="1600"
    height="900"
    loading="eager"
    fetchpriority="high">
</picture>
```