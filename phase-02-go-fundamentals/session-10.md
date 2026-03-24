# Phase 2 — Session 10: Mini Project — Actor Lookup CLI
**Estimated time: 1.5 hours**

---

## Today's Objective

Combine everything from Phase 2 into one complete, working program:
a CLI tool that accepts an actor's name, looks them up in `movies.db`,
and prints their Bacon number and the full connection path.

---

## What You Are Building

```
$ go run main.go "Chuck Norris"

Searching for: Chuck Norris
Found: Chuck Norris (nm0001567)

Bacon Number: 2

Connection path:
  Kevin Bacon  ──[Animal House (1978)]──  (not this one)

  Kevin Bacon
    ↓  A Few Good Men (1992)
  Tom Cruise
    ↓  Code of Silence (1985)
  Chuck Norris

Degrees of separation: 2
```

---

## Architecture

```
main.go
├── main()              — parse CLI arg, orchestrate
├── models.go           — Actor, Movie, BaconResult structs
├── db.go               — openDB(), getActorByName(), getBaconResult()
└── printer.go          — printPath()
```

Split the code across files. All in the same `package main`.
This is practice for the larger backend structure in Phase 3.

---

## Part 1: `models.go`

```go
package main

type Actor struct {
    ID          string
    Name        string
    BaconNumber int
}

type Movie struct {
    ID    string
    Title string
    Year  int
}

// BaconResult stores one row from the bacon_numbers table
type BaconResult struct {
    ActorID string
    Degree  int
    PathJSON string // JSON-encoded list of IDs, e.g. ["nm0000102","tt0087277","nm0000102"]
}
```

---

## Part 2: `db.go`

```go
package main

import (
    "database/sql"
    "fmt"

    _ "modernc.org/sqlite"
)

func openDB(path string) (*sql.DB, error) {
    db, err := sql.Open("sqlite", path)
    if err != nil {
        return nil, fmt.Errorf("openDB: %w", err)
    }
    if err := db.Ping(); err != nil {
        return nil, fmt.Errorf("openDB ping: %w", err)
    }
    return db, nil
}

func getActorByName(db *sql.DB, name string) (Actor, error) {
    var a Actor
    err := db.QueryRow(
        "SELECT imdb_id, name FROM actors WHERE name LIKE ? LIMIT 1",
        "%"+name+"%",
    ).Scan(&a.ID, &a.Name)
    if err == sql.ErrNoRows {
        return Actor{}, fmt.Errorf("actor not found: %q", name)
    }
    if err != nil {
        return Actor{}, fmt.Errorf("getActorByName: %w", err)
    }
    return a, nil
}

func getBaconResult(db *sql.DB, actorID string) (BaconResult, error) {
    var b BaconResult
    err := db.QueryRow(
        "SELECT actor_id, degree, path FROM bacon_numbers WHERE actor_id = ?",
        actorID,
    ).Scan(&b.ActorID, &b.Degree, &b.PathJSON)
    if err == sql.ErrNoRows {
        return BaconResult{}, fmt.Errorf("no Bacon number for %s", actorID)
    }
    if err != nil {
        return BaconResult{}, fmt.Errorf("getBaconResult: %w", err)
    }
    return b, nil
}

func getActorByID(db *sql.DB, id string) (Actor, error) {
    var a Actor
    err := db.QueryRow(
        "SELECT imdb_id, name FROM actors WHERE imdb_id = ?",
        id,
    ).Scan(&a.ID, &a.Name)
    if err == sql.ErrNoRows {
        return Actor{}, fmt.Errorf("actor not found: %s", id)
    }
    return a, err
}

func getMovieByID(db *sql.DB, id string) (Movie, error) {
    var m Movie
    err := db.QueryRow(
        "SELECT imdb_id, title, year FROM movies WHERE imdb_id = ?",
        id,
    ).Scan(&m.ID, &m.Title, &m.Year)
    if err == sql.ErrNoRows {
        return Movie{}, fmt.Errorf("movie not found: %s", id)
    }
    return m, err
}
```

---

## Part 3: `printer.go`

```go
package main

import (
    "database/sql"
    "encoding/json"
    "fmt"
)

func printPath(db *sql.DB, pathJSON string) error {
    // Decode the JSON array of alternating actor/movie IDs
    var ids []string
    if err := json.Unmarshal([]byte(pathJSON), &ids); err != nil {
        return fmt.Errorf("parse path: %w", err)
    }

    // IDs alternate: actor, movie, actor, movie, ..., actor
    // Even indices (0, 2, 4...) = actor IDs
    // Odd indices (1, 3, 5...) = movie IDs
    for i, id := range ids {
        if i%2 == 0 {
            // Actor
            actor, err := getActorByID(db, id)
            if err != nil {
                fmt.Printf("  [unknown actor: %s]\n", id)
                continue
            }
            fmt.Printf("  %s\n", actor.Name)
        } else {
            // Movie
            movie, err := getMovieByID(db, id)
            if err != nil {
                fmt.Printf("    ↓  [unknown movie: %s]\n", id)
                continue
            }
            fmt.Printf("    ↓  %s (%d)\n", movie.Title, movie.Year)
        }
    }
    return nil
}
```

---

## Part 4: `main.go`

```go
package main

import (
    "fmt"
    "log"
    "os"
)

func main() {
    if len(os.Args) < 2 {
        fmt.Println("Usage: go run . \"Actor Name\"")
        os.Exit(1)
    }

    actorName := os.Args[1]
    fmt.Printf("Searching for: %s\n\n", actorName)

    db, err := openDB("./movies.db")
    if err != nil {
        log.Fatal(err)
    }
    defer db.Close()

    // Find actor
    actor, err := getActorByName(db, actorName)
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("Found: %s (%s)\n\n", actor.Name, actor.ID)

    // Get Bacon result
    result, err := getBaconResult(db, actor.ID)
    if err != nil {
        log.Fatal(err)
    }

    fmt.Printf("Bacon Number: %d\n\n", result.Degree)
    fmt.Println("Connection path:")

    if err := printPath(db, result.PathJSON); err != nil {
        log.Fatal(err)
    }
}
```

---

## Part 5: Run and Test

```bash
# In the directory with your .go files and movies.db
go run . "Chuck Norris"
go run . "Tom Hanks"
go run . "Meryl Streep"

# Build a binary
go build -o bacon-lookup .
./bacon-lookup "Julia Roberts"
```

---

## Git Tag

When the CLI works correctly:

```bash
git add .
git commit -m "phase-02: Go fundamentals complete — actor lookup CLI"
git tag v0.2-go-basics
```

---

## Concepts Practiced

- **Splitting code across files** — all `package main`, no imports between them
- **`os.Args`** — reading command-line arguments
- **Combining structs, errors, JSON, SQL** — all Phase 2 skills in one program
- **`encoding/json.Unmarshal`** on the path array stored in the database
- **Structured output** — clean, readable terminal printing

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `go run . "Chuck Norris"` prints degree 2 and a valid path
- [ ] `go run . "Tom Hanks"` prints a valid path
- [ ] An unknown name prints `actor not found` rather than crashing
- [ ] Code is split across at least 3 files (`main.go`, `db.go`, one more)
- [ ] Git tag `v0.2-go-basics` exists on the repository

---

## Phase 2 Complete

You now know enough Go to build a production API. Phase 3 wires everything
together into a real HTTP server using Gin, serving the game data from `movies.db`.
