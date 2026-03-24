# Phase 3 — Session 7: POST /api/game/complete
**Estimated time: 1.5 hours**

---

## Today's Objective

Implement the chain-validation endpoint. When the player believes they have
connected Kevin Bacon to the target actor, they submit their chain and the
server verifies every link is real.

---

## The Endpoint

```
POST /api/game/complete
Content-Type: application/json

Request body:
{
  "chain": ["nm0000102", "tt0087277", "nm0001567"]
}

Response 200 (valid chain):
{
  "valid": true,
  "degrees": 1,
  "message": "Correct! You connected Kevin Bacon to Chuck Norris in 1 degree."
}

Response 200 (invalid chain):
{
  "valid": false,
  "degrees": 0,
  "message": "Invalid: Chuck Norris did not appear in Footloose."
}

Response 400 (bad request):
{"error": "chain must start with Kevin Bacon's ID"}
```

---

## Part 1: Validation Rules

A valid chain must satisfy ALL of these:

1. The chain list must have at least 3 elements
2. Length must be odd: 3, 5, 7, ... (actor, movie, actor, movie, ..., actor)
3. First element must be Kevin Bacon (`nm0000102`)
4. All even-index elements must be valid person IDs (`nmXXX...`)
5. All odd-index elements must be valid title IDs (`ttXXX...`)
6. Each actor-movie pair must exist in the `actor_movie` table

The number of **degrees** = (len(chain) - 1) / 2

---

## Part 2: Add `CompleteGame` to `handlers/game.go`

```go
// CompleteGame handles POST /api/game/complete
func (h *GameHandler) CompleteGame(c *gin.Context) {
    var req models.GameCompleteRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, models.ErrorResponse{
            Error: "invalid request body: " + err.Error(),
        })
        return
    }

    chain := req.Chain

    // Rule 1: minimum length
    if len(chain) < 3 {
        c.JSON(http.StatusBadRequest, models.ErrorResponse{
            Error: "chain must contain at least 3 elements",
        })
        return
    }

    // Rule 2: must be odd length
    if len(chain)%2 == 0 {
        c.JSON(http.StatusBadRequest, models.ErrorResponse{
            Error: "chain length must be odd (actor, movie, actor, ...)",
        })
        return
    }

    // Rule 3: must start with Kevin Bacon
    if chain[0] != kevinBaconID {
        c.JSON(http.StatusBadRequest, models.ErrorResponse{
            Error: "chain must start with Kevin Bacon's ID (nm0000102)",
        })
        return
    }

    // Rule 4 & 5: validate ID formats
    for i, id := range chain {
        if i%2 == 0 { // actor position
            if !isValidPersonID(id) {
                c.JSON(http.StatusBadRequest, models.ErrorResponse{
                    Error: fmt.Sprintf("invalid person ID at position %d: %s", i, id),
                })
                return
            }
        } else { // movie position
            if !isValidTitleID(id) {
                c.JSON(http.StatusBadRequest, models.ErrorResponse{
                    Error: fmt.Sprintf("invalid title ID at position %d: %s", i, id),
                })
                return
            }
        }
    }

    // Rule 6: verify each actor-movie link
    for i := 0; i < len(chain)-1; i += 2 {
        actorID := chain[i]
        movieID := chain[i+1]

        appeared, err := h.Store.ActorAppearedInMovie(actorID, movieID)
        if err != nil {
            c.JSON(http.StatusInternalServerError, models.ErrorResponse{
                Error: "failed to verify chain",
            })
            return
        }

        if !appeared {
            // Fetch names for a human-readable error message
            actorName := actorID
            movieTitle := movieID
            if a, err := h.Store.GetActorByID(actorID); err == nil {
                actorName = a.Name
            }
            if m, err := h.Store.GetMovieByID(movieID); err == nil {
                movieTitle = m.Title
            }

            c.JSON(http.StatusOK, models.GameCompleteResponse{
                Valid:    false,
                Degrees:  0,
                Message: fmt.Sprintf("Invalid: %s did not appear in %s.", actorName, movieTitle),
            })
            return
        }
    }

    // All links verified — compute degrees
    degrees := (len(chain) - 1) / 2

    // Get the final actor's name for the success message
    lastActorID := chain[len(chain)-1]
    targetName := lastActorID
    if a, err := h.Store.GetActorByID(lastActorID); err == nil {
        targetName = a.Name
    }

    c.JSON(http.StatusOK, models.GameCompleteResponse{
        Valid:    true,
        Degrees:  degrees,
        Message: fmt.Sprintf("Correct! You connected Kevin Bacon to %s in %d degree(s).", targetName, degrees),
    })
}
```

---

## Part 3: Register the Route

Add to `routes/routes.go` inside the `game` group:

```go
game.GET("/start",    gameHandler.StartGame)
game.POST("/complete", gameHandler.CompleteGame)
```

---

## Part 4: Test the Endpoint

```bash
# Valid 1-degree chain (Kevin Bacon → Footloose → Kevin Bacon... not useful)
# Let's use a real 2-degree chain:
# Kevin Bacon → A Few Good Men → Tom Cruise
# First verify the IDs from your db, then:

curl -s -X POST http://localhost:8080/api/game/complete \
  -H "Content-Type: application/json" \
  -d '{"chain":["nm0000102","tt0104257","nm0000129"]}' \
  | python -m json.tool

# Chain that starts with wrong actor
curl -s -X POST http://localhost:8080/api/game/complete \
  -H "Content-Type: application/json" \
  -d '{"chain":["nm9999999","tt0087277","nm0000102"]}' \
  | python -m json.tool

# Chain with false link (Kevin Bacon was NOT in The Matrix)
curl -s -X POST http://localhost:8080/api/game/complete \
  -H "Content-Type: application/json" \
  -d '{"chain":["nm0000102","tt0133093","nm0000206"]}' \
  | python -m json.tool
```

---

## Concepts Learned

- **`c.ShouldBindJSON(&req)`** — parse and validate the request body against the struct
- **Chain validation algorithm** — sequential rule checking with early return on failure
- **`i += 2` stepping** — iterate over every other element in the chain slice
- **Human-readable error messages** — look up names before returning `valid: false`
- **HTTP 200 for both "valid" and "invalid"** — the request succeeded; the game result is in the body

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] A valid Kevin Bacon chain returns `"valid": true` with correct degree count
- [ ] A chain starting with the wrong actor returns a 400 error
- [ ] A chain with a false link returns `"valid": false` with a clear explanation
- [ ] An empty body returns a 400 error
- [ ] You can explain why valid=false still returns HTTP 200

---

## Up Next

Session 8: Middleware — add CORS headers and an error-recovery middleware so the
server never crashes on unexpected panics.
