# Phase 4 — Session 6: Fetching Data from the API
**Estimated time: 1 hour**

---

## Today's Objective

Call the Go backend from Vue using the native `fetch` API inside `async/await`
functions. Handle loading, success, and error states in the UI.

---

## Prerequisites

The Go backend from Phase 3 must be running:
```bash
cd backend && go run .
```

---

## Part 1: The Three States of a Data Fetch

Every API call has three states. Your UI must handle all of them:

1. **Loading** — the request is in flight; show a spinner or skeleton
2. **Success** — data arrived; show the content
3. **Error** — something went wrong; show an error message

```vue
<script setup>
import { ref } from 'vue'

const actors = ref([])
const isLoading = ref(false)
const errorMessage = ref('')

async function searchActors(query) {
  isLoading.value = true
  errorMessage.value = ''

  try {
    const response = await fetch(
      `http://localhost:8080/api/actor/${query}/movies`
    )

    if (!response.ok) {
      // API returned 4xx or 5xx
      const body = await response.json()
      throw new Error(body.error || `HTTP ${response.status}`)
    }

    const data = await response.json()
    actors.value = data.movies
  } catch (err) {
    errorMessage.value = err.message
  } finally {
    isLoading.value = false // always runs, even if there was an error
  }
}
</script>

<template>
  <div v-if="isLoading" class="loading">Loading...</div>
  <div v-else-if="errorMessage" class="error">{{ errorMessage }}</div>
  <div v-else>
    <div v-for="movie in actors" :key="movie.id">
      {{ movie.title }} ({{ movie.year }})
    </div>
  </div>
</template>
```

---

## Part 2: Create an API Service Module

Don't scatter `fetch` calls throughout your components. Put them in one place:

Create `src/services/api.js`:

```js
const BASE_URL = 'http://localhost:8080'

async function request(path) {
  const response = await fetch(`${BASE_URL}${path}`)
  if (!response.ok) {
    const body = await response.json().catch(() => ({}))
    throw new Error(body.error || `HTTP ${response.status}`)
  }
  return response.json()
}

export const api = {
  // Start a new game: returns { start_actor, target_actor }
  startGame() {
    return request('/api/game/start')
  },

  // Get actor's filmography: returns { actor, movies }
  getActorMovies(actorId) {
    return request(`/api/actor/${actorId}/movies`)
  },

  // Get movie's cast: returns { movie, cast }
  getMovieCast(movieId) {
    return request(`/api/movie/${movieId}/cast`)
  },

  // Submit a chain: returns { valid, degrees, message }
  completeGame(chain) {
    return fetch(`${BASE_URL}/api/game/complete`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ chain }),
    }).then(res => {
      if (!res.ok) throw new Error(`HTTP ${res.status}`)
      return res.json()
    })
  },
}
```

---

## Part 3: Use the API Service in a Component

```vue
<script setup>
import { ref } from 'vue'
import { api } from '../services/api.js'

const targetActor = ref(null)
const startActor = ref(null)
const isLoading = ref(false)
const error = ref('')

async function startNewGame() {
  isLoading.value = true
  error.value = ''
  try {
    const data = await api.startGame()
    startActor.value = data.start_actor
    targetActor.value = data.target_actor
  } catch (err) {
    error.value = err.message
  } finally {
    isLoading.value = false
  }
}
</script>

<template>
  <button @click="startNewGame" :disabled="isLoading">
    {{ isLoading ? 'Loading...' : 'Start New Game' }}
  </button>

  <div v-if="error" class="error">{{ error }}</div>

  <div v-if="targetActor">
    <p>Connect Kevin Bacon to: <strong>{{ targetActor.name }}</strong></p>
    <p>Their Bacon number is {{ targetActor.bacon_number }}</p>
  </div>
</template>
```

---

## Part 4: `onMounted` — Fetch on Component Load

To fetch data when a component first loads (not just on button click):

```vue
<script setup>
import { ref, onMounted } from 'vue'
import { api } from '../services/api.js'

const gameData = ref(null)

// onMounted runs after the component is inserted into the DOM
onMounted(async () => {
  gameData.value = await api.startGame()
})
</script>
```

---

## Part 5: Exercise — Actor Search Widget

Build `src/components/ActorSearch.vue` that:

1. Has a text input bound to a `query` ref
2. On Enter key (or button click), calls `api.getActorMovies(query)` 
   - **Note:** the endpoint takes an actor ID, not a name; for testing use `nm0000102`
3. Shows a loading indicator while the request is in flight
4. Shows the list of movies on success
5. Shows the error message from the API on failure

Test with `query = "nm0000102"` (Kevin Bacon's ID).
Then test with `query = "nm9999999"` to see the 404 error display.

---

## Concepts Learned

- **Three fetch states** — loading, success, error; all must be handled in the UI
- **`try/catch/finally`** — `finally` always runs; reset `isLoading` there
- **`response.ok`** — check this before parsing; fetch does NOT throw on 4xx/5xx
- **API service module** — centralise all API calls; no `fetch` in components
- **`onMounted`** — Vue lifecycle hook; runs after the component is in the DOM
- **`:disabled="isLoading"`** — prevent double-clicks while a request is in flight

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `src/services/api.js` exists with all four methods
- [ ] The search widget shows a loading state while the API call is in flight
- [ ] Searching for `nm0000102` shows Kevin Bacon's movies
- [ ] Searching for `nm9999999` shows the error message from the API
- [ ] `go run .` is still running — the call goes through to the real backend

---

## Up Next

Session 7: Pinia — global state management for data shared across components.
