# Phase 3 — Session 4: GET /api/game/start
**Estimated time: 1 hour**

---

## Today's Objective

Implement the first game endpoint. When a player opens the app, this endpoint
is called. It returns Kevin Bacon as the fixed starting actor and a randomly
selected target actor for the player to connect to.

---

## The Endpoint

```
GET /api/game/start

Response 200:
{
  "start_actor": {
    "id": "nm0000102",
    "name": "Kevin Bacon",
    "bacon_number": 0
  },
  "target_actor": {
    "id": "nm0001567",
    "name": "Chuck Norris",
    "bacon_number": 2
  }
}
```

---

## Part 1: Create `handlers/game.go`

```go
package handlers

import (
    "bacon-api/db"
    "bacon-api/models"
    "database/sql"
    "errors"
    "net/http"

    "github.com/gin-gonic/gin"
)

const kevinBaconID = "nm0000102"

// GameHandler holds the database store
// All game-related handlers are methods on this struct
type GameHandler struct {
    Store *db.Store
}

// StartGame handles GET /api/game/start
func (h *GameHandler) StartGame(c *gin.Context) {
    // Fetch Kevin Bacon (start is always him)
    startActor, err := h.Store.GetActorByID(kevinBaconID)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            c.JSON(http.StatusInternalServerError, models.ErrorResponse{
                Error: "Kevin Bacon not found in database",
            })
            return
        }
        c.JSON(http.StatusInternalServerError, models.ErrorResponse{
            Error: "failed to load start actor",
        })
        return
    }

    // Pick a random target actor
    targetActor, err := h.Store.GetRandomTarget()
    if err != nil {
        c.JSON(http.StatusInternalServerError, models.ErrorResponse{
            Error: "failed to pick target actor",
        })
        return
    }

    c.JSON(http.StatusOK, models.GameStartResponse{
        StartActor:  startActor,
        TargetActor: targetActor,
    })
}
```

---

## Part 2: Register the Route

Update `routes/routes.go`:

```go
package routes

import (
    "bacon-api/db"
    "bacon-api/handlers"
    "net/http"

    "github.com/gin-gonic/gin"
)

func SetupRouter(store *db.Store) *gin.Engine {
    r := gin.Default()

    r.GET("/health", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"status": "ok"})
    })

    gameHandler := &handlers.GameHandler{Store: store}

    api := r.Group("/api")
    {
        game := api.Group("/game")
        {
            game.GET("/start", gameHandler.StartGame)
        }
    }

    return r
}
```

---

## Part 3: Test the Endpoint

```bash
go run .

# In another terminal
curl -s http://localhost:8080/api/game/start | python -m json.tool
```

Expected output (target will vary):
```json
{
  "start_actor": {
    "id": "nm0000102",
    "name": "Kevin Bacon",
    "bacon_number": 0
  },
  "target_actor": {
    "id": "nm0001567",
    "name": "Chuck Norris",
    "bacon_number": 2
  }
}
```

Run it five times. The target actor should be different each time.

---

## Part 4: Error Handling Pattern

Every handler follows this pattern:

```go
result, err := h.Store.SomeQuery(params)
if err != nil {
    if errors.Is(err, sql.ErrNoRows) {
        // The record doesn't exist → 404
        c.JSON(http.StatusNotFound, models.ErrorResponse{Error: "not found"})
        return   // ← always return after writing a response
    }
    // Unexpected database error → 500
    c.JSON(http.StatusInternalServerError, models.ErrorResponse{Error: "internal error"})
    return
}
// Success — write the response
c.JSON(http.StatusOK, result)
```

**Critical:** always `return` after calling `c.JSON`. Without `return`, Gin will
try to write a second response and log a warning.

---

## Part 5: Understanding Dependency Injection

The `GameHandler` struct holds a `*db.Store`. This is **dependency injection**:
the handler doesn't create its own database connection — it receives one.

Benefits:
- You can swap a real `db.Store` for a mock in tests
- All handlers share the same database connection pool
- The database path is configured once in `main.go`

---

## Concepts Learned

- **Handler struct** — group related handlers as methods on a struct with dependencies
- **`gin.Context`** — `c *gin.Context` replaces `w, r` from `net/http`
- **`c.JSON(status, v)`** — encodes `v` as JSON and writes it to the response
- **`sql.ErrNoRows` check** — distinguish "not found" (404) from "database crashed" (500)
- **Always `return` after `c.JSON`** — prevents double-write bugs
- **Dependency injection** — pass the store in; don't create it inside the handler

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `curl localhost:8080/api/game/start` returns two actors in valid JSON
- [ ] Kevin Bacon is always the `start_actor`
- [ ] Running the endpoint five times produces different `target_actor` results
- [ ] The response uses `snake_case` JSON keys
- [ ] You can explain why the handler uses a struct instead of a plain function

---

## Up Next

Session 5: `GET /api/actor/:id/movies` — return an actor's filmography.
