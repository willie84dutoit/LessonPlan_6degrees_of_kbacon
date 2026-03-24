# Phase 3 — Go Backend Overview
**Phase duration: ~2 weeks (10 sessions × ~1 hour)**

---

## Phase Goal

Build the production Go HTTP API that powers the game. By the end of this phase
you will have a running server that the Vue frontend and Flutter app can call.

---

## What You Will Build

A REST API at `http://localhost:8080` with these endpoints:

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/health` | Server liveness check |
| GET | `/api/game/start` | Get Kevin Bacon + a random target actor |
| GET | `/api/actor/:id/movies` | Get an actor's filmography |
| GET | `/api/movie/:id/cast` | Get a movie's cast |
| POST | `/api/game/complete` | Validate a submitted chain |

---

## Project Structure

```
backend/
├── main.go             Session 1 — entry point
├── go.mod
├── go.sum
├── models/
│   └── models.go       Session 2 — shared data structs
├── db/
│   └── db.go           Session 3 — database connection + queries
├── handlers/
│   ├── game.go         Sessions 4–6 — HTTP handlers
│   └── actor.go
├── middleware/
│   └── middleware.go   Session 8 — CORS, logging, error handling
└── routes/
    └── routes.go       Session 7 — wire it all together
```

---

## Sessions

| Session | Topic | Passing Outcome |
|---------|-------|-----------------|
| 01 | Scaffold + health endpoint | `GET /health` returns `{"status":"ok"}` |
| 02 | Define response models | All structs with JSON tags, in `models/` |
| 03 | Database layer | `db.GetActorByID()` returns Kevin Bacon |
| 04 | `GET /api/game/start` | Returns KB + random actor with Bacon #≤4 |
| 05 | `GET /api/actor/:id/movies` | Returns actor's movie list |
| 06 | `GET /api/movie/:id/cast` | Returns movie's cast list |
| 07 | `POST /api/game/complete` | Validates a submitted chain |
| 08 | Wire routes + middleware | All routes reachable; CORS headers set |
| 09 | Error handling polish | All error cases return sensible JSON |
| 10 | Manual testing + git tag | All endpoints tested; `v0.3-backend` tag |

---

## Prerequisites

- Phase 1 complete: `movies.db` exists with all four tables populated
- Phase 2 complete: comfortable with Go structs, errors, JSON, Gin, and `database/sql`
- Gin installed: `go get github.com/gin-gonic/gin`
- `modernc.org/sqlite` installed

---

## ✅ Phase Passing Outcome

The phase is complete when:

- [ ] All 5 API endpoints return correct JSON
- [ ] Invalid inputs return appropriate HTTP error codes (400, 404, 500)
- [ ] CORS headers are set so Vue frontend can call the API
- [ ] The server starts with `go run .` and survives any request without panicking
- [ ] Git tag `v0.3-backend` exists
