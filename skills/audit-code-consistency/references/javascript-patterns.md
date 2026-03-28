# JavaScript Patterns — Full Reference

## Function Size and Responsibility — Before/After

### ❌ God function — validates, sends, updates DOM, handles error
```javascript
async function handleSubmit() {
  const input = document.getElementById('chat-input');
  const message = input.value.trim();
  if (!message || message.length === 0) {
    document.getElementById('error').style.display = 'block';
    return;
  }
  input.value = '';
  document.getElementById('typing').style.display = 'flex';
  document.getElementById('send-btn').disabled = true;
  try {
    const response = await fetch(WEBHOOK_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ question: message })
    });
    const data = await response.json();
    document.getElementById('typing').style.display = 'none';
    const bubble = document.createElement('div');
    bubble.className = 'chat__bubble chat__bubble--response';
    bubble.textContent = data.answer;
    document.getElementById('chat-container').appendChild(bubble);
  } catch (error) {
    document.getElementById('error-message').textContent = 'Error al conectar';
  }
}
```

### ✅ Single responsibility — each function does one thing
```javascript
function getMessageInput() {
  return document.getElementById('chat-input').value.trim();
}

function clearInput() {
  document.getElementById('chat-input').value = '';
}

function setLoadingState(isLoading) {
  document.getElementById('typing').style.display = isLoading ? 'flex' : 'none';
  document.getElementById('send-btn').disabled = isLoading;
}

function appendResponseBubble(text) {
  const bubble = document.createElement('div');
  bubble.className = 'chat__bubble chat__bubble--response';
  bubble.textContent = text;
  document.getElementById('chat-container').appendChild(bubble);
}

async function fetchAnswer(question) {
  const response = await fetch(WEBHOOK_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ question })
  });
  if (!response.ok) throw new Error(`HTTP ${response.status}`);
  return response.json();
}

async function handleSubmit() {
  const message = getMessageInput();
  if (!message) return;

  clearInput();
  setLoadingState(true);

  try {
    const data = await fetchAnswer(message);
    appendResponseBubble(data.answer);
  } catch (error) {
    showError('Error al conectar con el servidor');
  } finally {
    setLoadingState(false);
  }
}
```

## Constants Over Magic Values — Full Example
```javascript
/* ❌ Magic values scattered through the code */
setTimeout(() => { }, 200);
document.querySelector('.chat__bubble--typing');
fetch('https://n8n.example.com/webhook/abc123');
if (message.length > 500) { }

/* ✅ Named constants — intent is clear, changes happen in one place */
const TYPING_ANIMATION_DELAY_MS = 200;
const TYPING_INDICATOR_SELECTOR = '.chat__bubble--typing';
const WEBHOOK_URL = 'https://n8n.example.com/webhook/abc123';
const MAX_MESSAGE_LENGTH = 500;
```

## Error Handling — Full Example
```javascript
/* ❌ Silent failure */
async function fetchData(url) {
  try {
    const response = await fetch(url);
    return response.json();
  } catch (error) {
    console.log(error);
  }
}

/* ✅ Meaningful error handling */
async function fetchData(url) {
  try {
    const response = await fetch(url);
    if (!response.ok) throw new Error(`HTTP ${response.status}`);
    return await response.json();
  } catch (error) {
    console.error('Fetch failed:', error);
    showErrorState('No se pudo conectar. Intenta de nuevo.');
    throw error;
  }
}
```

## DOM Query Caching
```javascript
/* ❌ Repeated DOM queries */
document.getElementById('chat-container').style.display = 'block';
document.getElementById('chat-container').scrollTop =
  document.getElementById('chat-container').scrollHeight;
document.getElementById('chat-container').classList.add('active');

/* ✅ Cached reference */
const chatContainer = document.getElementById('chat-container');
chatContainer.style.display = 'block';
chatContainer.scrollTop = chatContainer.scrollHeight;
chatContainer.classList.add('active');
```

## Dead Code — What to Remove
```javascript
/* ❌ All of this should be removed */

// Old version — keeping just in case
// function oldSendMessage(msg) {
//   $.ajax({ url: webhookUrl, data: msg });
// }

function unusedHelper(data) { // Never called
  return data.map(item => item.value);
}

const DEBUG_MODE = true; // Never referenced

console.log('Chat initialized'); // Development log
```