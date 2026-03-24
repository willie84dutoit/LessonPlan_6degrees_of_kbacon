# Phase 3 — Session 3: Database Layer
**Estimated time: 1.5 hours**

---

## Today's Objective

Write `db/db.go` — the complete database access layer. All SQL lives here.
Handlers will call these functions; handlers never write SQL directly.

---

## Part 1: Open the Database

```go
package db

import (
    "database/sql"
    "fmt"

    "bacon-api/models"
    _ "modernc.org/sqlite"
)

// Store wraps the database connection
type Store struct {
    db *sql.DB
}

// New opens movies.db and returns a Store
func New(path string) (*Store, error) {
    db, err := sql.Open("sqlite", path)
    if err != nil {
        return nil, fmt.Errorf("db.New: %w", err)
    }
    if err := db.Ping(); err != nil {
        return nil, fmt.Errorf("db.Ping: %w", err)
    }

    // Keep a small connection pool — SQLite is single-writer
    db.SetMaxOpenConns(1)
    db.SetMaxIdleConns(1)

    return &Store{db: db}, nil
}

// Close releases the database connection
func (s *Store) Close() error {
    return s.db.Close()
}
```

---

## Part 2: Actor Queries

```go
// GetActorByID fetches one actor. Returns sql.ErrNoRows if not found.
func (s *Store) GetActorByID(id string) (models.Actor, error) {
    var a models.Actor
    err := s.db.QueryRow(
        `SELECT a.imdb_id, a.name, COALESCE(bn.degree, -1)
         FROM actors a
         LEFT JOIN bacon_numbers bn ON a.imdb_id = bn.actor_id
         WHERE a.imdb_id = ?`,
        id,
    ).Scan(&a.ID, &a.Name, &a.BaconNumber)
    if err != nil {
        return models.Actor{}, fmt.Errorf("GetActorByID %s: %w", id, err)
    }
    return a, nil
}

// SearchActorsByName returns up to 10 actors whose name contains the query
func (s *Store) SearchActorsByName(name string) ([]models.Actor, error) {
    rows, err := s.db.Query(
        `SELECT a.imdb_id, a.name, COALESCE(bn.degree, -1)
         FROM actors a
         LEFT JOIN bacon_numbers bn ON a.imdb_id = bn.actor_id
         WHERE a.name LIKE ?
         ORDER BY a.name
         LIMIT 10`,
        "%"+name+"%",
    )
    if err != nil {
        return nil, fmt.Errorf("SearchActorsByName: %w", err)
    }
    defer rows.Close()

    var actors []models.Actor
    for rows.Next() {
        var a models.Actor
        if err := rows.Scan(&a.ID, &a.Name, &a.BaconNumber); err != nil {
            return nil, fmt.Errorf("scan: %w", err)
        }
        actors = append(actors, a)
    }
    return actors, rows.Err()
}

// GetRandomTarget returns a random actor with a Bacon number between 2 and 4.
// This ensures the game is neither trivial nor impossible.
func (s *Store) GetRandomTarget() (models.Actor, error) {
    var a models.Actor
    err := s.db.QueryRow(
        `SELECT a.imdb_id, a.name, bn.degree
         FROM actors a
         JOIN bacon_numbers bn ON a.imdb_id = bn.actor_id
         WHERE bn.degree BETWEEN 2 AND 4
         ORDER BY RANDOM()
         LIMIT 1`,
    ).Scan(&a.ID, &a.Name, &a.BaconNumber)
    if err != nil {
        return models.Actor{}, fmt.Errorf("GetRandomTarget: %w", err)
    }
    return a, nil
}
```

---

## Part 3: Movie Queries

```go
// GetMovieByID fetches one movie
func (s *Store) GetMovieByID(id string) (models.Movie, error) {
    var m models.Movie
    err := s.db.QueryRow(
        "SELECT imdb_id, title, year FROM movies WHERE imdb_id = ?",
        id,
    ).Scan(&m.ID, &m.Title, &m.Year)
    if err != nil {
        return models.Movie{}, fmt.Errorf("GetMovieByID %s: %w", id, err)
    }
    return m, nil
}

// GetActorMovies returns all movies for an actor, ordered by year
func (s *Store) GetActorMovies(actorID string) ([]models.Movie, error) {
    rows, err := s.db.Query(
        `SELECT m.imdb_id, m.title, m.year
         FROM movies m
         JOIN actor_movie am ON m.imdb_id = am.movie_id
         WHERE am.actor_id = ?
         ORDER BY m.year`,
        actorID,
    )
    if err != nil {
        return nil, fmt.Errorf("GetActorMovies: %w", err)
    }
    defer rows.Close()

    var movies []models.Movie
    for rows.Next() {
        var m models.Movie
        if err := rows.Scan(&m.ID, &m.Title, &m.Year); err != nil {
            return nil, err
        }
        movies = append(movies, m)
    }
    return movies, rows.Err()
}

// GetMovieCast returns all actors in a movie
func (s *Store) GetMovieCast(movieID string) ([]models.Actor, error) {
    rows, err := s.db.Query(
        `SELECT a.imdb_id, a.name, COALESCE(bn.degree, -1)
         FROM actors a
         JOIN actor_movie am ON a.imdb_id = am.actor_id
         LEFT JOIN bacon_numbers bn ON a.imdb_id = bn.actor_id
         WHERE am.movie_id = ?
         ORDER BY a.name`,
        movieID,
    )
    if err != nil {
        return nil, fmt.Errorf("GetMovieCast: %w", err)
    }
    defer rows.Close()

    var cast []models.Actor
    for rows.Next() {
        var a models.Actor
        if err := rows.Scan(&a.ID, &a.Name, &a.BaconNumber); err != nil {
            return nil, err
        }
        cast = append(cast, a)
    }
    return cast, rows.Err()
}
```

---

## Part 4: Chain Validation Query

```go
// ActorAppearedInMovie returns true if the actor-movie link exists in actor_movie
func (s *Store) ActorAppearedInMovie(actorID, movieID string) (bool, error) {
    var count int
    err := s.db.QueryRow(
        "SELECT COUNT(*) FROM actor_movie WHERE actor_id = ? AND movie_id = ?",
        actorID, movieID,
    ).Scan(&count)
    if err != nil {
        return false, fmt.Errorf("ActorAppearedInMovie: %w", err)
    }
    return count > 0, nil
}
```

---

## Part 5: Wire the Store Into the Application

Update `main.go` to open the database and pass the store to the router:

```go
package main

import (
    "bacon-api/db"
    "bacon-api/routes"
    "log"
    "os"
)

func main() {
    dbPath := os.Getenv("DB_PATH")
    if dbPath == "" {
        dbPath = "../data/movies.db" // default relative path
    }

    store, err := db.New(dbPath)
    if err != nil {
        log.Fatal("database:", err)
    }
    defer store.Close()

    r := routes.SetupRouter(store)

    log.Println("Server running on :8080")
    if err := r.Run(":8080"); err != nil {
        log.Fatal("server:", err)
    }
}
```

Update `routes/routes.go` to accept the store:

```go
func SetupRouter(store *db.Store) *gin.Engine {
    r := gin.Default()
    r.GET("/health", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"status": "ok"})
    })
    // handlers will be added in sessions 4–7
    return r
}
```

---

## Concepts Learned

- **`db.Store` struct** — wraps `*sql.DB`; all query methods live on it
- **`db.SetMaxOpenConns(1)`** — SQLite is single-writer; one connection avoids "database is locked"
- **`COALESCE(bn.degree, -1)`** — return -1 if no Bacon number exists instead of NULL
- **`ORDER BY RANDOM()`** — SQLite's random row selection (fine for small result sets)
- **`LEFT JOIN`** — actors without a Bacon number still appear in results
- **`DB_PATH` env var** — configure the path without recompiling

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `db/db.go` compiles without errors
- [ ] `go run .` starts the server successfully with `movies.db` reachable
- [ ] You can call `store.GetActorByID("nm0000102")` and get Kevin Bacon's record
- [ ] You can explain why `db.SetMaxOpenConns(1)` matters for SQLite
- [ ] All SQL uses `?` placeholders — no string-formatted SQL

---

## Up Next

Session 4: `GET /api/game/start` — the first real game endpoint.
