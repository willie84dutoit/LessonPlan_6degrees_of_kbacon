# Phase 5 — Session 9: Polish — Styles and Animations
**Estimated time: 1 hour**

---

## Today's Objective

Apply finishing touches:
- Global CSS reset and typography
- Card hover lift effects
- Mobile-responsive layout adjustments
- Smooth transitions when switching between movie and cast grids

---

## Part 1: Global Styles (`src/style.css`)

Replace the default Vite `style.css` with:

```css
/* ── Base reset ──────────────────────────────────────────── */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html {
  font-family: 'Inter', system-ui, -apple-system, sans-serif;
  font-size: 16px;
  -webkit-font-smoothing: antialiased;
}

body {
  background: #0d1117;
  color: #e2e8f0;
  min-height: 100vh;
}

button {
  font-family: inherit;
  font-size: inherit;
}

a { color: inherit; text-decoration: none; }

/* ── Scrollbars (WebKit) ─────────────────────────────────── */
::-webkit-scrollbar { width: 6px; height: 6px; }
::-webkit-scrollbar-track { background: #1a202c; }
::-webkit-scrollbar-thumb { background: #2d3748; border-radius: 3px; }
::-webkit-scrollbar-thumb:hover { background: #4a5568; }

/* ── App layout ──────────────────────────────────────────── */
.app-container {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  max-width: 1200px;
  margin: 0 auto;
}

/* ── Header ──────────────────────────────────────────────── */
.app-header {
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #1e2d3d;
  background: #0d1117;
  position: sticky;
  top: 0;
  z-index: 100;
}
.app-header h1 {
  font-size: 1.5rem;
  font-weight: 800;
  letter-spacing: -0.5px;
  color: #e2e8f0;
}
.app-header .of {
  color: #63b3ed;
  font-weight: 400;
}

/* ── Section titles ──────────────────────────────────────── */
.section-title {
  font-size: 0.95rem;
  color: #718096;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  margin-bottom: 1rem;
  padding: 0 1.5rem;
}

/* ── Loading screen ──────────────────────────────────────── */
.loading-screen {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #4a5568;
  font-size: 1.1rem;
}

/* ── Game main ───────────────────────────────────────────── */
.game-main { padding: 1.25rem 1.5rem; flex: 1; }

/* ── Loading bar (thin accent) ───────────────────────────── */
.loading-bar {
  position: fixed;
  top: 0;
  left: 0;
  height: 3px;
  width: 100%;
  background: linear-gradient(90deg, #63b3ed 0%, #68d391 100%);
  z-index: 9999;
  animation: slide-bar 1.2s ease-in-out infinite;
}
@keyframes slide-bar {
  0%   { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}
```

---

## Part 2: Card Lift Effect

In both `MovieGrid.vue` and `CastGrid.vue`, add a `transform` transition to
the card so it lifts 3 px on hover:

```css
/* In the .movie-card / .actor-card style block: */
.movie-card {
  /* ...existing styles... */
  transition: background 0.15s, border-color 0.15s, transform 0.15s, box-shadow 0.15s;
}
.movie-card:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(0,0,0,0.4);
}
```

Repeat identically in the `.actor-card` rule.

---

## Part 3: View Transition (Grid Swap Animation)

Wrap the grid switch in `App.vue`'s `<main>` with a `<Transition>` component
so the grid fades out/in when the view changes:

```vue
<main class="game-main">
  <Transition name="grid-fade" mode="out-in">
    <MovieGrid
      v-if="store.currentView === 'movies'"
      :movies="store.contentItems"
      :actorName="store.currentActor?.name"
    />
    <CastGrid
      v-else-if="store.currentView === 'cast'"
      :cast="store.contentItems"
      :movieTitle="store.currentMovie?.title"
    />
  </Transition>
</main>
```

Add to `src/style.css`:

```css
/* Grid swap transition */
.grid-fade-enter-active,
.grid-fade-leave-active { transition: opacity 0.18s ease, transform 0.18s ease; }
.grid-fade-enter-from { opacity: 0; transform: translateX(12px); }
.grid-fade-leave-to   { opacity: 0; transform: translateX(-12px); }
```

The `mode="out-in"` ensures the old grid fully disappears before the new one
enters — preventing double-renders stacking on top of each other.

---

## Part 4: Mobile Responsive Tweaks

Add to `src/style.css`:

```css
/* ── Mobile overrides ─────────────────────────────────────── */
@media (max-width: 600px) {
  .app-header h1 { font-size: 1.2rem; }
  .game-main { padding: 0.75rem 0.75rem; }
  .section-title { padding: 0 0.75rem; }
  .chain-bar { padding: 0.5rem 0.75rem; }
  .modal { padding: 1.25rem; }
}
```

---

## Part 5: Verify in Browser

1. Open the app and resize the browser to 375 px width (iPhone size).
2. Check that:
   - Cards in the grid fill the screen with `auto-fill` columns
   - The chain bar scrolls horizontally without overflow
   - The modal is 90% width and readable

3. Hover over a few movie cards — confirm the 3 px lift animation.
4. Click a movie — confirm the grid fades to the left while the cast fades in
   from the right.

---

## Concepts Practiced

- **CSS custom properties, resets, scroll styling** — professional baseline CSS
- **`transform: translateY` on hover** — creates depth without JavaScript
- **`<Transition mode="out-in">`** — prevents simultaneous enter/leave animations
- **`@media` queries** — standard mobile-first responsive adjustments

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] Movie and actor cards lift 3 px on hover with a shadow
- [ ] Switching between grids has a directional fade animation
- [ ] The loading bar sweeps across the top during every API call
- [ ] On a 375 px viewport the layout is usable with no horizontal overflow

---

## Up Next

Session 10: Final integration test and git tag `v0.5-vue-frontend`.
