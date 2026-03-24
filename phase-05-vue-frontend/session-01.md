# Phase 5 — Session 1: Game Store + App Layout
**Estimated time: 1 hour**

---

## Today's Objective

Expand the Pinia game store to hold the full game state and build the app's
shell layout: header, start/target actor display, chain bar, and content area.

---

## Part 1: Expand the Game Store

Replace `src/stores/game.js` with the full game store:

```js
import { ref, computed } from 'vue'
import { defineStore } from 'pinia'
import { api } from '../services/api.js'

// The view state controls what grid is displayed in the content area
// 'movies' = showing an actor's movies
// 'cast'   = showing a movie's cast
export const useGameStore = defineStore('game', () => {
  // ─── Core game state ──────────────────────────────────────────────────────
  const startActor = ref(null)      // Always Kevin Bacon
  const targetActor = ref(null)     // Random target
  const chain = ref([])             // [{type:'actor'|'movie', id, name/title}]
  const isComplete = ref(false)
  const result = ref(null)          // { valid, degrees, message }

  // ─── Navigation / content state ───────────────────────────────────────────
  const currentView = ref('movies') // 'movies' | 'cast'
  const currentActor = ref(null)    // actor whose movies are showing
  const currentMovie = ref(null)    // movie whose cast is showing
  const contentItems = ref([])      // the list being displayed (movies or actors)

  // ─── Async state ─────────────────────────────────────────────────────────
  const isLoading = ref(false)
  const error = ref('')

  // ─── Getters ─────────────────────────────────────────────────────────────
  const degrees = computed(() =>
    chain.value.filter(n => n.type === 'movie').length
  )

  const chainIDs = computed(() =>
    chain.value.map(n => n.id)
  )

  const lastActorInChain = computed(() => {
    const actors = chain.value.filter(n => n.type === 'actor')
    return actors.length > 0 ? actors[actors.length - 1] : null
  })

  const isTargetReached = computed(() => {
    if (!targetActor.value || chain.value.length === 0) return false
    return lastActorInChain.value?.id === targetActor.value.id
  })

  // ─── Actions ─────────────────────────────────────────────────────────────
  async function startNewGame() {
    isLoading.value = true
    error.value = ''
    chain.value = []
    result.value = null
    isComplete.value = false

    try {
      const data = await api.startGame()
      startActor.value = data.start_actor
      targetActor.value = data.target_actor

      // Initialise chain with Kevin Bacon
      chain.value = [{ type: 'actor', id: data.start_actor.id, name: data.start_actor.name }]

      // Load Kevin Bacon's movies as the starting view
      await loadActorMovies(data.start_actor)
    } catch (err) {
      error.value = err.message
    } finally {
      isLoading.value = false
    }
  }

  async function loadActorMovies(actor) {
    isLoading.value = true
    error.value = ''
    try {
      const data = await api.getActorMovies(actor.id)
      currentActor.value = actor
      currentMovie.value = null
      currentView.value = 'movies'
      contentItems.value = data.movies
    } catch (err) {
      error.value = err.message
    } finally {
      isLoading.value = false
    }
  }

  async function selectMovie(movie) {
    // Add movie to chain if it's not already the last item
    const last = chain.value[chain.value.length - 1]
    if (!last || last.id !== movie.id) {
      chain.value.push({ type: 'movie', id: movie.id, title: movie.title, year: movie.year })
    }

    isLoading.value = true
    error.value = ''
    try {
      const data = await api.getMovieCast(movie.id)
      currentMovie.value = movie
      currentView.value = 'cast'
      contentItems.value = data.cast
    } catch (err) {
      error.value = err.message
    } finally {
      isLoading.value = false
    }
  }

  async function selectActor(actor) {
    // Add actor to chain
    chain.value.push({ type: 'actor', id: actor.id, name: actor.name })

    // Load their movies (next step in the chain)
    await loadActorMovies(actor)
  }

  async function submitChain() {
    isLoading.value = true
    error.value = ''
    try {
      result.value = await api.completeGame(chainIDs.value)
      isComplete.value = true
    } catch (err) {
      error.value = err.message
    } finally {
      isLoading.value = false
    }
  }

  function resetGame() {
    startActor.value = null
    targetActor.value = null
    chain.value = []
    result.value = null
    isComplete.value = false
    currentActor.value = null
    currentMovie.value = null
    contentItems.value = []
    error.value = ''
  }

  return {
    startActor, targetActor, chain, isComplete, result,
    currentView, currentActor, currentMovie, contentItems,
    isLoading, error,
    degrees, chainIDs, lastActorInChain, isTargetReached,
    startNewGame, selectMovie, selectActor, submitChain, resetGame,
  }
})
```

---

## Part 2: App Shell Layout

Replace `src/App.vue`:

```vue
<script setup>
import { onMounted } from 'vue'
import { useGameStore } from './stores/game.js'

const store = useGameStore()

// Auto-start a game when the app loads
onMounted(() => {
  store.startNewGame()
})
</script>

<template>
  <div id="app">
    <!-- Header -->
    <header class="app-header">
      <span class="brand">Six Degrees of Kevin Bacon</span>
      <button class="btn-new-game" @click="store.startNewGame" :disabled="store.isLoading">
        New Game
      </button>
    </header>

    <!-- Loading / Error states -->
    <div v-if="store.isLoading && !store.startActor" class="full-loading">
      Starting game...
    </div>
    <div v-else-if="store.error && !store.startActor" class="full-error">
      {{ store.error }}
    </div>

    <!-- Main game area -->
    <main v-else-if="store.startActor" class="game-layout">
      <!-- Target banner -->
      <div class="target-banner">
        <span>Connect <strong>{{ store.startActor.name }}</strong></span>
        <span class="arrow">→</span>
        <span>to <strong>{{ store.targetActor?.name }}</strong></span>
      </div>

      <!-- Chain + content will be added next sessions -->
      <p class="placeholder">Game content coming in Session 2</p>
    </main>
  </div>
</template>

<style>
* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: system-ui, sans-serif; background: #0f1117; color: #e2e8f0; }

.app-header {
  display: flex; align-items: center; justify-content: space-between;
  padding: 1rem 2rem; border-bottom: 1px solid #2d3748;
}
.brand { font-size: 1.2rem; font-weight: 700; color: #63b3ed; }
.btn-new-game {
  padding: 0.5rem 1rem; background: #2b6cb0; color: white;
  border: none; border-radius: 6px; cursor: pointer;
}
.btn-new-game:disabled { opacity: 0.5; cursor: not-allowed; }

.target-banner {
  display: flex; gap: 1rem; align-items: center;
  padding: 1rem 2rem; background: #1a202c; margin-bottom: 1rem;
}
.arrow { color: #63b3ed; font-size: 1.5rem; }

.game-layout { padding: 0 2rem; }
.full-loading, .full-error { padding: 2rem; text-align: center; }
.full-error { color: #fc8181; }
</style>
```

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] App auto-starts a game on load (Kevin Bacon + random target appear)
- [ ] "New Game" button works and loads a different target actor
- [ ] The game store's `startActor`, `targetActor`, and `chain` are populated after start
- [ ] No console errors (CORS is configured in the Go backend)

---

## Up Next

Session 2: Movie grid — clickable movie cards that load the cast when clicked.
