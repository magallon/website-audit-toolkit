# Browser Differences — Full Reference

## Form Element Reset
```css
input, textarea, select, button {
  -webkit-appearance: none;
  appearance: none;
}
```

## Flex Children Height in Safari
```css
/* ❌ May not work in Safari */
.flex-child { height: 100%; }

/* ✅ Works in Safari */
.flex-parent { display: flex; }
.flex-child { flex: 1; }
```

## overflow: hidden + border-radius in Safari
```css
/* ❌ Children may overflow rounded corners */
.card {
  border-radius: 1rem;
  overflow: hidden;
}

/* ✅ Force stacking context */
.card {
  border-radius: 1rem;
  overflow: hidden;
  isolation: isolate;
}
```

## Scroll Snap
```css
.carousel {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  -webkit-overflow-scrolling: touch;
}

.carousel__item {
  scroll-snap-align: start;
  flex-shrink: 0;
}
```

## Modal Background Scroll — iOS Safari
```javascript
// overflow: hidden on body does NOT prevent scroll in iOS Safari

function openModal() {
  const scrollY = window.scrollY;
  document.body.style.position = 'fixed';
  document.body.style.top = `-${scrollY}px`;
  document.body.style.width = '100%';
}

function closeModal() {
  const scrollY = document.body.style.top;
  document.body.style.position = '';
  document.body.style.top = '';
  document.body.style.width = '';
  window.scrollTo(0, parseInt(scrollY || '0') * -1);
}
```

## position: fixed Inside Transformed Elements
```css
/* Fixed positioning breaks inside elements with CSS transforms */

/* ❌ Fixed child not actually fixed if ancestor has transform */
.parent { transform: translateY(0); }
.child { position: fixed; }

/* ✅ Remove transform from ancestors of fixed elements */
```

## navigator.clipboard with Fallback
```javascript
async function copyToClipboard(text) {
  if (navigator.clipboard && window.isSecureContext) {
    try {
      await navigator.clipboard.writeText(text);
      return true;
    } catch (err) {
      console.error('Clipboard API failed:', err);
    }
  }

  // Fallback for older browsers
  const textarea = document.createElement('textarea');
  textarea.value = text;
  textarea.style.position = 'absolute';
  textarea.style.left = '-9999px';
  document.body.appendChild(textarea);
  textarea.select();

  try {
    document.execCommand('copy');
    return true;
  } catch (err) {
    return false;
  } finally {
    document.body.removeChild(textarea);
  }
}
```

## localStorage Availability Check
```javascript
function isLocalStorageAvailable() {
  try {
    const test = '__test__';
    localStorage.setItem(test, test);
    localStorage.removeItem(test);
    return true;
  } catch (e) {
    return false;
  }
}
```

## Smooth Scroll Feature Detection
```javascript
function scrollToElement(element) {
  if ('scrollBehavior' in document.documentElement.style) {
    element.scrollIntoView({ behavior: 'smooth', block: 'start' });
  } else {
    element.scrollIntoView();
  }
}
```

## IntersectionObserver with Fallback
```javascript
if ('IntersectionObserver' in window) {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible');
      }
    });
  }, { threshold: 0.1 });

  document.querySelectorAll('[data-animate]').forEach(el => {
    observer.observe(el);
  });
} else {
  document.querySelectorAll('[data-animate]').forEach(el => {
    el.classList.add('is-visible');
  });
}
```

## dialog Element Feature Detection
```javascript
const modal = document.getElementById('modal');

if (typeof modal.showModal === 'function') {
  modal.showModal();
} else {
  modal.setAttribute('open', '');
  modal.setAttribute('role', 'dialog');
  modal.setAttribute('aria-modal', 'true');
}
```

## Passive Event Listener Detection
```javascript
let supportsPassive = false;
try {
  const opts = Object.defineProperty({}, 'passive', {
    get: () => { supportsPassive = true; }
  });
  window.addEventListener('testPassive', null, opts);
  window.removeEventListener('testPassive', null, opts);
} catch (e) {}

element.addEventListener(
  'touchstart',
  handler,
  supportsPassive ? { passive: true } : false
);
```

## Individual Transform Properties
```css
/* ❌ May fail in Safari 14.0 */
.element { translate: 0 -10px; }

/* ✅ Always use transform shorthand */
.element { transform: translateY(-10px); }
```