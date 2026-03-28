# Interactive Patterns — Full Reference

## Modal Focus Management
```javascript
// ✅ Correct modal focus management
function openModal(triggerElement) {
  const modal = document.querySelector('[role="dialog"]');
  const focusable = modal.querySelectorAll(
    'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
  );
  const firstFocusable = focusable[0];
  const lastFocusable = focusable[focusable.length - 1];

  modal._trigger = triggerElement;
  firstFocusable.focus();

  modal.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') {
      closeModal(modal);
      return;
    }
    if (e.key !== 'Tab') return;

    if (e.shiftKey && document.activeElement === firstFocusable) {
      lastFocusable.focus();
      e.preventDefault();
    } else if (!e.shiftKey && document.activeElement === lastFocusable) {
      firstFocusable.focus();
      e.preventDefault();
    }
  });
}

function closeModal(modal) {
  modal.hidden = true;
  if (modal._trigger) modal._trigger.focus();
}
```

## Form Error Handling
```javascript
// ✅ Focus moves to first error on submit
form.addEventListener('submit', (e) => {
  const firstError = form.querySelector('[aria-invalid="true"]');
  if (firstError) {
    e.preventDefault();
    firstError.focus();
  }
});

// ✅ Accessible error display
function showFieldError(inputId, message) {
  const input = document.getElementById(inputId);
  const errorEl = document.getElementById(`${inputId}-error`);

  input.setAttribute('aria-invalid', 'true');
  errorEl.textContent = message;
  errorEl.removeAttribute('hidden');
}

function clearFieldError(inputId) {
  const input = document.getElementById(inputId);
  const errorEl = document.getElementById(`${inputId}-error`);

  input.setAttribute('aria-invalid', 'false');
  errorEl.textContent = '';
  errorEl.setAttribute('hidden', '');
}
```

## Dynamic Content Announcements — Full Example
```javascript
// ✅ Clear aria-live region before updating
function announceToScreenReader(message, urgency = 'polite') {
  const announcer = document.getElementById(`${urgency}-announcer`);
  announcer.textContent = '';
  requestAnimationFrame(() => {
    announcer.textContent = message;
  });
}

// Usage
announceToScreenReader('Response received. Check the chat.', 'polite');
announceToScreenReader('Connection error. Please try again.', 'assertive');
```

## Complex Image with figcaption
```html

  
  
    Chart showing 963% ROI in first year versus 41% for manual alternatives,
    with payback period of 1.2 months.
  

```

## Non-semantic Element as Button
```html


  Click me

```

## Interactive Component States — JS Communication
```javascript
// ✅ States communicated to assistive technology
sendButton.setAttribute('aria-busy', 'true');
sendButton.setAttribute('disabled', '');
sendButton.textContent = 'Sending...';

// On completion
sendButton.removeAttribute('aria-busy');
sendButton.removeAttribute('disabled');
sendButton.textContent = 'Send';
```