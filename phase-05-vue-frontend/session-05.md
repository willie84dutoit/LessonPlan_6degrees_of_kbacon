# Phase 5 — Session 5: Chain Bar Component
**Estimated time: 45 minutes**

---

## Today's Objective

Build `ChainBar.vue` — a horizontal strip across the top of the game that
shows the current chain path, e.g.:

```
Kevin Bacon  →  Footloose  →  Tom Cruise  →  A Few Good Men  →  Jack Nicholson
```

Actors are displayed in one colour; movies in another.

---

## Part 1: `ChainBar.vue`

Create `src/components/ChainBar.vue`:

```vue
<script setup>
import { useGameStore } from '../stores/game.js'

const store = useGameStore()

function isActor(item) {
  return item.id?.startsWith('nm')
}
</script>

<template>
  <div class="chain-bar" v-if="store.chain.length > 0">
    <div class="chain-inner">
      <template v-for="(item, index) in store.chain" :key="item.id">
        <!-- Separator arrow (not before first item) -->
        <span v-if="index > 0" class="arrow">›</span>

        <!-- Chip -->
        <span
          class="chip"
          :class="isActor(item) ? 'chip-actor' : 'chip-movie'"
          :title="item.name ?? item.title"
        >
          {{ item.name ?? item.title }}
        </span>
      </template>
    </div>

    <div class="degrees-display">
      {{ store.degrees }}°
    </div>
  </div>
</template>

<style scoped>
.chain-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 0.5rem;
  padding: 0.5rem 1.5rem;
  background: #171923;
  border-bottom: 1px solid #2d3748;
  overflow-x: auto;
  min-height: 48px;
}
.chain-inner {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 0.25rem;
}
.arrow {
  color: #4a5568;
  font-size: 1.4rem;
  line-height: 1;
}
.chip {
  padding: 0.2rem 0.6rem;
  border-radius: 9999px;
  font-size: 0.8rem;
  white-space: nowrap;
  max-width: 160px;
  overflow: hidden;
  text-overflow: ellipsis;
  font-weight: 600;
}
.chip-actor {
  background: #2b6cb0;
  color: #bee3f8;
}
.chip-movie {
  background: #276749;
  color: #c6f6d5;
}
.degrees-display {
  font-size: 1.6rem;
  font-weight: 800;
  color: #f6ad55;
  flex-shrink: 0;
}
</style>
```

---

## Part 2: Add ChainBar to App.vue

Import and place `ChainBar` between the target banner and the content grids:

```vue
<script setup>
import { onMounted } from 'vue'
import { useGameStore } from './stores/game.js'
import MovieGrid from './components/MovieGrid.vue'
import CastGrid from './components/CastGrid.vue'
import ChainBar from './components/ChainBar.vue'

const store = useGameStore()
onMounted(() => store.startNewGame())
</script>

<template>
  <div class="app-container">
    <header class="app-header">
      <h1>6°<span class="of">of</span>Bacon</h1>
    </header>

    <div v-if="!store.startActor" class="loading-screen">Loading game…</div>

    <template v-else-if="store.startActor">
      <!-- Target Banner -->
      <div class="target-banner">
        <span>Connect <strong>{{ store.startActor.name }}</strong></span>
        <span class="arrow-text">→</span>
        <span>to <strong>{{ store.targetActor?.name }}</strong></span>
      </div>

      <!-- Chain Bar -->
      <ChainBar />

      <!-- Error / Loading feedback -->
      <div v-if="store.isLoading" class="loading-bar">Loading…</div>
      <div v-if="store.error" class="error-msg">{{ store.error }}</div>

      <!-- Content grids -->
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

## Part 3: Animate the Chain Entry

Add a CSS animation so each new chip slides in from the right.

In `ChainBar.vue` `<style scoped>`, add:

```css
@keyframes slide-in {
  from { opacity: 0; transform: translateX(12px); }
  to   { opacity: 1; transform: translateX(0); }
}
.chip {
  /* ... existing styles ... */
  animation: slide-in 0.2s ease-out;
}
```

Because Vue uses the item's `:key` (the `id`), each chip is a new DOM element
when added, so the animation fires exactly once per item.

---

## Part 4: Manual Test

Play the game to 3–4 degrees. The chain bar should look like:

```
[Kevin Bacon] › [Footloose] › [Tom Cruise] › [A Few Good Men]   2°
```

Verify:
- Blue chips = actors
- Green chips = movies
- The `°` counter increments by 1 for each actor added after the start

---

## Concepts Practiced

- **`v-for` with `template` wrapper** — separates the arrow from the chip without extra DOM elements
- **`item.name ?? item.title`** — single expression handles both actor and movie objects
- **CSS animation on `:key` change** — Vue's virtual DOM triggers the animation reliably
- **`overflow-x: auto`** — long chains scroll horizontally without breaking layout

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] ChainBar appears at the top with blue actor chips and green movie chips
- [ ] The degree counter (`2°`) shows the correct number
- [ ] Each new chip animates in from the right
- [ ] On a narrow screen the chain scrolls horizontally without breaking layout

---

## Up Next

Session 6: Target detection and the Submit button.
