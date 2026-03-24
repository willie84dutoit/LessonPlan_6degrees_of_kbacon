# Phase 4 — Session 5: computed and watch
**Estimated time: 1 hour**

---

## Today's Objective

Learn `computed` for derived reactive values and `watch` for reacting to
state changes with side effects. These are the two main tools for logic
that depends on other reactive state.

---

## Part 1: `computed` — Derived Reactive Values

A computed value is derived from other reactive data. It re-evaluates only when
its dependencies change, and caches the result between re-evaluations.

```vue
<script setup>
import { ref, computed } from 'vue'

const actors = ref([
  { id: 'nm0000102', name: 'Kevin Bacon',  baconNumber: 0 },
  { id: 'nm0000129', name: 'Tom Cruise',   baconNumber: 1 },
  { id: 'nm0001567', name: 'Chuck Norris', baconNumber: 2 },
  { id: 'nm0000243', name: 'Bob Ross',     baconNumber: -1 },
])

const searchQuery = ref('')

// This re-computes every time actors or searchQuery changes
const filteredActors = computed(() => {
  const q = searchQuery.value.toLowerCase()
  if (!q) return actors.value
  return actors.value.filter(a =>
    a.name.toLowerCase().includes(q)
  )
})

// Computed can be used directly in templates
const actorCount = computed(() => filteredActors.value.length)
</script>

<template>
  <input v-model="searchQuery" placeholder="Filter actors..." />
  <p>Showing {{ actorCount }} actor(s)</p>

  <div v-for="actor in filteredActors" :key="actor.id">
    {{ actor.name }}
  </div>
</template>
```

---

## Part 2: `computed` vs Method

```vue
<script setup>
import { ref, computed } from 'vue'

const count = ref(0)

// Computed: cached, re-evaluates only when count changes
const doubled = computed(() => count.value * 2)

// Method: runs every time the template re-renders
function doubledMethod() {
  return count.value * 2
}
</script>
```

Use `computed` when the value derives from reactive state and is used in the template.
Use methods for event handlers and operations with side effects.

---

## Part 3: `watch` — React to State Changes

`watch` runs a callback when a reactive source changes. Use it for side effects:
saving to local storage, calling an API when something changes, logging, etc.

```vue
<script setup>
import { ref, watch } from 'vue'

const selectedActorID = ref(null)
const actorDetails = ref(null)
const isLoading = ref(false)

// Watch selectedActorID — when it changes, fetch actor details
watch(selectedActorID, async (newID, oldID) => {
  if (newID === null) {
    actorDetails.value = null
    return
  }

  isLoading.value = true
  try {
    const response = await fetch(`http://localhost:8080/api/actor/${newID}/movies`)
    const data = await response.json()
    actorDetails.value = data
  } catch (e) {
    console.error('Failed to fetch actor:', e)
  } finally {
    isLoading.value = false
  }
})
</script>

<template>
  <p v-if="isLoading">Loading...</p>
  <pre v-if="actorDetails">{{ JSON.stringify(actorDetails, null, 2) }}</pre>
</template>
```

---

## Part 4: `watchEffect` — Automatic Dependency Tracking

`watchEffect` automatically tracks all reactive values accessed inside it:

```vue
<script setup>
import { ref, watchEffect } from 'vue'

const searchQuery = ref('')
const page = ref(1)

// Runs immediately, and re-runs whenever searchQuery or page changes
watchEffect(() => {
  console.log(`Searching for "${searchQuery.value}" on page ${page.value}`)
  // Any API call here would automatically re-run when either changes
})
</script>
```

| | `watch` | `watchEffect` |
|---|---------|----------------|
| Tracks dependencies | Explicitly (you declare what to watch) | Automatically (any ref accessed inside) |
| Runs immediately | No (only on change, unless `{ immediate: true }`) | Yes |
| Receives old value | Yes | No |

Use `watch` when you need the old value or want explicit control.
Use `watchEffect` for simple reactions where automatic tracking is convenient.

---

## Part 5: Exercise — Live Filter with Count

Update `App.vue` to have:

1. A `ref` array of 8 actors (mix of real names, some with bacon numbers, some without)
2. A `computed` `filteredActors` that filters by `searchQuery`
3. A `computed` `knownCount` that counts actors with `baconNumber >= 0`
4. A `watch` on `searchQuery` that logs `"Filtering for: X"` to the console when the query changes

Display in the template:
- The search input (bound via `v-model`)
- "Showing X of Y actors (Z with known Bacon numbers)"
- The filtered actor list

---

## Concepts Learned

- **`computed()`** — a cached, derived reactive value; re-evaluates only when dependencies change
- **`computed` vs method** — computed caches; method re-runs on every render
- **`watch(source, callback)`** — run a callback with old and new values when source changes
- **`watchEffect(callback)`** — auto-tracks all reactive reads inside the callback
- **Side effects in `watch`** — good use cases: API calls, local storage, logging

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `filteredActors` computed property correctly filters the list as you type
- [ ] Count display updates instantly without a button click
- [ ] `watch` on `searchQuery` logs to the console on every change
- [ ] You can explain in one sentence why `computed` is more efficient than a method
- [ ] You can explain when to use `watch` instead of `computed`

---

## Up Next

Session 6: Fetching data from the Go API — `fetch()`, `async/await`, and loading states.
