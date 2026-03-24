# Phase 3 — Session 5: GET /api/actor/:id/movies
**Estimated time: 1 hour**

---

## Today's Objective

Implement the filmography endpoint. The Vue/Flutter client calls this when a
player taps on an actor to see which movies they can use as a stepping stone.

---

## The Endpoint

```
GET /api/actor/nm0000102/movies

Response 200:
{
  "actor": {
    "id": "nm0000102",
    "name": "Kevin Bacon",
    "bacon_number": 0
  },
  "movies": [
    {"id": "tt0024549", "title": "Footlight Parade", "year": 1933},
    {"id": "tt0087277", "title": "Footloose", "year": 1984},
    ...
  ]
}

Response 404 (actor not found):
{"error": "actor not found: nm9999999"}
```

---

## Part 1: Add the Handler to `handlers/actor.go`

```go
package handlers

import (
    "bacon-api/db"
    "bacon-api/models"
    "database/sql"
    "errors"
    "fmt"
    "net/http"

    "github.com/gin-gonic/gin"
)

// ActorHandler handles actor-related endpoints
type ActorHandler struct {
    Store *db.Store
}

// GetActorMovies handles GET /api/actor/:id/movies
func (h *ActorHandler) GetActorMovies(c *gin.Context) {
    actorID := c.Param("id")

    // Validate the ID looks like an IMDb person ID
    if !isValidPersonID(actorID) {
        c.JSON(http.StatusBadRequest, models.ErrorResponse{
            Error: fmt.Sprintf("invalid actor ID format: %s", actorID),
        })
        return
    }

    // Fetch the actor record
    actor, err := h.Store.GetActorByID(actorID)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            c.JSON(http.StatusNotFound, models.ErrorResponse{
                Error: fmt.Sprintf("actor not found: %s", actorID),
            })
            return
        }
        c.JSON(http.StatusInternalServerError, models.ErrorResponse{
            Error: "failed to fetch actor",
        })
        return
    }

    // Fetch their movies
    movies, err := h.Store.GetActorMovies(actorID)
    if err != nil {
        c.JSON(http.StatusInternalServerError, models.ErrorResponse{
            Error: "failed to fetch filmography",
        })
        return
    }

    c.JSON(http.StatusOK, models.FilmographyResponse{
        Actor:  actor,
        Movies: movies,
    })
}

// GetMovieCast handles GET /api/movie/:id/cast
// (implemented in Session 6 — stub it here to avoid compile errors)
func (h *ActorHandler) GetMovieCast(c *gin.Context) {
    c.JSON(http.StatusNotImplemented, gin.H{"error": "coming in session 6"})
}

// isValidPersonID checks that the ID matches the IMDb person pattern nmXXXXXXX
func isValidPersonID(id string) bool {
    if len(id) < 3 || id[:2] != "nm" {
        return false
    }
    for _, ch := range id[2:] {
        if ch < '0' || ch > '9' {
            return false
        }
    }
    return true
}

// isValidTitleID checks that the ID matches the IMDb title pattern ttXXXXXXX
func isValidTitleID(id string) bool {
    if len(id) < 3 || id[:2] != "tt" {
        return false
    }
    for _, ch := range id[2:] {
        if ch < '0' || ch > '9' {
            return false
        }
    }
    return true
}
```

---

## Part 2: Register the Route

Update `routes/routes.go` to add the actor routes:

```go
func SetupRouter(store *db.Store) *gin.Engine {
    r := gin.Default()

    r.GET("/health", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"status": "ok"})
    })

    gameHandler := &handlers.GameHandler{Store: store}
    actorHandler := &handlers.ActorHandler{Store: store}

    api := r.Group("/api")
    {
        game := api.Group("/game")
        {
            game.GET("/start", gameHandler.StartGame)
        }

        api.GET("/actor/:id/movies", actorHandler.GetActorMovies)
        api.GET("/movie/:id/cast",   actorHandler.GetMovieCast) // stub
    }

    return r
}
```

---

## Part 3: Test the Endpoint

```bash
# Kevin Bacon's filmography
curl -s "http://localhost:8080/api/actor/nm0000102/movies" | python -m json.tool

# Actor not found
curl -s "http://localhost:8080/api/actor/nm9999999/movies"
# Expected: {"error":"actor not found: nm9999999"}

# Invalid ID format
curl -s "http://localhost:8080/api/actor/INVALID/movies"
# Expected: {"error":"invalid actor ID format: INVALID"}
```

---

## Part 4: Why Validate the ID?

IMDb person IDs always start with `nm` followed by digits. A request like
`/api/actor/'; DROP TABLE actors; --/movies` would reach the database query
with the raw string. The `?` placeholder prevents SQL injection, but the
`isValidPersonID` check adds a defence-in-depth layer and returns a clearer
400 error instead of a 404.

Always validate user-controlled input at system boundaries.

---

## Concepts Learned

- **`c.Param("id")`** — extract the `:id` path parameter in Gin
- **Input validation** — check ID format before querying the database
- **`isValidPersonID`** — guard against malformed input even with parameterised SQL
- **HTTP 400 vs 404** — 400 = bad request (client's fault); 404 = not found (no such resource)
- **Stub functions** — prevents compile errors for not-yet-implemented handlers

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `curl localhost:8080/api/actor/nm0000102/movies` returns Kevin Bacon + movies list
- [ ] `curl localhost:8080/api/actor/nm9999999/movies` returns a 404 JSON error
- [ ] `curl localhost:8080/api/actor/INVALID/movies` returns a 400 JSON error
- [ ] `go build ./...` succeeds with no errors
- [ ] You can explain the difference between HTTP 400 and HTTP 404

---

## Up Next

Session 6: `GET /api/movie/:id/cast` — return a movie's cast members.
