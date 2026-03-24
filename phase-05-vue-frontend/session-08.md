# Phase 5 — Session 8: Loading and Error States
**Estimated time: 45 minutes**

---

## Today's Objective

Replace the inline `isLoading` text with a polished global loading overlay
and add inline error messages with a Retry button so the player can recover
from network failures without refreshing the page.

---

## Part 1: `LoadingOverlay.vue`

Create `src/components/LoadingOverlay.vue`:

```vue
<script setup>
import { useGameStore } from '../stores/game.js'

const store = useGameStore()
</script>

<template>
  <Transition name="fade">
    <div v-if="store.isLoading" class="loading-overlay" aria-live="polite" aria-label="Loading">
      <div class="spinner"></div>
      <p class="loading-text">Loading…</p>
    </div>
  </Transition>
</template>

<style scoped>
.loading-overlay {
  position: fixed;
  inset: 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.55);
  z-index: 500;
  gap: 1rem;
}
.spinner {
  width: 48px;
  height: 48px;
  border: 5px solid #2d3748;
  border-top-color: #63b3ed;
  border-radius: 50%;
  animation: spin 0.7s linear infinite;
}
@keyframes spin {
  to { transform: rotate(360deg); }
}
.loading-text {
  color: #a0aec0;
  font-size: 1rem;
}

.fade-enter-active, .fade-leave-active { transition: opacity 0.2s; }
.fade-enter-from, .fade-leave-to { opacity: 0; }
</style>
```

---

## Part 2: `ErrorMessage.vue`

Create `src/components/ErrorMessage.vue`:

```vue
<script setup>
defineProps({
  message: {
    type: String,
    required: true,
  },
})

const emit = defineEmits(['retry'])
</script>

<template>
  <div class="error-box" role="alert">
    <span class="error-icon">⚠</span>
    <span class="error-text">{{ message }}</span>
    <button class="retry-btn" @click="emit('retry')">Retry</button>
  </div>
</template>

<style scoped>
.error-box {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem 1.25rem;
  background: #2d1515;
  border: 1px solid #c53030;
  border-radius: 8px;
  margin: 0.75rem 1.5rem;
  color: #fc8181;
}
.error-icon { font-size: 1.2rem; flex-shrink: 0; }
.error-text { flex: 1; font-size: 0.9rem; }
.retry-btn {
  padding: 0.3rem 0.8rem;
  background: #c53030;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.85rem;
  font-weight: 600;
  flex-shrink: 0;
}
.retry-btn:hover { background: #9b2c2c; }
</style>
```

---

## Part 3: Wire Into App.vue

Update `App.vue` to use both components:

```vue
<script setup>
import { onMounted } from 'vue'
import { useGameStore } from './stores/game.js'
import MovieGrid from './components/MovieGrid.vue'
import CastGrid from './components/CastGrid.vue'
import ChainBar from './components/ChainBar.vue'
import TargetBanner from './components/TargetBanner.vue'
import ResultModal from './components/ResultModal.vue'
import LoadingOverlay from './components/LoadingOverlay.vue'
import ErrorMessage from './components/ErrorMessage.vue'

const store = useGameStore()
onMounted(() => store.startNewGame())

function retryCurrentLoad() {
  if (store.currentView === 'movies' && store.currentActor) {
    store.loadActorMovies(store.currentActor)
  } else if (store.currentView === 'cast' && store.currentMovie) {
    store.selectMovie(store.currentMovie)
  } else {
    store.startNewGame()
  }
}
</script>

<template>
  <div class="app-container">
    <!-- Global overlays -->
    <LoadingOverlay />
    <ResultModal />

    <header class="app-header">
      <h1>6°<span class="of"> of </span>Bacon</h1>
    </header>

    <div v-if="!store.startActor && !store.isLoading && !store.error" class="loading-screen">
      Waiting for game…
    </div>

    <!-- Error on initial load -->
    <ErrorMessage
      v-if="store.error && !store.startActor"
      :message="store.error"
      @retry="store.startNewGame()"
    />

    <template v-if="store.startActor">
      <TargetBanner />
      <ChainBar />

      <!-- Error during gameplay -->
      <ErrorMessage
        v-if="store.error && !store.isLoading"
        :message="store.error"
        @retry="retryCurrentLoad()"
      />

      <main class="game-main">
        <MovieGrid
          v-if="store.currentView === 'movies'"
          :movies="store.contentItems"
          :actorName="store.currentActor?.name"
        />
        <CastGrid
          v-if="store.currentView === 'cast'"
          :cast="store.contentItems"
          :movieTitle="store.currentMovie?.title"
        />
      </main>
    </template>
  </div>
</template>
```

---

## Part 4: Simulate Errors in DevTools

1. Open DevTools → Network tab → click "Offline" (or throttle to "No internet").
2. Start a new game — you should see the error box with a Retry button.
3. Click Retry (while still offline) — error stays.
4. Re-enable network, click Retry — game starts successfully.

---

## Part 5: Clear Error on Next Successful Fetch

Verify the store clears `this.error = null` at the top of every action that
makes an API call (`startNewGame`, `loadActorMovies`, `selectMovie`,
`submitChain`). If any is missing, add `this.error = null` as the first line
after `this.isLoading = true`.

---

## Concepts Practiced

- **Fixed overlay overlay vs inline error** — overlay for blocking loads, inline box for recoverable errors
- **`aria-live="polite"`** — accessible loading announcements
- **`role="alert"`** — accessible error announce (screen readers read it immediately)
- **Retry strategy without page refresh** — re-calling the same store action

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] A spinner overlay appears during every API call
- [ ] An inline error box with Retry appears on network failure
- [ ] Clicking Retry re-attempts the failed request
- [ ] Errors clear automatically after a successful retry
- [ ] The spinner disappears the moment `isLoading` goes `false`

---

## Up Next

Session 9: Polish — hover animations, mobile layout, final CSS tidying.
