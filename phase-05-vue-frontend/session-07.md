# Phase 5 — Session 7: Chain Submission + Result Modal
**Estimated time: 1 hour**

---

## Today's Objective

Complete the `submitChain` store action and build `ResultModal.vue` to show
the outcome after a chain is submitted. The player should see a success
message (with their degree count) or a clear failure explanation.

---

## Part 1: Complete `submitChain` in the Store

In `src/stores/game.js`, make sure `submitChain` looks like this:

```js
async submitChain() {
  this.isLoading = true
  this.error = null

  try {
    const chainIds = this.chain.map((item) => item.id)
    const data = await api.completeGame(chainIds)
    // data = { valid: true, degrees: 3 }
    //       or { valid: false, reason: "..." }
    this.result = data
    this.isComplete = true
  } catch (err) {
    this.error = err.message
  } finally {
    this.isLoading = false
  }
},
```

And the `api.completeGame` function in `src/services/api.js`:

```js
export async function completeGame(chain) {
  const res = await fetch(`${BASE_URL}/api/game/complete`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ chain }),
  })
  if (!res.ok) throw new Error(`HTTP ${res.status}`)
  return res.json()
}
```

---

## Part 2: `ResultModal.vue`

Create `src/components/ResultModal.vue`:

```vue
<script setup>
import { useGameStore } from '../stores/game.js'

const store = useGameStore()
</script>

<template>
  <Transition name="fade">
    <div v-if="store.isComplete" class="modal-backdrop" @click.self="store.resetGame()">
      <div class="modal" role="dialog" aria-modal="true">

        <!-- SUCCESS -->
        <template v-if="store.result?.valid">
          <div class="result-icon">🎉</div>
          <h2 class="result-title success">You did it!</h2>
          <p class="result-sub">
            Connected in
            <strong>{{ store.result.degrees }} degree{{ store.result.degrees !== 1 ? 's' : '' }}</strong>
            of separation.
          </p>

          <!-- Chain replay -->
          <ol class="chain-replay">
            <li
              v-for="item in store.chain"
              :key="item.id"
              :class="item.id.startsWith('nm') ? 'item-actor' : 'item-movie'"
            >
              {{ item.name ?? item.title }}
            </li>
          </ol>
        </template>

        <!-- FAILURE -->
        <template v-else-if="store.result && !store.result.valid">
          <div class="result-icon">❌</div>
          <h2 class="result-title failure">Invalid Chain</h2>
          <p class="result-sub">{{ store.result.reason ?? 'Your chain did not connect.' }}</p>
        </template>

        <!-- Buttons -->
        <div class="modal-actions">
          <button class="btn-primary" @click="store.resetGame()">Play Again</button>
          <button class="btn-secondary" @click="store.isComplete = false">Review Chain</button>
        </div>
      </div>
    </div>
  </Transition>
</template>

<style scoped>
.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.75);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}
.modal {
  background: #1a202c;
  border: 1px solid #2d3748;
  border-radius: 16px;
  padding: 2rem;
  max-width: 480px;
  width: 90%;
  text-align: center;
  box-shadow: 0 25px 60px rgba(0,0,0,0.5);
}
.result-icon { font-size: 3rem; margin-bottom: 0.5rem; }
.result-title {
  font-size: 1.8rem;
  font-weight: 800;
  margin-bottom: 0.5rem;
}
.result-title.success { color: #68d391; }
.result-title.failure { color: #fc8181; }
.result-sub { color: #a0aec0; margin-bottom: 1.5rem; font-size: 1.05rem; }

.chain-replay {
  list-style: none;
  padding: 0;
  margin: 0 0 1.5rem;
  text-align: left;
  max-height: 200px;
  overflow-y: auto;
}
.chain-replay li {
  padding: 0.3rem 0.75rem;
  border-radius: 6px;
  margin-bottom: 0.25rem;
  font-size: 0.9rem;
}
.chain-replay li.item-actor {
  background: #2b6cb0;
  color: #bee3f8;
}
.chain-replay li.item-movie {
  background: #276749;
  color: #c6f6d5;
}

.modal-actions {
  display: flex;
  gap: 0.75rem;
  justify-content: center;
}
.btn-primary {
  padding: 0.55rem 1.4rem;
  background: #38a169;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
}
.btn-primary:hover { background: #2f855a; }
.btn-secondary {
  padding: 0.55rem 1.4rem;
  background: transparent;
  color: #a0aec0;
  border: 1px solid #4a5568;
  border-radius: 8px;
  font-size: 1rem;
  cursor: pointer;
}
.btn-secondary:hover { background: #2d3748; color: #e2e8f0; }

/* Fade transition */
.fade-enter-active, .fade-leave-active { transition: opacity 0.25s ease; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>
```

---

## Part 3: Add ResultModal to App.vue

Import and drop it into `App.vue` — it renders itself via `store.isComplete`:

```vue
import ResultModal from './components/ResultModal.vue'

<!-- Inside the template, anywhere in <template v-else> block: -->
<ResultModal />
```

Because `ResultModal` is conditionally visible via its own internal `v-if`,
you only need to import it and place it once; it self-manages visibility.

---

## Part 4: Complete `resetGame` Action

Verify `resetGame` in the store resets all state cleanly:

```js
async resetGame() {
  this.chain = []
  this.isComplete = false
  this.result = null
  this.error = null
  this.currentView = 'movies'
  this.currentActor = null
  this.currentMovie = null
  this.contentItems = []
  await this.startNewGame()
},
```

---

## Part 5: Manual Test

1. Play to completion and submit.
2. **Success path:** A green "You did it!" modal appears with the chain as an
   ordered list. Clicking "Play Again" starts a new game.
3. **Failure path:** If you somehow build an invalid chain (or test with a
   hardcoded bad chain), a red "Invalid Chain" modal appears with the reason.
4. Clicking "Review Chain" closes the modal but keeps the game state so the
   player can inspect their path.
5. Clicking the backdrop (outside the modal) also dismisses it.

---

## Concepts Practiced

- **`@click.self`** — fires only when the element itself is clicked, not its children
- **`role="dialog"` + `aria-modal="true"`** — accessibility attributes for modals
- **`store.isComplete = false`** — Pinia allows direct state mutation (no `$patch` needed in Composition API stores)
- **`Transition name="fade"`** — reusable fade in/out for modal

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] Submitting a valid chain shows a green success modal with degree count
- [ ] The chain is replayed as a colour-coded ordered list in the modal
- [ ] Submitting an invalid chain shows a red failure modal with the reason string
- [ ] "Play Again" starts a fresh game with new random actors
- [ ] "Review Chain" closes the modal and keeps the board visible

---

## Up Next

Session 8: Loading and error states — global spinner and inline error retry.
