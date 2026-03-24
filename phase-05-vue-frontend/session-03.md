# Phase 5 — Session 3: Cast Grid Component
**Estimated time: 1 hour**

---

## Today's Objective

Build `CastGrid.vue` and wire it into the app. Clicking a movie now loads and
displays the cast, completing the actor → movie → cast → actor loop.

---

## Part 1: `CastGrid.vue`

Create `src/components/CastGrid.vue`:

```vue
<script setup>
import { useGameStore } from '../stores/game.js'

const store = useGameStore()

const props = defineProps({
  cast: {
    type: Array,
    required: true,
  },
  movieTitle: {
    type: String,
    default: '',
  },
})

function isInChain(id) {
  return store.chainIDs.includes(id)
}

function isKevinBacon(id) {
  return id === 'nm0000102'
}
</script>

<template>
  <section class="cast-section">
    <h2 class="section-title">
      {{ props.movieTitle ? `Cast of ${props.movieTitle}` : 'Cast' }}
      <span class="count">({{ props.cast.length }})</span>
    </h2>

    <p v-if="props.cast.length === 0" class="empty-state">
      No cast found.
    </p>

    <div v-else class="cast-grid">
      <button
        v-for="actor in props.cast"
        :key="actor.id"
        class="actor-card"
        :class="{
          'in-chain': isInChain(actor.id),
          'is-target': actor.id === store.targetActor?.id,
          'is-kevin': isKevinBacon(actor.id),
        }"
        :disabled="store.isLoading || isInChain(actor.id)"
        @click="!isInChain(actor.id) && store.selectActor(actor)"
      >
        <span class="actor-name">{{ actor.name }}</span>
        <span class="bacon-badge" v-if="actor.bacon_number >= 0">
          Bacon #{{ actor.bacon_number }}
        </span>
        <span class="target-badge" v-if="actor.id === store.targetActor?.id">
          TARGET
        </span>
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
.count { font-size: 0.85rem; font-weight: 400; margin-left: 0.5rem; }

.cast-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
  gap: 0.75rem;
}
.actor-card {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
  padding: 0.75rem 1rem;
  background: #1a202c;
  border: 1px solid #2d3748;
  border-radius: 8px;
  cursor: pointer;
  text-align: left;
  color: #e2e8f0;
  transition: background 0.15s, border-color 0.15s;
}
.actor-card:hover:not(:disabled) {
  background: #2d3748;
  border-color: #68d391;
}
.actor-card.is-target {
  border-color: #f6ad55 !important;
  background: #2d2008;
}
.actor-card.is-target:hover:not(:disabled) {
  background: #3d3010;
}
.actor-card.in-chain {
  opacity: 0.4;
  cursor: default;
  background: #171923;
}
.actor-card.is-kevin {
  border-color: #63b3ed;
}
.actor-name { font-weight: 600; font-size: 0.95rem; }
.bacon-badge {
  font-size: 0.7rem;
  padding: 0.1rem 0.4rem;
  border-radius: 999px;
  background: #2b6cb0;
  color: white;
  align-self: flex-start;
}
.target-badge {
  font-size: 0.7rem;
  padding: 0.1rem 0.4rem;
  border-radius: 999px;
  background: #c05621;
  color: white;
  align-self: flex-start;
}
</style>
```

---

## Part 2: Wire Both Grids into App.vue

Update the `<main>` section of `App.vue` to switch between the two grids:

```vue
<script setup>
import { onMounted } from 'vue'
import { useGameStore } from './stores/game.js'
import MovieGrid from './components/MovieGrid.vue'
import CastGrid from './components/CastGrid.vue'

const store = useGameStore()
onMounted(() => store.startNewGame())
</script>

<template>
  <!-- ... header stays the same ... -->

  <main v-else-if="store.startActor" class="game-layout">
    <div class="target-banner">
      <span>Connect <strong>{{ store.startActor.name }}</strong></span>
      <span class="arrow">→</span>
      <span>to <strong>{{ store.targetActor?.name }}</strong></span>
    </div>

    <div v-if="store.isLoading" class="loading-bar">Loading...</div>
    <div v-if="store.error" class="error-msg">{{ store.error }}</div>

    <!-- Switch between movies and cast views -->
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
```

---

## Part 3: Test the Full Loop

1. App starts → Kevin Bacon's movies appear
2. Click any movie → the cast for that movie appears
3. Find the TARGET actor in the cast (highlighted gold) — if not visible, click another actor to continue

You should now be able to navigate through the graph.

---

## Part 4: Back Navigation (Optional Enhancement)

After clicking an actor, add a breadcrumb to let the player go back:

```vue
<!-- In App.vue, above the grids: -->
<div v-if="store.currentView === 'cast'" class="back-nav">
  <button @click="store.loadActorMovies(store.currentActor)">
    ← Back to {{ store.currentActor?.name }}'s movies
  </button>
</div>
```

Note: `loadActorMovies` needs to be exposed from the store (add it to the return).

---

## Concepts Practiced

- **`v-if` switching between views** — one mount/unmount per view change
- **Target actor highlighting** — comparing actor ID to `store.targetActor.id`
- **Bacon number badge** — only shown when `bacon_number >= 0`
- **Multi-class binding** — `:class="{ 'in-chain': ..., 'is-target': ..., 'is-kevin': ... }"`

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] Clicking a movie switches the view to a cast grid
- [ ] The target actor appears with a gold border and a "TARGET" badge
- [ ] Actors already in the chain are greyed out
- [ ] Clicking an actor in the cast loads their movies (cycling back to movies view)

---

## Up Next

Session 4: Actor selection — clicking an actor correctly updates the chain.
