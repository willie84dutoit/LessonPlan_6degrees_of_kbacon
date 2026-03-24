# Phase 2 — Session 6: JSON
**Estimated time: 1 hour**

---

## Today's Objective

Learn to convert Go structs to JSON strings and JSON strings back to Go structs.
This is the foundation of every API response your backend will produce.

---

## Background

The API you will build communicates over HTTP using JSON. The Vue frontend and
Flutter mobile app will send and receive JSON. Go's standard library provides
`encoding/json` — no third-party packages needed.

Two key operations:
- **Marshal** — Go struct → JSON string (for API responses)
- **Unmarshal** — JSON string → Go struct (for reading API request bodies)

---

## Part 1: Marshal — Struct to JSON

```go
package main

import (
    "encoding/json"
    "fmt"
)

type Actor struct {
    ID          string `json:"id"`
    Name        string `json:"name"`
    BaconNumber int    `json:"bacon_number"`
}

func main() {
    actor := Actor{
        ID:          "nm0000102",
        Name:        "Kevin Bacon",
        BaconNumber: 0,
    }

    // Marshal to JSON bytes
    data, err := json.Marshal(actor)
    if err != nil {
        fmt.Println("error:", err)
        return
    }

    fmt.Println(string(data))
    // Output: {"id":"nm0000102","name":"Kevin Bacon","bacon_number":0}
}
```

### Struct Tags

The backtick annotations `json:"name"` are **struct tags**. They tell `encoding/json`
what key name to use in the JSON output. Without tags, Go uses the exact field name
(e.g., `BaconNumber` → `"BaconNumber"`). API conventions use snake_case, so always
add tags.

Useful tag options:
```go
type Response struct {
    ID       string  `json:"id"`                 // rename field
    Internal string  `json:"-"`                  // exclude from JSON entirely
    Optional *string `json:"nickname,omitempty"` // omit if nil/zero value
}
```

---

## Part 2: Unmarshal — JSON to Struct

```go
type GameStartRequest struct {
    TargetActorName string `json:"target_actor_name"`
}

func main() {
    body := `{"target_actor_name": "Chuck Norris"}`

    var req GameStartRequest
    err := json.Unmarshal([]byte(body), &req)  // note: pass a pointer
    if err != nil {
        fmt.Println("error:", err)
        return
    }

    fmt.Println("Target:", req.TargetActorName)
    // Output: Target: Chuck Norris
}
```

---

## Part 3: Nested Structs and Slices

Real API responses contain nesting and lists:

```go
type Movie struct {
    ID    string `json:"id"`
    Title string `json:"title"`
    Year  int    `json:"year"`
}

type ActorWithFilmography struct {
    ID     string  `json:"id"`
    Name   string  `json:"name"`
    Movies []Movie `json:"movies"`
}

func main() {
    kb := ActorWithFilmography{
        ID:   "nm0000102",
        Name: "Kevin Bacon",
        Movies: []Movie{
            {ID: "tt0087277", Title: "Footloose", Year: 1984},
            {ID: "tt0102138", Title: "JFK", Year: 1991},
        },
    }

    data, _ := json.MarshalIndent(kb, "", "  ") // pretty-print
    fmt.Println(string(data))
}
```

Output:
```json
{
  "id": "nm0000102",
  "name": "Kevin Bacon",
  "movies": [
    {"id": "tt0087277", "title": "Footloose", "year": 1984},
    {"id": "tt0102138", "title": "JFK", "year": 1991}
  ]
}
```

---

## Part 4: Writing JSON Directly to an HTTP Response

In your API handler you will use `json.NewEncoder` to write JSON directly to the
response without an intermediate string allocation:

```go
import (
    "encoding/json"
    "net/http"
)

func healthHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusOK)

    response := map[string]string{"status": "ok"}
    json.NewEncoder(w).Encode(response)
}
```

---

## Part 5: Define the Game's API Structs

Create a file `models.go` and define all the structs your API will use. This is a
design exercise — you are specifying your API contract before building it:

```go
// models.go
package main

// Actor is the JSON representation of a person in the database
type Actor struct {
    ID          string `json:"id"`
    Name        string `json:"name"`
    BaconNumber int    `json:"bacon_number"`
}

// Movie is the JSON representation of a film in the database
type Movie struct {
    ID    string `json:"id"`
    Title string `json:"title"`
    Year  int    `json:"year"`
}

// GameStartResponse is sent when the player starts a new game
type GameStartResponse struct {
    GameID      string `json:"game_id"`
    StartActor  Actor  `json:"start_actor"`  // Always Kevin Bacon
    TargetActor Actor  `json:"target_actor"`
}

// GameCompleteRequest is the body the client sends when finishing
type GameCompleteRequest struct {
    GameID string   `json:"game_id"`
    Chain  []string `json:"chain"` // alternating actor/movie IDs
}

// GameCompleteResponse validates a completed chain
type GameCompleteResponse struct {
    Valid   bool   `json:"valid"`
    Degrees int    `json:"degrees"`
    Message string `json:"message"`
}
```

---

## Part 6: Exercise

1. Create `models.go` with the structs above.
2. Write `main.go` that:
   - Creates a `GameStartResponse` with Kevin Bacon as start, Chuck Norris as target
   - Marshals it to an indented JSON string and prints it
   - Unmarshals it back into a new `GameStartResponse` variable
   - Prints `roundTrip.TargetActor.Name` (should print "Chuck Norris")

---

## Concepts Learned

- **`json.Marshal()`** — struct → `[]byte` JSON
- **`json.Unmarshal()`** — `[]byte` JSON → struct (always pass a pointer)
- **Struct tags** — `json:"key_name"` controls the JSON key name
- **`omitempty`** — omit zero-value fields from output
- **`json:"-"`** — exclude a field from JSON entirely
- **`json.MarshalIndent()`** — pretty-printed JSON for debugging
- **`json.NewEncoder(w).Encode()`** — write JSON directly to a writer

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `models.go` exists with all five structs correctly tagged
- [ ] The round-trip exercise compiles and prints "Chuck Norris"
- [ ] You can explain what `omitempty` does and when to use it
- [ ] You know the difference between `json.Marshal` and `json.NewEncoder`
- [ ] All JSON keys in your output are `snake_case` (not `CamelCase`)

---

## Up Next

Session 7: HTTP Server Basics — serve your first JSON endpoint with Go's `net/http`.
