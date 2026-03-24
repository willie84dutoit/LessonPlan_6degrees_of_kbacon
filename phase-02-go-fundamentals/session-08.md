# Phase 2 — Session 8: URL Path Parameters + Gin Preview
**Estimated time: 1 hour**

---

## Today's Objective

Learn to extract path segments and query parameters from HTTP URLs, then
install Gin and understand why it replaces the manual `net/http` boilerplate.

---

## Part 1: Path Parameters with Standard `net/http`

The standard library does not parse `:id` style routes. You must do it manually:

```go
// URL: /actor/nm0000102
func actorHandler(w http.ResponseWriter, r *http.Request) {
    // r.URL.Path is "/actor/nm0000102"
    // Split by "/" and take the last segment
    parts := strings.Split(r.URL.Path, "/")
    // parts = ["", "actor", "nm0000102"]
    if len(parts) < 3 || parts[2] == "" {
        http.Error(w, "missing actor ID", http.StatusBadRequest)
        return
    }

    actorID := parts[2]
    // actorID = "nm0000102"
    writeJSON(w, http.StatusOK, map[string]string{"id": actorID})
}

func main() {
    http.HandleFunc("/actor/", actorHandler) // trailing slash = prefix match
    http.ListenAndServe(":8080", nil)
}
```

This is fragile. Real routing needs a framework.

---

## Part 2: Enter Gin

Gin is the most popular Go web framework. It handles:
- URL path parameters (`/actor/:id`)
- Request body decoding  
- Middleware (logging, CORS, auth)
- Grouped routes

Install it:

```bash
cd your-project
go mod init bacon-api
go get github.com/gin-gonic/gin
```

---

## Part 3: Gin Basics

```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default() // creates router with logging + recovery middleware

    // Path parameter: :id
    r.GET("/actor/:id", getActor)

    // Query parameter: /search?name=bacon
    r.GET("/search", searchActors)

    r.Run(":8080") // listen on port 8080
}

func getActor(c *gin.Context) {
    // Extract path parameter
    actorID := c.Param("id")

    // Gin's JSON response helper
    c.JSON(http.StatusOK, gin.H{
        "id":   actorID,
        "name": "Kevin Bacon",
    })
}

func searchActors(c *gin.Context) {
    // Extract query parameter (second arg is the default if missing)
    name := c.DefaultQuery("name", "")

    if name == "" {
        c.JSON(http.StatusBadRequest, gin.H{"error": "name is required"})
        return
    }

    c.JSON(http.StatusOK, gin.H{"searching_for": name})
}
```

---

## Part 4: Comparing net/http vs Gin

| Task | `net/http` | `gin` |
|------|-----------|-------|
| Path param `/actor/:id` | Manual string split | `c.Param("id")` |
| Query param `?name=foo` | `r.URL.Query().Get("name")` | `c.Query("name")` |
| JSON response | `json.NewEncoder(w).Encode(v)` | `c.JSON(status, v)` |
| JSON request body | `json.NewDecoder(r.Body).Decode(&v)` | `c.ShouldBindJSON(&v)` |
| Method check | `if r.Method != "GET" { ... }` | `r.GET(...)` |
| Route groups | Not built in | `api := r.Group("/api/v1")` |

Gin is a thin layer. Everything you learned about `net/http` still applies —
Gin is built on top of it.

---

## Part 5: Binding Request Bodies

When the client sends JSON in a POST request body, Gin can decode it automatically:

```go
type GameCompleteRequest struct {
    GameID string   `json:"game_id" binding:"required"`
    Chain  []string `json:"chain"   binding:"required,min=1"`
}

func completeGame(c *gin.Context) {
    var req GameCompleteRequest

    // ShouldBindJSON reads and parses the request body
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }

    // req.GameID and req.Chain are now populated
    c.JSON(http.StatusOK, gin.H{
        "game_id": req.GameID,
        "steps":   len(req.Chain),
    })
}
```

The `binding:"required"` tag makes Gin validate that the field is present.

---

## Part 6: Exercise — Convert to Gin

Convert the 3-route server you built in Session 7 to Gin:

1. Run `go mod init bacon-api` and `go get github.com/gin-gonic/gin`
2. Replace `http.HandleFunc` with `r.GET(...)`
3. Replace `writeJSON` with `c.JSON(...)`
4. Change `/actor` query-param route to `/actor/:id` path-param route
5. Test all routes with curl

---

## Concepts Learned

- **Path parameters** — `:id` in the route; read with `c.Param("id")`
- **Query parameters** — `?key=value` in the URL; read with `c.Query("key")`
- **`gin.Default()`** — creates a router with logging and panic recovery built in
- **`c.JSON(status, v)`** — write a JSON response in one call
- **`c.ShouldBindJSON(&v)`** — decode and validate a JSON request body
- **`binding:"required"`** — struct tag for Gin's input validation
- **Route groups** — `r.Group("/api")` to prefix multiple routes

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `go get github.com/gin-gonic/gin` succeeds and appears in `go.mod`
- [ ] `/actor/:id` route works — `curl localhost:8080/actor/nm0000102`
- [ ] `/search?name=bacon` route works
- [ ] You can explain the difference between a path param and a query param
- [ ] You can explain what `c.ShouldBindJSON` does vs `json.Unmarshal`

---

## Up Next

Session 9: Reading SQLite from Go — query `movies.db` using `modernc.org/sqlite`.
