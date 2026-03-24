# Phase 3 — Session 2: Define Response Models
**Estimated time: 45 minutes**

---

## Today's Objective

Create `models/models.go` with all the structs representing the data your API
sends and receives. Defining models before writing handlers forces you to think
about your API contract first.

---

## Part 1: `models/models.go`

```go
package models

// ─── Database entities ────────────────────────────────────────────────────────

// Actor represents a person stored in the actors table
type Actor struct {
    ID          string `json:"id"`
    Name        string `json:"name"`
    BaconNumber int    `json:"bacon_number"`
}

// Movie represents a film stored in the movies table
type Movie struct {
    ID    string `json:"id"`
    Title string `json:"title"`
    Year  int    `json:"year"`
}

// ─── Game API requests and responses ─────────────────────────────────────────

// GameStartResponse is returned by GET /api/game/start
type GameStartResponse struct {
    StartActor  Actor `json:"start_actor"`  // always Kevin Bacon
    TargetActor Actor `json:"target_actor"`
}

// FilmographyResponse is returned by GET /api/actor/:id/movies
type FilmographyResponse struct {
    Actor  Actor   `json:"actor"`
    Movies []Movie `json:"movies"`
}

// CastResponse is returned by GET /api/movie/:id/cast
type CastResponse struct {
    Movie Movie   `json:"movie"`
    Cast  []Actor `json:"cast"`
}

// GameCompleteRequest is the body sent by POST /api/game/complete
// Chain is an alternating list: [actorID, movieID, actorID, movieID, ..., actorID]
// e.g. ["nm0000102", "tt0087277", "nm0001567"]
type GameCompleteRequest struct {
    Chain []string `json:"chain" binding:"required,min=1"`
}

// GameCompleteResponse is returned by POST /api/game/complete
type GameCompleteResponse struct {
    Valid   bool   `json:"valid"`
    Degrees int    `json:"degrees"`
    Message string `json:"message"`
}

// ─── Generic error response ──────────────────────────────────────────────────

// ErrorResponse is used for all error JSON responses
type ErrorResponse struct {
    Error string `json:"error"`
}
```

---

## Part 2: Why a Separate `models` Package?

If models were in `package main`, the `handlers`, `db`, and `routes` packages
could not import them (Go prevents import cycles). By placing models in their
own package, every other package can import `bacon-api/models` without any cycle.

Dependency flow:
```
main → routes → handlers → db → models
                         ↗
              handlers → models
```

`models` imports nothing from your own code. `db` imports `models`. `handlers`
imports `models` and `db`. `routes` imports `handlers`. `main` imports `routes`.

---

## Part 3: Stub Out the Other Packages

Create empty stub files now so `go build` does not fail on missing packages:

**`db/db.go`**
```go
package db
```

**`handlers/game.go`**
```go
package handlers
```

**`handlers/actor.go`**
```go
package handlers
```

**`middleware/middleware.go`**
```go
package middleware
```

Verify everything still compiles:
```bash
# From the backend/ directory
go build ./...
```

No output = success.

---

## Part 4: Think About the Chain Validation Rule

The `GameCompleteRequest.Chain` is a list of IDs like:
```json
["nm0000102", "tt0087277", "nm0001567"]
```

For this chain to be valid:
1. The first ID must be Kevin Bacon (`nm0000102`)
2. The last ID must be the target actor
3. IDs must alternate: actor, movie, actor, movie, ..., actor
4. Each consecutive actor-movie pair must be a real link in `actor_movie`

You will implement this validation in Session 7. For now just note the rule.

---

## Concepts Learned

- **Separate `models` package** — avoids import cycles; shared structs imported everywhere
- **`binding:"required,min=1"`** — Gin validates the request body before your handler runs
- **API contract first** — define your JSON shapes before writing business logic
- **`go build ./...`** — compile all packages in the module

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `models/models.go` exists with all seven structs above
- [ ] All JSON tags use `snake_case` format
- [ ] `go build ./...` runs without errors
- [ ] You can explain why `models` is a separate package (one sentence)
- [ ] You can describe the chain validation rule in your own words

---

## Up Next

Session 3: Build the database layer — open the SQLite connection and write
query functions for actors, movies, and Bacon numbers.
