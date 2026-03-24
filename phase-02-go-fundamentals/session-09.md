# Phase 2 — Session 9: Reading SQLite from Go
**Estimated time: 1 hour**

---

## Today's Objective

Connect your Go program to `movies.db` and query actor and movie data.
By the end of this session your Go code will print Kevin Bacon's filmography
by reading directly from the SQLite database you built in Phase 1.

---

## Why `modernc.org/sqlite`

Go's `database/sql` package defines the interface for all database drivers.
The driver handles the actual database communication. For SQLite there are two
common drivers:

| Driver | CGO required? | Recommendation |
|---------|--------------|----------------|
| `mattn/go-sqlite3` | Yes — needs a C compiler | Harder to set up on Windows |
| `modernc.org/sqlite` | No — pure Go | Use this one |

`modernc.org/sqlite` is a pure-Go port. It works on Windows, Mac, and Linux
without installing any C toolchain.

---

## Part 1: Install the Driver

```bash
go get modernc.org/sqlite
```

---

## Part 2: Open the Database

```go
package main

import (
    "database/sql"
    "fmt"
    "log"

    _ "modernc.org/sqlite" // blank import registers the driver
)

func main() {
    // Open movies.db — file must exist at this path
    db, err := sql.Open("sqlite", "./movies.db")
    if err != nil {
        log.Fatal("open:", err)
    }
    defer db.Close()

    // Ping verifies the connection actually works
    if err := db.Ping(); err != nil {
        log.Fatal("ping:", err)
    }

    fmt.Println("Database connected")
}
```

The blank import `_ "modernc.org/sqlite"` registers the driver with `database/sql`.
You never call the driver package directly — only through `database/sql`.

---

## Part 3: Query a Single Row

```go
type Actor struct {
    ID   string
    Name string
}

func getActorByID(db *sql.DB, id string) (Actor, error) {
    var a Actor

    // Always use parameterised queries — never format SQL with string concatenation
    // The ? placeholder prevents SQL injection
    row := db.QueryRow(
        "SELECT imdb_id, name FROM actors WHERE imdb_id = ?",
        id,
    )

    err := row.Scan(&a.ID, &a.Name)
    if err == sql.ErrNoRows {
        return Actor{}, fmt.Errorf("actor not found: %s", id)
    }
    if err != nil {
        return Actor{}, fmt.Errorf("getActorByID: %w", err)
    }

    return a, nil
}
```

**Security note:** Always use `?` placeholders. Never do:
```go
// DANGEROUS — SQL injection vulnerability
db.QueryRow("SELECT * FROM actors WHERE name = '" + userInput + "'")

// CORRECT — parameterised query
db.QueryRow("SELECT * FROM actors WHERE name = ?", userInput)
```

---

## Part 4: Query Multiple Rows

```go
type Movie struct {
    ID    string
    Title string
    Year  int
}

func getFilmography(db *sql.DB, actorID string) ([]Movie, error) {
    rows, err := db.Query(`
        SELECT m.imdb_id, m.title, m.year
        FROM movies m
        JOIN actor_movie am ON m.imdb_id = am.movie_id
        WHERE am.actor_id = ?
        ORDER BY m.year
    `, actorID)
    if err != nil {
        return nil, fmt.Errorf("getFilmography: %w", err)
    }
    defer rows.Close() // always close rows when done

    var movies []Movie
    for rows.Next() {
        var m Movie
        if err := rows.Scan(&m.ID, &m.Title, &m.Year); err != nil {
            return nil, fmt.Errorf("scan: %w", err)
        }
        movies = append(movies, m)
    }

    // Check for errors that occurred during iteration
    if err := rows.Err(); err != nil {
        return nil, fmt.Errorf("rows.Err: %w", err)
    }

    return movies, nil
}
```

The pattern is always:
1. `db.Query(...)` → `rows`
2. `defer rows.Close()`
3. `for rows.Next()`
4. `rows.Scan(...)` on each row
5. `rows.Err()` check after the loop

---

## Part 5: Search Actors by Name

```go
func searchActorsByName(db *sql.DB, name string) ([]Actor, error) {
    // LIKE with % for partial match — case-insensitive in SQLite by default
    rows, err := db.Query(
        "SELECT imdb_id, name FROM actors WHERE name LIKE ? LIMIT 10",
        "%"+name+"%",
    )
    if err != nil {
        return nil, fmt.Errorf("searchActorsByName: %w", err)
    }
    defer rows.Close()

    var actors []Actor
    for rows.Next() {
        var a Actor
        if err := rows.Scan(&a.ID, &a.Name); err != nil {
            return nil, err
        }
        actors = append(actors, a)
    }
    return actors, rows.Err()
}
```

---

## Part 6: Exercise — Kevin Bacon's Filmography

Write a complete program that:

1. Opens `movies.db`
2. Calls `getActorByID(db, "nm0000102")` for Kevin Bacon
3. Calls `getFilmography(db, "nm0000102")` for his movies
4. Prints the actor's name followed by their filmography, one movie per line

Expected output:
```
Kevin Bacon
  1978  Animal House
  1982  Diner
  1984  Footloose
  1986  Quicksilver
  ...
```

---

## Concepts Learned

- **`database/sql`** — Go's standard database interface
- **`modernc.org/sqlite`** — pure-Go SQLite driver (no CGO required)
- **`sql.Open()`** — open a database handle (does not connect yet)
- **`db.Ping()`** — verify the connection actually works
- **`db.QueryRow()`** — execute a query expected to return one row
- **`row.Scan()`** — read column values into Go variables
- **`sql.ErrNoRows`** — sentinel error: the query returned zero rows
- **`db.Query()`** — execute a query returning multiple rows
- **`rows.Close()`** — always defer this to avoid resource leaks
- **`rows.Err()`** — check for errors after the loop
- **Parameterised queries** — mandatory; prevents SQL injection

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `go get modernc.org/sqlite` succeeds
- [ ] The program connects to `movies.db` without error
- [ ] Kevin Bacon's filmography prints correctly, ordered by year
- [ ] You always use `?` placeholders — no string-concatenated SQL anywhere
- [ ] You can explain why `defer rows.Close()` is necessary

---

## Up Next

Session 10: Mini Project — combine all Phase 2 skills into a CLI tool that
looks up any actor and prints their Bacon number and connection path.
