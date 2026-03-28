# Responsive Patterns — Full Reference

## Mobile Navigation — Complete Pattern
```html

  ...



  Home
  Solutions

```
```css
.nav__toggle { display: flex; }

@media (min-width: 1024px) {
  .nav__toggle { display: none; }
  .nav__menu {
    display: flex;
    flex-direction: row;
  }
}
```
```javascript
const toggle = document.querySelector('.nav__toggle');
const menu = document.querySelector('.nav__menu');

toggle.addEventListener('click', () => {
  const isOpen = toggle.getAttribute('aria-expanded') === 'true';
  toggle.setAttribute('aria-expanded', !isOpen);
  menu.hidden = isOpen;
});
```

## Touch Target Size — Complete Patterns
```css
/* Minimum touch target */
.btn,
.nav__link,
.icon-button {
  min-height: 44px;
  min-width: 44px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

/* Spacing between interactive elements */
.nav__menu {
  gap: var(--space-2); /* Minimum 8px between targets */
}

/* Expand tap area without changing visual size */
.small-icon {
  position: relative;
  width: 24px;
  height: 24px;
}

.small-icon::after {
  content: '';
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 44px;
  height: 44px;
}
```

## Content Priority on Mobile
```css
.layout {
  display: flex;
  flex-direction: column;
}

.layout__main    { order: 1; }
.layout__sidebar { order: 2; }

@media (min-width: 1024px) {
  .layout {
    flex-direction: row;
  }
  .layout__sidebar { width: 320px; }
  .layout__main    { flex: 1; }
}
```

## Grid Named Areas — Explicit Layout per Breakpoint
```css
.page-layout {
  display: grid;
  grid-template-areas:
    "header"
    "main"
    "footer";
}

@media (min-width: 1024px) {
  .page-layout {
    grid-template-columns: 1fr 320px;
    grid-template-areas:
      "header  header"
      "main    sidebar"
      "footer  footer";
  }
}
```

## Background Images per Breakpoint
```css
.hero {
  background-image: url('assets/images/hero-mobile.webp');
  background-size: cover;
  background-position: center;
}

@media (min-width: 768px) {
  .hero { background-image: url('assets/images/hero-tablet.webp'); }
}

@media (min-width: 1024px) {
  .hero { background-image: url('assets/images/hero-desktop.webp'); }
}
```