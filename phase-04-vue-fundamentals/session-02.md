# Phase 4 — Session 2: Reactivity — ref, reactive, v-model
**Estimated time: 1 hour**

---

## Today's Objective

Understand Vue's reactivity system. When data changes, the UI updates automatically.
Learn the difference between `ref` and `reactive`, and how `v-model` binds an
input field to a reactive variable.

---

## Part 1: What Is Reactivity?

In plain JavaScript, changing a variable does not update the DOM:
```js
let count = 0
count = 1  // the page shows 0 still
```

In Vue, wrapping a value in `ref()` makes it **reactive** — when the value changes,
every template expression that reads it automatically re-renders:

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)  // reactive wrapper around 0
</script>

<template>
  <p>Count: {{ count }}</p>
  <!-- When count.value changes, this paragraph re-renders -->
</template>
```

---

## Part 2: `ref` — Reactive Primitive Values

```vue
<script setup>
import { ref } from 'vue'

const count = ref(0)
const message = ref('Hello')
const isVisible = ref(true)

function increment() {
  count.value++  // in script, access with .value
}
</script>

<template>
  <!-- In template, Vue unwraps ref automatically — no .value needed -->
  <p>{{ count }}</p>
  <button @click="increment">+1</button>

  <!-- v-model binds input value to ref, two-way -->
  <input v-model="message" />
  <p>You typed: {{ message }}</p>
</template>
```

**Key rule:** In `<script>`, use `ref.value`. In `<template>`, just use `ref`.

---

## Part 3: `reactive` — Reactive Objects

`reactive` is for objects. It makes the whole object reactive at once:

```vue
<script setup>
import { reactive } from 'vue'

const actor = reactive({
  name: 'Kevin Bacon',
  baconNumber: 0,
  isSelected: false,
})

function toggleSelect() {
  actor.isSelected = !actor.isSelected  // no .value needed
}
</script>

<template>
  <p :class="{ selected: actor.isSelected }">
    {{ actor.name }} — Bacon #{{ actor.baconNumber }}
  </p>
  <button @click="toggleSelect">Toggle</button>
</template>
```

With `reactive`, you access properties directly (`actor.name`) — no `.value`.

---

## Part 4: When to Use `ref` vs `reactive`

| Situation | Use |
|-----------|-----|
| A single value (string, number, boolean) | `ref` |
| An object with multiple related properties | `reactive` |
| A list/array | `ref([])` (most common) |
| You want a consistent `.value` discipline | `ref` for everything |

In practice, many Vue developers use `ref` for everything. The compiler handles `.value`
unwrapping in templates automatically.

---

## Part 5: `v-model` Deep Dive

`v-model` is shorthand for `:value` + `@input` together:

```vue
<!-- These are equivalent: -->
<input v-model="searchQuery" />

<input
  :value="searchQuery"
  @input="searchQuery = $event.target.value"
/>
```

`v-model` creates a **two-way binding** — the input updates the ref, and the ref
updates the input.

---

## Part 6: Build a Search Box Component

Create `src/components/SearchBox.vue`:

```vue
<script setup>
import { ref } from 'vue'

const query = ref('')

// defineEmits lets the child notify the parent
const emit = defineEmits(['search'])

function handleSearch() {
  if (query.value.trim() !== '') {
    emit('search', query.value.trim())
  }
}
</script>

<template>
  <div class="search-box">
    <input
      v-model="query"
      type="text"
      placeholder="Search for an actor..."
      @keyup.enter="handleSearch"
    />
    <button @click="handleSearch">Search</button>
  </div>
</template>

<style scoped>
.search-box {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}

input {
  flex: 1;
  padding: 0.6rem 1rem;
  background: #1a202c;
  border: 1px solid #4a5568;
  border-radius: 6px;
  color: white;
  font-size: 1rem;
}

input:focus {
  outline: none;
  border-color: #63b3ed;
}

button {
  padding: 0.6rem 1.5rem;
  background: #2b6cb0;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}
</style>
```

Update `App.vue` to use it:

```vue
<script setup>
import SearchBox from './components/SearchBox.vue'
import ActorCard from './components/ActorCard.vue'

function onSearch(query) {
  console.log('Searching for:', query)
}
</script>

<template>
  <div id="app">
    <h1>Six Degrees of Kevin Bacon</h1>
    <SearchBox @search="onSearch" />
    <ActorCard name="Kevin Bacon" :baconNumber="0" />
  </div>
</template>
```

Type in the search box and press Enter — the console should log your query.

---

## Concepts Learned

- **`ref()`** — makes a primitive value reactive; access with `.value` in script
- **`reactive()`** — makes an object reactive; access properties directly
- **Template unwrapping** — Vue removes `.value` in `<template>` automatically
- **`v-model`** — two-way binding between an input and a ref
- **`@keyup.enter`** — listen for Enter key press
- **`defineEmits`** — declare events the component can emit to its parent
- **`emit('event', payload)`** — send an event up to the parent

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `SearchBox` component renders and typing updates the internal `query` ref
- [ ] Pressing Enter (or the button) emits a `search` event with the query string
- [ ] `App.vue` receives the event and logs the query to the console
- [ ] You can explain the difference between `ref` and `reactive`
- [ ] You can explain what `v-model` does in one sentence

---

## Up Next

Session 3: Directives — `v-for`, `v-if`, `v-bind`, and class/style bindings.
