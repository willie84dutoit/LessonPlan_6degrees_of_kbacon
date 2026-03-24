# Phase 5 — Session 4: Actor Selection + Chain Building
**Estimated time: 1 hour**

---

## Today's Objective

Wire the `selectActor` action so that clicking an actor in the cast:
1. Adds the current movie AND the actor to the chain
2. Loads the actor's movies
3. Switches the view back to the movie grid

After this session the chain continuously grows as you navigate.

---

## Part 1: Review the `selectActor` Action

Open `src/stores/game.js` and verify `selectActor` is complete:

```js
async selectActor(actor) {
  // Don't re-add if already in chain
  if (this.chainIDs.includes(actor.id)) return

  // Defensive: current movie should already be in chain (added by selectMovie)
  // Chain at this point: [..., nm..., tt...]
  // We add the actor
  this.chain.push(actor)

  // If this actor is the target — flag it
  if (actor.id === this.targetActor?.id) {
    this.isComplete = true
    return // stop — don't load movies, show submit button
  }

  // Otherwise, load their movies so the player continues
  await this.loadActorMovies(actor)
},
```

> If `selectActor` is not in your gate store yet, add it now.

---

## Part 2: Review `selectMovie` Action

Also confirm `selectMovie` adds the movie to the chain before switching view:

```js
async selectMovie(movie) {
  if (this.chainIDs.includes(movie.id)) return

  this.chain.push(movie)
  this.currentMovie = movie
  this.currentView = 'cast'
  this.isLoading = true
  this.error = null

  try {
    const data = await api.getMovieCast(movie.id)
    this.contentItems = data.cast ?? []
  } catch (err) {
    this.error = err.message
    this.contentItems = []
  } finally {
    this.isLoading = false
  }
},
```

---

## Part 3: Add `loadActorMovies` as a Store Action

This is called both for the initial start and when an actor is selected:

```js
async loadActorMovies(actor) {
  this.currentActor = actor
  this.currentView = 'movies'
  this.isLoading = true
  this.error = null
  this.currentMovie = null

  try {
    const data = await api.getActorMovies(actor.id)
    this.contentItems = data.movies ?? []
  } catch (err) {
    this.error = err.message
    this.contentItems = []
  } finally {
    this.isLoading = false
  }
},
```

Confirm `startNewGame` calls `loadActorMovies(startActor)` after setting state.

---

## Part 4: Log the Chain as You Play

Add a `console.log` temporarily in `selectActor` to verify the chain grows:

```js
async selectActor(actor) {
  // ...
  this.chain.push(actor)
  console.log('Chain:', this.chain.map(x => `${x.id}:${x.name ?? x.title}`).join(' → '))
  // ...
}
```

Open DevTools Console and play several steps — confirm you see output like:

```
Chain: nm0000102:Kevin Bacon → tt0087277:Footloose → nm0000158:Tom Cruise
```

The alternating pattern (`nm → tt → nm → ...`) is what the back-end chain
validator will later check.

---

## Part 5: Degrees Counter

Add a simple degrees counter to `App.vue` so the player can see their progress:

```vue
<div class="degrees-counter">
  Degrees: <strong>{{ store.degrees }}</strong>
  / 6 max
</div>
```

Where `store.degrees` is the getter already defined in session-01:

```js
degrees: (state) => Math.floor(state.chain.length / 2),
```

(Every pair of `nm + tt` items in the chain = 1 degree.)

---

## Part 6: Guard Against Over-Long Chains

Add a check in `selectActor` to stop the player if they exceed 7 actors (14
items in chain = 7 degrees — more than "six degrees"):

```js
if (this.degrees >= 7) {
  this.error = 'Chain is too long! Start over.'
  return
}
```

---

## Concepts Practiced

- **Store actions calling other store actions** — `selectActor` calls `loadActorMovies`
- **Reactive chain building** — every push to `this.chain` re-renders ChainBar (next session)
- **Early return guards** — prevent double-adding, prevent over-long chains
- **Computed getter for degrees** — derived state stays in sync automatically

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] Clicking an actor in the cast adds them to the chain (verify in DevTools console)
- [ ] The view switches back to that actor's movies
- [ ] The degrees counter increments with each actor chosen
- [ ] Clicking the target actor stops further navigation (no movies load)

---

## Up Next

Session 5: ChainBar — display the growing chain path at the top of the screen.
