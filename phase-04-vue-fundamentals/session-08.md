# Phase 4 — Session 8: Vue Router + Mini Project Completion
**Estimated time: 1.5 hours**

---

## Today's Objective

Add client-side routing with Vue Router, then finish the Actor Explorer mini-app
that proves you can use all Phase 4 concepts together.

---

## Part 1: Install Vue Router

```bash
npm install vue-router@4
```

---

## Part 2: Define Routes

Create `src/router/index.js`:

```js
import { createRouter, createWebHistory } from 'vue-router'
import HomeView from '../views/HomeView.vue'
import ActorView from '../views/ActorView.vue'

const routes = [
  {
    path: '/',
    name: 'home',
    component: HomeView,
  },
  {
    path: '/actor/:id',
    name: 'actor',
    component: ActorView,
    // Validate that the param looks like an IMDb ID
    beforeEnter: (to) => {
      const id = to.params.id
      if (!id.match(/^nm\d+$/)) {
        return { name: 'home' }
      }
    },
  },
  {
    // Catch-all redirect for unknown paths
    path: '/:pathMatch(.*)*',
    redirect: '/',
  },
]

export const router = createRouter({
  history: createWebHistory(),
  routes,
})
```

Update `src/main.js`:

```js
import { createApp } from 'vue'
import { createPinia } from 'pinia'
import { router } from './router/index.js'
import App from './App.vue'

const app = createApp(App)
app.use(createPinia())
app.use(router)
app.mount('#app')
```

---

## Part 3: `<RouterView>` and `<RouterLink>`

Update `src/App.vue` to render the active route:

```vue
<script setup>
import { RouterView, RouterLink } from 'vue-router'
</script>

<template>
  <header>
    <RouterLink to="/" class="logo">Six Degrees</RouterLink>
  </header>

  <!-- RouterView renders the component for the current route -->
  <main>
    <RouterView />
  </main>
</template>

<style>
header {
  padding: 1rem 2rem;
  border-bottom: 1px solid #2d3748;
  margin-bottom: 2rem;
}
.logo {
  color: #63b3ed;
  text-decoration: none;
  font-weight: 700;
  font-size: 1.2rem;
}
</style>
```

---

## Part 4: Create the Views

**`src/views/HomeView.vue`** — search page:

```vue
<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const actorID = ref('')

function goToActor() {
  if (actorID.value.trim()) {
    router.push({ name: 'actor', params: { id: actorID.value.trim() } })
  }
}
</script>

<template>
  <div>
    <h1>Actor Explorer</h1>
    <p>Enter an IMDb actor ID (e.g. nm0000102 for Kevin Bacon)</p>
    <div class="search-row">
      <input v-model="actorID" @keyup.enter="goToActor" placeholder="nm0000102" />
      <button @click="goToActor">View Actor</button>
    </div>
  </div>
</template>
```

**`src/views/ActorView.vue`** — actor's filmography:

```vue
<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { api } from '../services/api.js'

const route = useRoute()  // provides route params, query, etc.
const data = ref(null)
const isLoading = ref(false)
const error = ref('')

onMounted(async () => {
  isLoading.value = true
  try {
    // route.params.id is the :id from the URL
    data.value = await api.getActorMovies(route.params.id)
  } catch (err) {
    error.value = err.message
  } finally {
    isLoading.value = false
  }
})
</script>

<template>
  <div v-if="isLoading">Loading actor...</div>
  <div v-else-if="error" class="error">{{ error }}</div>
  <div v-else-if="data">
    <h2>{{ data.actor.name }}</h2>
    <p>Bacon Number: {{ data.actor.bacon_number >= 0 ? data.actor.bacon_number : 'Unknown' }}</p>
    <h3>Filmography ({{ data.movies.length }} films)</h3>
    <div v-for="movie in data.movies" :key="movie.id" class="movie-row">
      <span class="year">{{ movie.year }}</span>
      <span class="title">{{ movie.title }}</span>
    </div>
  </div>
</template>

<style scoped>
.movie-row {
  display: flex;
  gap: 1.5rem;
  padding: 0.4rem 0;
  border-bottom: 1px solid #2d3748;
}
.year {
  color: #718096;
  min-width: 4rem;
}
</style>
```

---

## Part 5: Test the Mini App

1. Open `http://localhost:5173/`
2. Type `nm0000102` and press Enter — should navigate to `/actor/nm0000102`
3. Kevin Bacon's filmography should load from the Go backend
4. Click the "Six Degrees" header link — should navigate back to home
5. Navigate to `/actor/INVALID` — should redirect to home

---

## Part 6: Git Tag

```bash
git add .
git commit -m "phase-04: Vue fundamentals complete — actor explorer mini app"
git tag v0.4-vue-basics
```

---

## Concepts Learned

- **`createRouter` + `createWebHistory()`** — set up client-side routing
- **`routes` array** — each entry maps a path to a component
- **`beforeEnter` guard** — validate route params, redirect if invalid
- **`<RouterView />`** — renders the component matched by the current URL
- **`<RouterLink to="...">`** — navigation link without full page reload
- **`useRoute()`** — access current route params and query from any component
- **`useRouter()`** — programmatic navigation (`router.push(...)`)
- **`onMounted`** — fetch data when the component is first rendered

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] Entering an actor ID and pressing Enter navigates to `/actor/:id`
- [ ] The actor view loads filmography from the live Go backend
- [ ] Navigating to an invalid path redirects to home
- [ ] Clicking the header logo navigates back to the home page
- [ ] Git tag `v0.4-vue-basics` exists

---

## Phase 4 Complete

You can now build Vue apps with components, reactivity, computed values,
API calls, global state, and routing. Phase 5 uses all of these skills
to build the real game frontend.
