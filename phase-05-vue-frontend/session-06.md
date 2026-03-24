# Phase 5 — Session 6: Target Detection + Submit Button
**Estimated time: 45 minutes**

---

## Today's Objective

Detect when the target actor has been reached and reveal a Submit button. This
session connects the game state to the win condition.

---

## Part 1: Verify the `isTargetReached` Getter

Open `src/stores/game.js` and confirm this getter exists:

```js
isTargetReached: (state) =>
  state.chain.length > 0 &&
  state.chain[state.chain.length - 1]?.id === state.targetActor?.id,
```

The last item in `chain` is always the most-recently-added actor (because
`selectActor` runs after `selectMovie`). If that actor's ID matches the
target's ID, the game is winnable.

---

## Part 2: `TargetBanner.vue`

Create `src/components/TargetBanner.vue`:

```vue
<script setup>
import { useGameStore } from '../stores/game.js'

const store = useGameStore()
</script>

<template>
  <div class="target-banner-wrap">
    <div class="target-info">
      <span class="label">Find a path to:</span>
      <span class="target-name">{{ store.targetActor?.name }}</span>
      <span v-if="store.targetActor?.bacon_number >= 0" class="bacon-num">
        Bacon&nbsp;#{{ store.targetActor.bacon_number }}
      </span>
    </div>

    <!-- Submit button — only when target has been reached -->
    <Transition name="pop-in">
      <button
        v-if="store.isTargetReached"
        class="submit-btn"
        :disabled="store.isLoading"
        @click="store.submitChain()"
      >
        Submit Chain 🎉
      </button>
    </Transition>
  </div>
</template>

<style scoped>
.target-banner-wrap {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.75rem 1.5rem;
  background: #1a202c;
  border-bottom: 1px solid #2d3748;
}
.target-info {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}
.label { color: #718096; font-size: 0.85rem; }
.target-name {
  font-weight: 700;
  font-size: 1.05rem;
  color: #f6ad55;
}
.bacon-num {
  font-size: 0.7rem;
  background: #c05621;
  color: white;
  padding: 0.15rem 0.5rem;
  border-radius: 9999px;
}

/* Submit button */
.submit-btn {
  padding: 0.55rem 1.4rem;
  background: #38a169;
  color: white;
  font-size: 1rem;
  font-weight: 700;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background 0.15s;
}
.submit-btn:hover:not(:disabled) { background: #2f855a; }
.submit-btn:disabled { opacity: 0.5; cursor: not-allowed; }

/* Pop-in animation for the button */
.pop-in-enter-active { animation: pop 0.25s ease-out; }
.pop-in-leave-active { animation: pop 0.15s ease-in reverse; }
@keyframes pop {
  from { opacity: 0; transform: scale(0.75); }
  to   { opacity: 1; transform: scale(1); }
}
</style>
```

---

## Part 3: Replace the Old Target Banner in App.vue

Replace the simple target banner with the new component:

```vue
<script setup>
import { onMounted } from 'vue'
import { useGameStore } from './stores/game.js'
import MovieGrid from './components/MovieGrid.vue'
import CastGrid from './components/CastGrid.vue'
import ChainBar from './components/ChainBar.vue'
import TargetBanner from './components/TargetBanner.vue'

const store = useGameStore()
onMounted(() => store.startNewGame())
</script>

<template>
  <div class="app-container">
    <header class="app-header">
      <h1>6°<span class="of"> of </span>Bacon</h1>
    </header>

    <div v-if="!store.startActor" class="loading-screen">Loading game…</div>

    <template v-else>
      <TargetBanner />
      <ChainBar />

      <div v-if="store.isLoading" class="loading-bar">Loading…</div>
      <div v-if="store.error" class="error-msg">{{ store.error }}</div>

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

## Part 4: Highlight the Target in CastGrid

`CastGrid.vue` already compares `actor.id === store.targetActor?.id` to add
the `is-target` CSS class (from session 3). Verify that a gold border appears
when the target actor is visible in the cast list.

---

## Part 5: Manual Test

1. Start the game.
2. Navigate through the graph until you reach the target actor.
3. Click the target actor — the Submit button should **pop in** with an animation.
4. Verify the Submit button is absent at all other times.
5. Click Submit — nothing visible happens yet (the modal is next session), but
   check DevTools Network to confirm a `POST /api/game/complete` request fires.

---

## Concepts Practiced

- **`<Transition>` component** — Vue's built-in transition wrapper for `v-if` elements
- **`isTargetReached` computed getter** — reactive comparison against chain tail
- **Animation naming** — `name="pop-in"` maps to `.pop-in-enter-active` CSS classes
- **Component decomposition** — target banner is its own component, not inline in App.vue

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] The target actor's name and Bacon number are shown in the banner
- [ ] Submit button is hidden while the target has not been reached
- [ ] Submit button pops in with animation when target actor is selected
- [ ] Clicking Submit fires a POST to `/api/game/complete` (inspect Network tab)

---

## Up Next

Session 7: Result modal — show success or failure after Submit.
