# Six Degrees of Kevin Bacon — Master Curriculum

## The Project

Build an interactive connection game. Kevin Bacon is always the fixed starting point.
The player receives a random target actor and must connect Kevin Bacon to them by
selecting movies and co-stars one step at a time. A shortest path (BFS) is precomputed
so the player can see how well they did compared to optimal.

---

## What You Will Build

```
6-degrees-of-kevin-bacon/
├── training/       ← Curriculum (you are here)
├── data/           ← Python ETL scripts and SQLite database
├── backend/        ← Go REST API
├── web/            ← Vue 3 + Vite browser frontend
└── mobile/         ← Flutter Android + iOS app
```

---

## Skills You Will Have on Completion

| Category | Skills |
|---|---|
| Data Engineering | ETL pipelines, SQLite, SQL, graph theory, BFS algorithm |
| Backend (Go) | REST API design, JSON, HTTP, routing, parameterised queries |
| Frontend (Vue 3) | Components, reactivity, Pinia state, Vue Router, CSS Grid/Flexbox |
| Mobile (Flutter) | Dart, widgets, state management, HTTP, Android APK build |
| General | Git, environment variables, deployment, debugging |

---

## Phase Overview

| Phase | Weeks | Sessions | Technology | Big Milestone |
|---|---|---|---|---|
| 1 — Data Pipeline | 1–2 | 10 | Python + SQLite | `KB → Chuck Norris = 3 steps` printed in terminal |
| 2 — Go Fundamentals | 3–4 | 10 | Go | CLI tool queries your own SQLite database |
| 3 — Go Backend | 5–6 | 10 | Go + Gin | All 4 API endpoints work via cURL |
| 4 — Vue Fundamentals | 7–8 | 8 | Vue 3 + Vite | Actor Explorer mini-app calls live Go API |
| 5 — Vue Frontend | 9–10 | 10 | Vue 3 + Pinia | Full game playable in browser |
| 6 — Flutter | 11–12 | 12 | Flutter + Dart | Game running on your physical Android phone |
| 7 — Deploy & Polish | 13 | 5 | Fly.io + Cloudflare | Public link you can send to anyone |

**Total sessions: ~65 at 1–1.5 hours each ≈ 13 weeks**

---

## File Index

### Phase 1 — Data Pipeline
- [phase-01-data-pipeline/overview.md](phase-01-data-pipeline/overview.md)
- [phase-01-data-pipeline/session-01.md](phase-01-data-pipeline/session-01.md) — Download & explore IMDb files
- [phase-01-data-pipeline/session-02.md](phase-01-data-pipeline/session-02.md) — Filter actors from name.basics
- [phase-01-data-pipeline/session-03.md](phase-01-data-pipeline/session-03.md) — Filter movies from title.basics
- [phase-01-data-pipeline/session-04.md](phase-01-data-pipeline/session-04.md) — Filter actor-movie links
- [phase-01-data-pipeline/session-05.md](phase-01-data-pipeline/session-05.md) — Design SQLite schema
- [phase-01-data-pipeline/session-06.md](phase-01-data-pipeline/session-06.md) — Load data into SQLite
- [phase-01-data-pipeline/session-07.md](phase-01-data-pipeline/session-07.md) — Add indexes and verify
- [phase-01-data-pipeline/session-08.md](phase-01-data-pipeline/session-08.md) — Implement BFS algorithm
- [phase-01-data-pipeline/session-09.md](phase-01-data-pipeline/session-09.md) — Store BFS results in database
- [phase-01-data-pipeline/session-10.md](phase-01-data-pipeline/session-10.md) — Final verification & CLI query tool

### Phase 2 — Go Fundamentals
- [phase-02-go-fundamentals/overview.md](phase-02-go-fundamentals/overview.md)
- [phase-02-go-fundamentals/session-01.md](phase-02-go-fundamentals/session-01.md) — Setup, variables, types, functions
- [phase-02-go-fundamentals/session-02.md](phase-02-go-fundamentals/session-02.md) — Slices, maps, loops
- [phase-02-go-fundamentals/session-03.md](phase-02-go-fundamentals/session-03.md) — Structs
- [phase-02-go-fundamentals/session-04.md](phase-02-go-fundamentals/session-04.md) — Error handling
- [phase-02-go-fundamentals/session-05.md](phase-02-go-fundamentals/session-05.md) — Interfaces
- [phase-02-go-fundamentals/session-06.md](phase-02-go-fundamentals/session-06.md) — JSON
- [phase-02-go-fundamentals/session-07.md](phase-02-go-fundamentals/session-07.md) — HTTP server basics
- [phase-02-go-fundamentals/session-08.md](phase-02-go-fundamentals/session-08.md) — URL parameters and query strings
- [phase-02-go-fundamentals/session-09.md](phase-02-go-fundamentals/session-09.md) — Reading SQLite from Go
- [phase-02-go-fundamentals/session-10.md](phase-02-go-fundamentals/session-10.md) — Mini project: Actor CLI tool

### Phase 3 — Go Backend
- [phase-03-go-backend/overview.md](phase-03-go-backend/overview.md)
- [phase-03-go-backend/session-01.md](phase-03-go-backend/session-01.md) — Gin scaffold and health endpoint
- [phase-03-go-backend/session-02.md](phase-03-go-backend/session-02.md) — Response struct types
- [phase-03-go-backend/session-03.md](phase-03-go-backend/session-03.md) — GET /api/game/start
- [phase-03-go-backend/session-04.md](phase-03-go-backend/session-04.md) — GET /api/actor/:id/movies
- [phase-03-go-backend/session-05.md](phase-03-go-backend/session-05.md) — GET /api/movie/:id/cast
- [phase-03-go-backend/session-06.md](phase-03-go-backend/session-06.md) — POST /api/game/complete
- [phase-03-go-backend/session-07.md](phase-03-go-backend/session-07.md) — Wire all routes together
- [phase-03-go-backend/session-08.md](phase-03-go-backend/session-08.md) — Error handling and status codes
- [phase-03-go-backend/session-09.md](phase-03-go-backend/session-09.md) — Manual testing with cURL
- [phase-03-go-backend/session-10.md](phase-03-go-backend/session-10.md) — Final backend verification

### Phase 4 — Vue 3 Fundamentals
- [phase-04-vue-fundamentals/overview.md](phase-04-vue-fundamentals/overview.md)
- [phase-04-vue-fundamentals/session-01.md](phase-04-vue-fundamentals/session-01.md) — Setup, first component, ref()
- [phase-04-vue-fundamentals/session-02.md](phase-04-vue-fundamentals/session-02.md) — Directives: v-for, v-if, v-bind
- [phase-04-vue-fundamentals/session-03.md](phase-04-vue-fundamentals/session-03.md) — Props and emits
- [phase-04-vue-fundamentals/session-04.md](phase-04-vue-fundamentals/session-04.md) — computed and watch
- [phase-04-vue-fundamentals/session-05.md](phase-04-vue-fundamentals/session-05.md) — Fetching data from an API
- [phase-04-vue-fundamentals/session-06.md](phase-04-vue-fundamentals/session-06.md) — Pinia global state
- [phase-04-vue-fundamentals/session-07.md](phase-04-vue-fundamentals/session-07.md) — Vue Router
- [phase-04-vue-fundamentals/session-08.md](phase-04-vue-fundamentals/session-08.md) — Mini project: Actor Explorer app

### Phase 5 — Vue Game Frontend
- [phase-05-vue-frontend/overview.md](phase-05-vue-frontend/overview.md)
- [phase-05-vue-frontend/session-01.md](phase-05-vue-frontend/session-01.md) — Scaffold and API service layer
- [phase-05-vue-frontend/session-02.md](phase-05-vue-frontend/session-02.md) — ChainBar component
- [phase-05-vue-frontend/session-03.md](phase-05-vue-frontend/session-03.md) — FilmographyGrid with skeleton loading
- [phase-05-vue-frontend/session-04.md](phase-05-vue-frontend/session-04.md) — CastGrid with visited-actor blocking
- [phase-05-vue-frontend/session-05.md](phase-05-vue-frontend/session-05.md) — GameView: orchestrating the game
- [phase-05-vue-frontend/session-06.md](phase-05-vue-frontend/session-06.md) — ResultView
- [phase-05-vue-frontend/session-07.md](phase-05-vue-frontend/session-07.md) — HomeView and navigation flow
- [phase-05-vue-frontend/session-08.md](phase-05-vue-frontend/session-08.md) — CSS styling and responsive layout
- [phase-05-vue-frontend/session-09.md](phase-05-vue-frontend/session-09.md) — Playtest and UX fixes
- [phase-05-vue-frontend/session-10.md](phase-05-vue-frontend/session-10.md) — Final web game verification

### Phase 6 — Flutter
- [phase-06-flutter/overview.md](phase-06-flutter/overview.md)
- [phase-06-flutter/session-01.md](phase-06-flutter/session-01.md) — Flutter setup and hello world
- [phase-06-flutter/session-02.md](phase-06-flutter/session-02.md) — Dart: variables, functions, null safety
- [phase-06-flutter/session-03.md](phase-06-flutter/session-03.md) — Dart: classes and async/await
- [phase-06-flutter/session-04.md](phase-06-flutter/session-04.md) — Flutter: StatelessWidget and layout
- [phase-06-flutter/session-05.md](phase-06-flutter/session-05.md) — Flutter: StatefulWidget and setState
- [phase-06-flutter/session-06.md](phase-06-flutter/session-06.md) — Navigation between screens
- [phase-06-flutter/session-07.md](phase-06-flutter/session-07.md) — ApiService: HTTP calls in Dart
- [phase-06-flutter/session-08.md](phase-06-flutter/session-08.md) — ChainBar widget
- [phase-06-flutter/session-09.md](phase-06-flutter/session-09.md) — FilmographyGrid with FutureBuilder
- [phase-06-flutter/session-10.md](phase-06-flutter/session-10.md) — CastGrid and GameScreen
- [phase-06-flutter/session-11.md](phase-06-flutter/session-11.md) — Riverpod state management
- [phase-06-flutter/session-12.md](phase-06-flutter/session-12.md) — Build APK and install on device

### Phase 7 — Deploy & Polish
- [phase-07-deploy/overview.md](phase-07-deploy/overview.md)
- [phase-07-deploy/session-01.md](phase-07-deploy/session-01.md) — Hint button and error states
- [phase-07-deploy/session-02.md](phase-07-deploy/session-02.md) — Deploy Go backend to Fly.io
- [phase-07-deploy/session-03.md](phase-07-deploy/session-03.md) — Deploy Vue to Cloudflare Pages
- [phase-07-deploy/session-04.md](phase-07-deploy/session-04.md) — Flutter production APK build
- [phase-07-deploy/session-05.md](phase-07-deploy/session-05.md) — README and final checklist

### Reference
- [concepts-glossary.md](concepts-glossary.md)
- [ideas-parking-lot.md](ideas-parking-lot.md)

---

## Anti-Scope-Creep Rules

1. Every phase ends with a git commit tagged with the phase number (v0.1, v0.2…)
2. New ideas go in [ideas-parking-lot.md](ideas-parking-lot.md) immediately — do NOT start them
3. "Done" means the **Passing Outcome** checklist in the session file is fully ticked
4. No new file is created outside this plan without adding it to this index first
