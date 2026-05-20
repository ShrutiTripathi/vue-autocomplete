# Vue.js Autocomplete Search Component

A fully functional autocomplete/typeahead search component built with **Vue 3 Composition API** and `<script setup>` syntax.

## Features

- **Live search** — results update as you type
- **Debounced API calls** — waits 300ms after user stops typing before firing
- **Race condition handling** — stale responses from slow requests are discarded
- **Keyboard navigation** — ArrowUp, ArrowDown, Enter, Escape
- **Loading indicator** — shows while request is in flight
- **No results message** — shown when API returns empty array
- **Click to select** — fills input and closes dropdown
- **onUnmounted cleanup** — pending timers cancelled when component unmounts

## Concepts Demonstrated

| Concept | Usage |
|---|---|
| `ref` | Reactive variables for query, results, loading state |
| `computed` | Auto-calculated total results count |
| `watch` | Triggers debounced API call on every keystroke |
| `onUnmounted` | Cleans up pending debounce timer |
| `v-model` | Two-way binding on search input |
| `v-for` | Renders results list |
| `v-if` / `v-show` | Conditional rendering of dropdown and messages |
| `@click` / `@keydown` | Event handling for mouse and keyboard |

## Tech Stack

- Vue 3 with Composition API
- Vite
- JavaScript (ES6+)

## Getting Started

```bash
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

## How Race Condition Handling Works

Every new request increments a `currentRequestId` counter. When the request fires, it stores its own ID in `thisRequestId`. When the response comes back, it checks if `thisRequestId === currentRequestId`. If a newer request fired in the meantime, the IDs won't match and the stale response is discarded.

```js
currentRequestId++
const thisRequestId = currentRequestId

const data = await fetchResults(newValue)

if (thisRequestId === currentRequestId) {
  results.value = data  // only update if still the latest request
}
```
