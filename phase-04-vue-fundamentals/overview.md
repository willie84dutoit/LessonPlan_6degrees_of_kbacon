# Phase 4 — Vue 3 Fundamentals Overview
**Phase duration: ~2 weeks (8 sessions × ~1 hour)**

---

## Phase Goal

Learn Vue 3 well enough to build the web frontend. You will understand components,
reactivity, props, events, data fetching, global state with Pinia, and routing
with Vue Router.

---

## What You Will Build During This Phase

A small **Actor Explorer** mini-app:
- A search box that queries the API for actors
- Clicking an actor shows their filmography
- A "favourites" list saved in Pinia state

This is not the final game UI — it's a low-stakes playground to practice every
Vue concept you will need in Phase 5.

---

## Vue 3 vs Vue 2 — What to Know

All examples in this curriculum use Vue 3 with the **Composition API** and the
`<script setup>` shorthand. This is the modern, recommended way to write Vue.
You will see Vue 2 (Options API) code on the internet — it looks different but
the underlying concepts are the same.

---

## Tech Stack for This Phase

| Tool | Version | Purpose |
|------|---------|---------|
| Node.js | 18+ | Run npm/Vite |
| Vite | Latest | Dev server + bundler |
| Vue 3 | Latest | UI framework |
| Pinia | Latest | Global state |
| Vue Router | Latest | Client-side routing |

---

## Sessions

| Session | Topic | Passing Outcome |
|---------|-------|-----------------|
| 01 | Scaffold + first component | `npm run dev` shows "Hello Vue" |
| 02 | Reactivity — `ref`, `reactive`, `v-model` | Counter component works |
| 03 | Directives — `v-for`, `v-if`, `v-bind` | Actor list renders correctly |
| 04 | Props and emits | Child sends event to parent |
| 05 | `computed` and `watch` | Filtered list updates on input |
| 06 | Fetching data from the API | Actor search calls Go backend |
| 07 | Pinia global state | Favourites persist across components |
| 08 | Vue Router | Two-page app navigates correctly |

---

## Prerequisites

- Node.js installed: `node --version` should print 18.x or higher
- Go backend running from Phase 3 (`go run . &` in `backend/`)

---

## ✅ Phase Passing Outcome

The phase is complete when:

- [ ] Mini Actor Explorer app runs at `localhost:5173`
- [ ] Search calls the live Go API and displays results
- [ ] Clicking an actor navigates to their filmography page
- [ ] Pinia favourites list persists while the page is open
- [ ] You can distinguish `ref` from `reactive` and explain when to use each
