# Phase 4 — Session 7: Pinia Global State
**Estimated time: 1 hour**

---

## Today's Objective

Learn Pinia, Vue's official state management library. Use it to share the active
game state across components without threading props through every level.

---

## Why Pinia?

With only props and emits, sharing data between sibling components requires
"prop drilling" — passing data up to a common parent, then back down to the sibling.
As the component tree grows, this becomes unmanageable.

Pinia provides a **store** — a reactive global object any component can read from
or write to directly:

```
Before Pinia (prop drilling):
App.vue (owns game state)
├── GameView.vue   (receives all props, handles all emits)
│   ├── ChainBar.vue  (needs chain)
│   └── FilmGrid.vue  (needs current actor)

After Pinia (direct store access):
App.vue
├── GameView.vue
│   ├── ChainBar.vue   → reads gameStore.chain directly
│   └── FilmGrid.vue   → reads gameStore.currentActor directly
```

---

## Part 1: Install Pinia

```bash
npm install pinia
```

Update `src/main.js`:

```js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import App from './App.vue'

const app = createApp(App)
app.use(createPinia())  // register Pinia with the app
app.mount('#app')
```

---

## Part 2: Define a Store

Create `src/stores/game.js`:

```js
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'
import { api } from '../services/api.js'

// defineStore('storeName', setupFunction)
export const useGameStore = defineStore('game', () => {
  // ─── State (reactive refs) ────────────────────────────────────────────────
  const startActor = ref(null)
  const targetActor = ref(null)
  const chain = ref([]) // alternating actor/movie objects
  const isLoading = ref(false)
  const error = ref('')

  // ─── Getters (computed values) ────────────────────────────────────────────
  const degrees = computed(() => {
    // Every two elements = one degree
    const movieCount = chain.value.filter((_, i) => i % 2 === 1).length
    return movieCount
  })

  const chainIDs = computed(() => {
    return chain.value.map(node => node.id)
  })

  const isGameActive = computed(() => {
    return startActor.value !== null && targetActor.value !== null
  })

  // ─── Actions (functions that modify state) ────────────────────────────────
  async function startNewGame() {
    isLoading.value = true
    error.value = ''
    chain.value = []

    try {
      const data = await api.startGame()
      startActor.value = data.start_actor
      targetActor.value = data.target_actor
      // The chain always starts with Kevin Bacon
      chain.value = [data.start_actor]
    } catch (err) {
      error.value = err.message
    } finally {
      isLoading.value = false
    }
  }

  function addMovieToChain(movie) {
    chain.value.push(movie)
  }

  function addActorToChain(actor) {
    chain.value.push(actor)
  }

  function resetGame() {
    startActor.value = null
    targetActor.value = null
    chain.value = []
    error.value = ''
  }

  return {
    // State (expose as readonly in ideal apps, but refs for simplicity here)
    startActor,
    targetActor,
    chain,
    isLoading,
    error,
    // Getters
    degrees,
    chainIDs,
    isGameActive,
    // Actions
    startNewGame,
    addMovieToChain,
    addActorToChain,
    resetGame,
  }
})
```

---

## Part 3: Use the Store in a Component

```vue
<script setup>
import { useGameStore } from '../stores/game.js'

// useGameStore() returns the store instance
// All components calling useGameStore() get the SAME instance
const gameStore = useGameStore()
</script>

<template>
  <div>
    <button @click="gameStore.startNewGame" :disabled="gameStore.isLoading">
      New Game
    </button>

    <div v-if="gameStore.isLoading">Starting game...</div>
    <div v-if="gameStore.error" class="error">{{ gameStore.error }}</div>

    <div v-if="gameStore.isGameActive">
      <p>Connect Kevin Bacon to: <strong>{{ gameStore.targetActor.name }}</strong></p>
      <p>Current chain: {{ gameStore.degrees }} degree(s)</p>
      <p>Chain: {{ gameStore.chain.map(n => n.name).join(' → ') }}</p>
    </div>
  </div>
</template>
```

---

## Part 4: Multiple Components Sharing the Same Store

Create two components that both use the game store:

**`ChainDisplay.vue`**
```vue
<script setup>
import { useGameStore } from '../stores/game.js'
const store = useGameStore()
</script>

<template>
  <div v-if="store.chain.length > 0" class="chain">
    <strong>Current chain:</strong>
    {{ store.chain.map(n => n.name).join(' → ') }}
    ({{ store.degrees }} degree(s))
  </div>
</template>
```

**`GameControls.vue`**
```vue
<script setup>
import { useGameStore } from '../stores/game.js'
const store = useGameStore()
</script>

<template>
  <button @click="store.startNewGame">New Game</button>
  <button @click="store.resetGame">Reset</button>
</template>
```

Place both in `App.vue`. When `GameControls` starts a new game,
`ChainDisplay` updates automatically — no props or emits required.

---

## Concepts Learned

- **`defineStore('name', setup)`** — create a Pinia store with composable syntax
- **Store = state + getters + actions** — the same idea as Vuex but simpler
- **`useGameStore()`** — get the same store instance from any component
- **Reactivity is preserved** — the store's refs behave exactly like component refs
- **No prop drilling** — any component can read or write global state directly

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `npm install pinia` succeeds and `createPinia()` is added to `main.js`
- [ ] `startNewGame()` action calls the API and stores start/target actors
- [ ] `ChainDisplay` and `GameControls` work together — start game from one, see update in the other
- [ ] `degrees` computed correctly counts 0 for a fresh game start
- [ ] You can explain what a Pinia action is vs a getter

---

## Up Next

Session 8: Vue Router — add navigation so the app has multiple pages.
