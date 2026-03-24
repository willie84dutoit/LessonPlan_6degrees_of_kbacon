# Phase 4 — Session 4: Props and Emits
**Estimated time: 1 hour**

---

## Today's Objective

Master the Vue parent-child communication contract:
- **Props** — data flows *down* from parent to child
- **Emits** — events flow *up* from child to parent

This is the fundamental data-flow rule in Vue. Once you internalize it, all
component architectures make sense.

---

## Part 1: The Data Flow Rule

```
Parent Component
│   (owns the data, passes it down as props)
│   props ↓
│
├── Child Component A     (displays data, emits events on interaction)
│   events ↑
│
└── Child Component B     (displays data, emits events on interaction)
    events ↑
```

Children never modify props directly. If a child needs to change something,
it emits an event asking the parent to make the change.

---

## Part 2: Typed Props with `defineProps`

```vue
<!-- MovieCard.vue -->
<script setup>
const props = defineProps({
  id: {
    type: String,
    required: true
  },
  title: {
    type: String,
    required: true
  },
  year: {
    type: Number,
    required: true
  },
  isVisited: {
    type: Boolean,
    default: false
  }
})
</script>

<template>
  <div class="movie-card" :class="{ visited: props.isVisited }">
    <span class="title">{{ props.title }}</span>
    <span class="year">{{ props.year }}</span>
  </div>
</template>
```

Vue will warn in the browser console if a `required` prop is missing or has
the wrong type. These warnings only appear in development — they cost nothing
in production.

---

## Part 3: Emitting Events

```vue
<!-- MovieCard.vue — add this to the script -->
<script setup>
const props = defineProps({ /* ... */ })

// Declare the events this component can emit
const emit = defineEmits(['select', 'addToChain'])

function handleClick() {
  // Emit 'select' with the movie object as payload
  emit('select', { id: props.id, title: props.title, year: props.year })
}
</script>

<template>
  <div class="movie-card" @click="handleClick">
    {{ props.title }} ({{ props.year }})
  </div>
</template>
```

---

## Part 4: Listening to Events in the Parent

```vue
<!-- App.vue or parent component -->
<script setup>
import MovieCard from './components/MovieCard.vue'
import { ref } from 'vue'

const selectedMovie = ref(null)

function onMovieSelected(movie) {
  selectedMovie.value = movie
  console.log('Selected:', movie.title)
}
</script>

<template>
  <MovieCard
    id="tt0087277"
    title="Footloose"
    :year="1984"
    @select="onMovieSelected"
  />

  <p v-if="selectedMovie">
    You selected: {{ selectedMovie.title }}
  </p>
</template>
```

---

## Part 5: Emit Validation

You can validate emit payloads (optional but good practice):

```vue
<script setup>
const emit = defineEmits({
  // No validation
  'simple-event': null,

  // With validation function — returns true if payload is valid
  'select': (movie) => {
    if (!movie.id || !movie.title) {
      console.warn('select event: missing id or title')
      return false
    }
    return true
  }
})
</script>
```

---

## Part 6: Exercise — The Complete Chain

Build a three-component system:

1. **`ActorCard.vue`** — displays actor name + bacon number; emits `select` when clicked
2. **`ActorList.vue`** — receives an `actors` array prop; renders `ActorCard` for each; re-emits `select` from any card
3. **`App.vue`** — owns the actors array; listens for `select`; displays the selected actor in a `<p>` tag

```
App.vue
  └── ActorList.vue (actors prop, @select handler)
        └── ActorCard.vue × N (actor prop, @select emitter)
```

When you click an `ActorCard`, the name should appear in `App.vue`.

---

## Concepts Learned

- **Unidirectional data flow** — props go down, events go up; never mutate props
- **`defineProps({ name: { type, required, default } })`** — typed prop declarations
- **Type warnings** — Vue warns in dev when prop types are wrong
- **`defineEmits(['event'])`** — declare and optionally validate emitted events
- **`emit('event', payload)`** — dispatch the event with optional data
- **`@event="handler"`** — listen for a custom event in the parent template
- **Re-emitting** — a middle component can receive and forward events up the tree

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `ActorCard` emits a `select` event with the actor object when clicked
- [ ] `ActorList` forwards the `select` event up to `App.vue`
- [ ] `App.vue` displays the selected actor's name below the list
- [ ] Passing the wrong type (e.g., `name={123}`) produces a Vue warning in the console
- [ ] You can state the data flow rule in one sentence

---

## Up Next

Session 5: `computed` and `watch` — derived values and side-effect reactions.
