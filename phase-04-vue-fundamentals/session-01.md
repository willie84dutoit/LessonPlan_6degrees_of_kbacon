# Phase 4 — Session 1: Scaffold + First Component
**Estimated time: 1 hour**

---

## Today's Objective

Create the Vue project, understand the file structure, and write your first
Vue component that renders dynamic data.

---

## Part 1: Create the Project

```bash
# From the project root (not inside backend/)
npm create vite@latest frontend -- --template vue
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173` — you should see the default Vite + Vue welcome page.

---

## Part 2: Clean Up the Scaffold

Delete the boilerplate Vue gives you:

```bash
# Files to delete
rm src/components/HelloWorld.vue
rm src/assets/vue.svg
```

Edit `src/App.vue` to be a blank starting point:

```vue
<script setup>
// App-level logic goes here
</script>

<template>
  <div id="app">
    <h1>Six Degrees of Kevin Bacon</h1>
  </div>
</template>

<style>
* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: system-ui, sans-serif;
  background: #0f1117;
  color: #e2e8f0;
  padding: 2rem;
}

h1 {
  font-size: 2rem;
  color: #63b3ed;
  margin-bottom: 1.5rem;
}
</style>
```

---

## Part 3: Understanding Single File Components

Every `.vue` file is a **Single File Component (SFC)**. It has three blocks:

```vue
<script setup>
// JavaScript logic — variables, functions, imports
// `setup` means this runs at component creation
</script>

<template>
  <!-- HTML structure — can reference JS variables with {{ }} -->
</template>

<style scoped>
/* CSS — scoped means it only applies to THIS component */
</style>
```

The `scoped` attribute on `<style>` is important — it prevents styles from
leaking into child components.

---

## Part 4: Your First Component

Create `src/components/ActorCard.vue`:

```vue
<script setup>
// Props are data passed in from a parent component
// defineProps is a Vue 3 Composition API macro
const props = defineProps({
  name: {
    type: String,
    required: true
  },
  baconNumber: {
    type: Number,
    default: -1
  }
})
</script>

<template>
  <div class="actor-card">
    <span class="name">{{ props.name }}</span>
    <span class="badge" v-if="props.baconNumber >= 0">
      Bacon #{{ props.baconNumber }}
    </span>
    <span class="badge unknown" v-else>
      Unknown
    </span>
  </div>
</template>

<style scoped>
.actor-card {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 0.75rem 1rem;
  background: #1a202c;
  border-radius: 8px;
  margin-bottom: 0.5rem;
}

.name {
  flex: 1;
  font-weight: 600;
}

.badge {
  padding: 0.2rem 0.6rem;
  border-radius: 999px;
  font-size: 0.75rem;
  background: #2b6cb0;
  color: white;
}

.badge.unknown {
  background: #4a5568;
}
</style>
```

---

## Part 5: Use the Component in App.vue

```vue
<script setup>
import ActorCard from './components/ActorCard.vue'
</script>

<template>
  <div id="app">
    <h1>Six Degrees of Kevin Bacon</h1>

    <ActorCard name="Kevin Bacon" :baconNumber="0" />
    <ActorCard name="Tom Hanks" :baconNumber="1" />
    <ActorCard name="Chuck Norris" :baconNumber="2" />
    <ActorCard name="Mystery Actor" />
  </div>
</template>
```

Save and see the cards render with live hot-reload. Changing any value updates
the browser instantly — this is Vite's hot module replacement.

---

## Part 6: Key Syntax Rules

| Syntax | Meaning |
|--------|---------|
| `{{ value }}` | Display a variable in the template |
| `:prop="value"` | Bind a JavaScript expression to a prop (the `:` is short for `v-bind:`) |
| `"static"` | Pass a plain string (no colon) |
| `:baconNumber="0"` | Pass the number 0 (with colon) |
| `baconNumber="0"` | Pass the string "0" (without colon — a bug!) |

The colon prefix `:`  turns a prop value from a plain string into a JavaScript expression.

---

## Concepts Learned

- **Vite** — the build tool and dev server for Vue (replaces webpack)
- **SFC structure** — `<script setup>`, `<template>`, `<style scoped>`
- **`defineProps`** — declare what data a component accepts from its parent
- **`{{ }}`** — template interpolation (display a value)
- **`:prop`** — dynamic prop binding (`v-bind` shorthand)
- **`v-if`** — conditional rendering; element is removed from DOM if false
- **Hot module replacement** — browser updates instantly on file save

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `npm run dev` starts without errors and page loads in browser
- [ ] Four `ActorCard` components render with correct names and Bacon numbers
- [ ] The "Mystery Actor" card shows "Unknown" because no `baconNumber` was passed
- [ ] You can explain the difference between `:baconNumber="0"` and `baconNumber="0"`
- [ ] `<style scoped>` is used in `ActorCard.vue`

---

## Up Next

Session 2: Reactivity — `ref`, `reactive`, `v-model`, and computed values.
