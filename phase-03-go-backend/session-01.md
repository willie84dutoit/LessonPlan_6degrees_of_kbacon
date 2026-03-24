# Phase 3 — Session 1: Project Scaffold + Health Endpoint
**Estimated time: 1 hour**

---

## Today's Objective

Bootstrap the `backend/` Go project with proper package structure, install Gin,
and build a health endpoint that proves the server is running.

---

## Part 1: Create the Project

```bash
# From your project root
mkdir backend
cd backend
go mod init bacon-api
go get github.com/gin-gonic/gin
go get modernc.org/sqlite
```

---

## Part 2: Create the Folder Structure

```
backend/
├── main.go
├── go.mod
├── go.sum
├── models/
│   └── models.go
├── db/
│   └── db.go
├── handlers/
│   ├── game.go
│   └── actor.go
├── middleware/
│   └── middleware.go
└── routes/
    └── routes.go
```

Create the directories now (they can be empty, Go requires at least one `.go` file
in each directory you import):

```bash
mkdir models db handlers middleware routes
```

---

## Part 3: `main.go`

```go
package main

import (
    "bacon-api/routes"
    "log"
)

func main() {
    r := routes.SetupRouter()

    log.Println("Starting server on :8080")
    if err := r.Run(":8080"); err != nil {
        log.Fatal("server error:", err)
    }
}
```

---

## Part 4: `routes/routes.go`

```go
package routes

import (
    "net/http"

    "github.com/gin-gonic/gin"
)

func SetupRouter() *gin.Engine {
    r := gin.Default()

    // Health check — no authentication, no database
    r.GET("/health", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"status": "ok"})
    })

    // API group — all game routes will go inside here
    api := r.Group("/api")
    {
        api.GET("/ping", func(c *gin.Context) {
            c.JSON(http.StatusOK, gin.H{"message": "pong"})
        })
    }

    return r
}
```

---

## Part 5: Verify It Works

```bash
# In the backend/ directory
go run .
```

In another terminal:

```bash
curl http://localhost:8080/health
# Expected: {"status":"ok"}

curl http://localhost:8080/api/ping
# Expected: {"message":"pong"}
```

Gin prints each request to the console as it comes in. You should see:
```
[GIN] 200 | GET /health
[GIN] 200 | GET /api/ping
```

---

## Part 6: Understanding `go.mod`

Open `go.mod`. It defines your module name and dependencies:

```
module bacon-api

go 1.21

require (
    github.com/gin-gonic/gin v1.9.x
    modernc.org/sqlite v1.x.x
)
```

The module name `bacon-api` is why your import paths look like
`"bacon-api/routes"` — not relative paths.

---

## Concepts Learned

- **Go modules** — `go mod init` creates `go.mod`; `go get` adds dependencies
- **Package structure** — each subdirectory is a package; import by module path
- **`gin.Default()`** — router with built-in request logging and panic recovery
- **`r.Group("/api")`** — prefix all routes inside the group with `/api`
- **Module-based imports** — `"bacon-api/routes"` not `"./routes"`

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `go run .` starts without errors
- [ ] `curl localhost:8080/health` returns `{"status":"ok"}`
- [ ] `curl localhost:8080/api/ping` returns `{"message":"pong"}`
- [ ] `go.mod` correctly lists Gin and sqlite as dependencies
- [ ] Folder structure matches the diagram above (even if most files are empty stubs)

---

## Up Next

Session 2: Define the response models for actors, movies, and game events.
