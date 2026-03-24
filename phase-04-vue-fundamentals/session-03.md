# Phase 4 — Session 3: Directives — v-for, v-if, v-bind
**Estimated time: 1 hour**

---

## Today's Objective

Master Vue's built-in template directives: render lists with `v-for`, conditionally
show elements with `v-if`/`v-show`, and dynamically bind attributes and CSS
classes with `v-bind`.

---

## Part 1: `v-for` — Rendering Lists

```vue
<script setup>
import { ref } from 'vue'

const actors = ref([
  { id: 'nm0000102', name: 'Kevin Bacon',  baconNumber: 0 },
  { id: 'nm0000129', name: 'Tom Cruise',   baconNumber: 1 },
  { id: 'nm0001567', name: 'Chuck Norris', baconNumber: 2 },
])
</script>

<template>
  <!-- v-for renders one element per item in the array -->
  <!-- :key is REQUIRED — it helps Vue identify which items changed -->
  <div v-for="actor in actors" :key="actor.id" class="actor-row">
    {{ actor.name }} — Bacon #{{ actor.baconNumber }}
  </div>
</template>
```

**The `:key` rule:** always use a unique, stable ID (like `actor.id`) as the key,
never the array index. Using the index causes subtle bugs when the list is re-ordered.

---

## Part 2: `v-if` / `v-else-if` / `v-else` — Conditional Rendering

```vue
<template>
  <div v-for="actor in actors" :key="actor.id">
    <span>{{ actor.name }}</span>

    <!-- v-if completely removes the element from the DOM when false -->
    <span v-if="actor.baconNumber === 0">🥓 Kevin himself</span>
    <span v-else-if="actor.baconNumber === 1">1st degree</span>
    <span v-else-if="actor.baconNumber >= 2">{{ actor.baconNumber }} degrees</span>
    <span v-else>Unknown</span>
  </div>
</template>
```

---

## Part 3: `v-show` — Toggle Visibility Without DOM Removal

```vue
<template>
  <!-- v-show adds/removes display:none — element stays in DOM -->
  <div v-show="isLoading" class="spinner">Loading...</div>

  <!-- Use v-show when the element toggles frequently -->
  <!-- Use v-if when the element rarely appears -->
</template>
```

| Directive | DOM element | Use when |
|-----------|------------|---------|
| `v-if` | Removed/added | Condition changes rarely |
| `v-show` | Hidden/shown | Condition changes frequently |

---

## Part 4: `v-bind` — Dynamic Attribute Binding

```vue
<script setup>
const actorId = ref('nm0000102')
const isHighlighted = ref(true)
</script>

<template>
  <!-- Static attribute (plain string) -->
  <a href="/actors">All Actors</a>

  <!-- Dynamic attribute - must use v-bind (:) -->
  <a :href="`/actor/${actorId}`">View Actor</a>

  <!-- Bind an entire object of attributes -->
  <img v-bind="{ src: '/poster.jpg', alt: 'Movie poster', width: 200 }" />
</template>
```

---

## Part 5: Dynamic Class Binding

This is one of Vue's most useful features:

```vue
<script setup>
const actors = ref([
  { id: 'nm0000102', name: 'Kevin Bacon', baconNumber: 0, isSelected: false },
  { id: 'nm0000129', name: 'Tom Cruise',  baconNumber: 1, isSelected: false },
])

function selectActor(actor) {
  actors.value.forEach(a => a.isSelected = false)
  actor.isSelected = true
}
</script>

<template>
  <div
    v-for="actor in actors"
    :key="actor.id"
    class="actor-row"
    :class="{
      selected: actor.isSelected,
      'high-degree': actor.baconNumber > 3,
    }"
    @click="selectActor(actor)"
  >
    {{ actor.name }}
  </div>
</template>

<style scoped>
.actor-row {
  padding: 0.5rem;
  cursor: pointer;
  border-radius: 4px;
}
.actor-row.selected {
  background: #2b6cb0;
}
.actor-row.high-degree {
  opacity: 0.5;
}
</style>
```

The `:class` object syntax adds a class when the value is `true`, removes it when `false`.

---

## Part 6: Exercise — Build an `ActorList` Component

Create `src/components/ActorList.vue` that:

1. Accepts a prop `actors` (array of `{ id, name, baconNumber }` objects)
2. Renders each actor using `v-for`
3. Shows "No actors found" (`v-if actors.length === 0`) when the list is empty
4. Highlights actors with `baconNumber === 0` with a gold border
5. Emits a `select` event when an actor is clicked

Test it in `App.vue` by passing the hardcoded actors array.

---

## Concepts Learned

- **`v-for="item in list" :key="item.id"`** — render a list; always provide a stable `:key`
- **`v-if` / `v-else-if` / `v-else`** — conditional rendering; the element is removed from the DOM
- **`v-show`** — toggle visibility with `display:none`; the element stays in the DOM
- **`:attribute`** — bind any HTML attribute to a JavaScript expression
- **`:class="{ 'css-class': condition }"`** — toggle CSS classes dynamically
- **Never use array index as `:key`** — it causes subtle re-order bugs

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `ActorList` component renders a list of actors using `v-for`
- [ ] Empty list shows "No actors found" via `v-if`
- [ ] Kevin Bacon (baconNumber=0) has a visible gold highlight
- [ ] Clicking an actor logs the actor's ID in the console (via emitted `select` event)
- [ ] You can explain the performance difference between `v-if` and `v-show`

---

## Up Next

Session 4: Props and Emits — the full parent-child communication contract.
