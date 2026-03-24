# Phase 5 — Session 2: Movie Grid Component
**Estimated time: 1 hour**

---

## Today's Objective

Build `MovieGrid.vue` — the component that shows a clickable grid of movies.
When the player clicks a movie, the game store's `selectMovie()` action fires.

---

## Part 1: `MovieGrid.vue`

Create `src/components/MovieGrid.vue`:

```vue
<script setup>
import { useGameStore } from '../stores/game.js'

const store = useGameStore()

// Props: the list of movies to display + which actor we're viewing
const props = defineProps({
  movies: {
    type: Array,
    required: true,
  },
  actorName: {
    type: String,
    default: '',
  },
})
</script>

<template>
  <section class="movie-grid-section">
    <h2 class="section-title">
      {{ actorName ? `${actorName}'s Movies` : 'Movies' }}
      <span class="count">({{ props.movies.length }})</span>
    </h2>

    <p v-if="props.movies.length === 0" class="empty-state">
      No movies found for this actor.
    </p>

    <div v-else class="movie-grid">
      <button
        v-for="movie in props.movies"
        :key="movie.id"
        class="movie-card"
        @click="store.selectMovie(movie)"
        :disabled="store.isLoading"
      >
        <span class="movie-year">{{ movie.year }}</span>
        <span class="movie-title">{{ movie.title }}</span>
      </button>
    </div>
  </section>
</template>

<style scoped>
.section-title {
  font-size: 1.1rem;
  color: #a0aec0;
  margin-bottom: 1rem;
}
.count {
  font-size: 0.85rem;
  font-weight: 400;
  margin-left: 0.5rem;
}
.movie-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 0.75rem;
}
.movie-card {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
  padding: 0.75rem 1rem;
  background: #1a202c;
  border: 1px solid #2d3748;
  border-radius: 8px;
  cursor: pointer;
  text-align: left;
  color: #e2e8f0;
  transition: background 0.15s, border-color 0.15s;
}
.movie-card:hover:not(:disabled) {
  background: #2d3748;
  border-color: #63b3ed;
}
.movie-card:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
.movie-year {
  font-size: 0.75rem;
  color: #718096;
}
.movie-title {
  font-size: 0.95rem;
  font-weight: 600;
  line-height: 1.3;
}
</style>
```

---

## Part 2: Add `MovieGrid` to the App Layout

Update `src/App.vue` — replace the placeholder paragraph with the grid:

```vue
<script setup>
import { onMounted } from 'vue'
import { useGameStore } from './stores/game.js'
import MovieGrid from './components/MovieGrid.vue'

const store = useGameStore()
onMounted(() => store.startNewGame())
</script>

<template>
  <div id="app">
    <header class="app-header">
      <span class="brand">Six Degrees of Kevin Bacon</span>
      <button class="btn-new-game" @click="store.startNewGame" :disabled="store.isLoading">
        New Game
      </button>
    </header>

    <div v-if="store.isLoading && !store.startActor" class="full-loading">
      Starting game...
    </div>

    <main v-else-if="store.startActor" class="game-layout">
      <div class="target-banner">
        <span>Connect <strong>{{ store.startActor.name }}</strong></span>
        <span class="arrow">→</span>
        <span>to <strong>{{ store.targetActor?.name }}</strong></span>
      </div>

      <!-- Loading indicator during navigation -->
      <div v-if="store.isLoading" class="loading-bar">Loading...</div>
      <div v-if="store.error" class="error-msg">{{ store.error }}</div>

      <!-- Movie grid (when viewing an actor's movies) -->
      <MovieGrid
        v-if="store.currentView === 'movies'"
        :movies="store.contentItems"
        :actorName="store.currentActor?.name"
      />
    </main>
  </div>
</template>
```

---

## Part 3: Test the Interaction

1. Open `localhost:5173`
2. Kevin Bacon's movies should load automatically
3. Click any movie — check the browser console to confirm the store action fired
4. `store.currentView` should change to `'cast'` (even though we haven't built the cast component yet)

Open Vue DevTools (browser extension) if you have it — you can inspect the
Pinia store in real time and see exactly how the state changes.

---

## Part 4: Disable Already-Used Movies

Movies that are already in the chain should appear visually distinct:

```vue
<!-- In MovieGrid.vue template, update the button: -->
<button
  v-for="movie in props.movies"
  :key="movie.id"
  class="movie-card"
  :class="{ 'in-chain': isInChain(movie.id) }"
  @click="!isInChain(movie.id) && store.selectMovie(movie)"
  :disabled="store.isLoading || isInChain(movie.id)"
>
```

Add the helper to the script:
```vue
<script setup>
import { useGameStore } from '../stores/game.js'
const store = useGameStore()

const props = defineProps({ /* ... */ })

function isInChain(id) {
  return store.chainIDs.includes(id)
}
</script>
```

Add the style:
```css
.movie-card.in-chain {
  opacity: 0.4;
  border-color: #4a5568;
  cursor: default;
  background: #171923;
}
```

---

## Concepts Practiced

- **Grid layout with `auto-fill`** — responsive column count without media queries
- **`:disabled` on buttons** — prevent clicks during loading
- **Store action in component** — `store.selectMovie(movie)` directly in the template
- **In-chain detection** — computed logic to style visited nodes differently

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] Kevin Bacon's movies appear as a responsive grid of cards
- [ ] Clicking a movie logs the movie to the console (store action fires)
- [ ] Movies already in the chain appear greyed out and non-clickable
- [ ] Loading is disabled during async operations

---

## Up Next

Session 3: Cast grid — clicking a movie loads its cast and displays actor cards.
