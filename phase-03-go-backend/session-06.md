# Phase 3 — Session 6: GET /api/movie/:id/cast
**Estimated time: 45 minutes**

---

## Today's Objective

Implement the cast endpoint. When a player taps a movie, the app loads that
movie's cast so the player can pick the next actor in their chain.

---

## The Endpoint

```
GET /api/movie/tt0087277/cast

Response 200:
{
  "movie": {
    "id": "tt0087277",
    "title": "Footloose",
    "year": 1984
  },
  "cast": [
    {"id": "nm0000102", "name": "Kevin Bacon",  "bacon_number": 0},
    {"id": "nm0000621", "name": "John Lithgow", "bacon_number": 1},
    {"id": "nm0001527", "name": "Lori Singer",  "bacon_number": 1},
    ...
  ]
}

Response 404 (movie not found):
{"error": "movie not found: tt9999999"}
```

---

## Part 1: Complete `handlers/actor.go` — Replace the Stub

Replace the `GetMovieCast` stub with the real implementation:

```go
// GetMovieCast handles GET /api/movie/:id/cast
func (h *ActorHandler) GetMovieCast(c *gin.Context) {
    movieID := c.Param("id")

    // Validate the ID looks like an IMDb title ID
    if !isValidTitleID(movieID) {
        c.JSON(http.StatusBadRequest, models.ErrorResponse{
            Error: fmt.Sprintf("invalid movie ID format: %s", movieID),
        })
        return
    }

    // Fetch the movie record
    movie, err := h.Store.GetMovieByID(movieID)
    if err != nil {
        if errors.Is(err, sql.ErrNoRows) {
            c.JSON(http.StatusNotFound, models.ErrorResponse{
                Error: fmt.Sprintf("movie not found: %s", movieID),
            })
            return
        }
        c.JSON(http.StatusInternalServerError, models.ErrorResponse{
            Error: "failed to fetch movie",
        })
        return
    }

    // Fetch the cast
    cast, err := h.Store.GetMovieCast(movieID)
    if err != nil {
        c.JSON(http.StatusInternalServerError, models.ErrorResponse{
            Error: "failed to fetch cast",
        })
        return
    }

    c.JSON(http.StatusOK, models.CastResponse{
        Movie: movie,
        Cast:  cast,
    })
}
```

---

## Part 2: Test the Endpoint

```bash
# Footloose cast (Kevin Bacon's first major film)
curl -s "http://localhost:8080/api/movie/tt0087277/cast" | python -m json.tool

# Movie not found
curl -s "http://localhost:8080/api/movie/tt9999999/cast"
# Expected: {"error":"movie not found: tt9999999"}

# Invalid format
curl -s "http://localhost:8080/api/movie/NOTANID/cast"
# Expected: {"error":"invalid movie ID format: NOTANID"}
```

---

## Part 3: Trace a Connection Manually

With the two endpoints working, you can now manually trace a Kevin Bacon connection:

```bash
# Step 1: Kevin Bacon's filmography
curl -s localhost:8080/api/actor/nm0000102/movies | python -m json.tool
# Find "A Few Good Men" → tt0104257

# Step 2: A Few Good Men cast
curl -s localhost:8080/api/movie/tt0104257/cast | python -m json.tool
# Find Tom Cruise → nm0000129

# Step 3: Tom Cruise's movies
curl -s localhost:8080/api/actor/nm0000129/movies | python -m json.tool
# Find a movie shared with your target actor
```

This is exactly what the Vue and Flutter frontends will automate as a UI.

---

## Part 4: The Pattern Is the Same Every Time

Notice that `GetMovieCast` is structurally identical to `GetActorMovies`:
1. Extract and validate the ID from the path
2. Query the primary record (movie/actor)
3. Handle not-found vs server-error
4. Query the related records (cast/movies)
5. Return the combined response

This pattern repeats throughout REST APIs. Once you recognise it, you can
implement new endpoints quickly.

---

## Concepts Learned

- **Consistent handler pattern** — validate → fetch primary → fetch related → respond
- **`isValidTitleID`** — IMDb title IDs start with `tt`
- **Manual chain tracing with curl** — verify the API works end-to-end before building UI

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `curl localhost:8080/api/movie/tt0087277/cast` returns Footloose cast
- [ ] `curl localhost:8080/api/movie/tt9999999/cast` returns a 404 JSON error
- [ ] You can manually trace Kevin Bacon → (shared movie) → another actor using only curl
- [ ] `go build ./...` compiles cleanly

---

## Up Next

Session 7: `POST /api/game/complete` — validate the player's submitted chain.
