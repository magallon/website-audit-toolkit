# Code Standards

Implementation standards for Phase 6. Every file, class name, and code pattern must follow these conventions.

## Table of Contents
- [File Structure](#file-structure)
- [HTML Boilerplate](#html-boilerplate)
- [CSS Property Order](#css-property-order)
- [Class Naming — BEM](#class-naming--bem)
- [JavaScript Standards](#javascript-standards)
- [cPanel Cache — .htaccess](#cpanel-cache--htaccess)

---

## File Structure

```
project/
├── index.html
├── [pages].html
├── css/
│   ├── variables.css
│   ├── base.css
│   ├── components.css
│   ├── animations.css
│   └── [page].css
├── js/
│   └── [modules].js
└── assets/
    ├── images/
    ├── logos/
    └── fonts/
```

---

## HTML Boilerplate

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="[Page-specific description]">

  <!-- Open Graph -->
  <meta property="og:title" content="[Page Title]">
  <meta property="og:description" content="[Page description]">
  <meta property="og:image" content="[URL to share image]">
  <meta property="og:type" content="website">

  <!-- Favicon -->
  <link rel="icon" href="/favicon.ico" sizes="any">
  <link rel="icon" href="/favicon.svg" type="image/svg+xml">
  <link rel="apple-touch-icon" href="/apple-touch-icon.png">

  <!-- Fonts -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=...&display=swap" rel="stylesheet">

  <!-- Styles -->
  <link rel="stylesheet" href="css/variables.css">
  <link rel="stylesheet" href="css/base.css">
  <link rel="stylesheet" href="css/components.css">
  <link rel="stylesheet" href="css/animations.css">

  <title>[Page Title] — [Product Name]</title>
</head>
<body>

  <!-- Page content -->

  <script src="js/[module].js" defer></script>
</body>
</html>
```

---

## CSS Property Order

Always follow this order within every rule:

```css
.component {
  /* 1. Positioning */
  position: relative;
  z-index: 1;

  /* 2. Box model */
  display: flex;
  width: 100%;
  padding: var(--space-6);
  margin: 0;

  /* 3. Visual */
  background-color: var(--bg-surface);
  border: 1px solid var(--border-default);
  border-radius: var(--radius-md);

  /* 4. Typography */
  font-family: var(--font-body);
  font-size: 1rem;
  color: var(--text-primary);

  /* 5. Transitions */
  transition: border-color var(--transition-normal),
              box-shadow var(--transition-normal);
}
```

---

## Class Naming — BEM

```css
/* Block */
.card { }

/* Element */
.card__title { }
.card__description { }
.card__footer { }

/* Modifier */
.card--featured { }
.card--disabled { }
```

Rules:
- One block per component
- Elements use double underscore: `__`
- Modifiers use double hyphen: `--`
- Never nest BEM selectors deeper than one level: `.card__footer-link` not `.card__footer__link`
- State classes use `is-` prefix: `.is-active`, `.is-hidden`, `.is-loading`

---

## JavaScript Standards

```javascript
'use strict';

// Constants in UPPER_SNAKE_CASE
const MAX_RETRIES = 3;

// Async with proper error handling
async function fetchData(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return await response.json();
  } catch (error) {
    console.error('Fetch error:', error);
    handleFetchError(error);
  }
}
```

Rules:
- No `console.log` in production — only `console.error` for actual errors
- No unused variables or functions
- No duplicated functions across files
- `'use strict'` at the top of every file
- `async/await` over `.then()` chains
- Constants for magic numbers and strings
- Event listeners with named functions (not anonymous) for readability

---

## cPanel Cache — .htaccess

Place in project root for production deployment:

```apache
# Enable compression
<IfModule mod_deflate.c>
  AddOutputFilterByType DEFLATE text/html text/css application/javascript image/svg+xml
</IfModule>

# Cache static assets
<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType text/css "access plus 1 month"
  ExpiresByType application/javascript "access plus 1 month"
  ExpiresByType image/webp "access plus 1 year"
  ExpiresByType image/png "access plus 1 year"
  ExpiresByType image/jpeg "access plus 1 year"
  ExpiresByType image/svg+xml "access plus 1 year"
  ExpiresByType font/woff2 "access plus 1 year"
</IfModule>

# Force HTTPS
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteCond %{HTTPS} off
  RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</IfModule>
```
