# Phase 3 — Session 8: Middleware — CORS, Logging, Recovery
**Estimated time: 1 hour**

---

## Today's Objective

Add middleware to the API server. Middleware runs before (or after) every handler
and handles cross-cutting concerns: logging, error recovery, and CORS headers.

---

## What Is Middleware?

Middleware is a function that sits in the request-processing pipeline:

```
HTTP Request → [Logger MW] → [CORS MW] → [Recovery MW] → Handler → Response
```

Gin's `gin.Default()` already includes two middleware functions:
- `gin.Logger()` — prints request info to the console
- `gin.Recovery()` — catches panics and returns a 500 instead of crashing

You need to add CORS (Cross-Origin Resource Sharing) so the browser-hosted Vue
app can call the Go API on a different port.

---

## Why CORS Matters

When Vue (running at `localhost:5173`) makes a fetch request to the API
(`localhost:8080`), the browser blocks the request unless the API explicitly
allows it with CORS headers. Without CORS:

```
Access to fetch at 'http://localhost:8080/api/...' from origin
'http://localhost:5173' has been blocked by CORS policy.
```

The server must include:
```
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type
```

---

## Part 1: Install the Gin CORS Package

```bash
go get github.com/gin-contrib/cors
```

---

## Part 2: `middleware/middleware.go`

```go
package middleware

import (
    "net/http"
    "time"

    "github.com/gin-contrib/cors"
    "github.com/gin-gonic/gin"
)

// CORS returns a middleware that sets permissive CORS headers for development.
// In production you would restrict AllowOrigins to your actual domain.
func CORS() gin.HandlerFunc {
    return cors.New(cors.Config{
        AllowOrigins: []string{
            "http://localhost:5173", // Vite dev server
            "http://localhost:3000", // Alternative dev port
            "https://your-app.pages.dev", // Cloudflare Pages (replace later)
        },
        AllowMethods:     []string{"GET", "POST", "OPTIONS"},
        AllowHeaders:     []string{"Content-Type", "Authorization"},
        ExposeHeaders:    []string{"Content-Length"},
        AllowCredentials: false,
        MaxAge:           12 * time.Hour,
    })
}

// RequestLogger logs the method, path, status, and duration of each request.
// gin.Default() already includes this, but this version gives you control.
func RequestLogger() gin.HandlerFunc {
    return gin.LoggerWithFormatter(func(param gin.LogFormatterParams) string {
        return fmt.Sprintf("[%s] %s %s %d %s\n",
            param.TimeStamp.Format(time.RFC3339),
            param.Method,
            param.Path,
            param.StatusCode,
            param.Latency,
        )
    })
}
```

Add the missing `fmt` import to `middleware.go`:
```go
import (
    "fmt"
    "net/http"
    "time"
    ...
)
```

---

## Part 3: Apply Middleware in `routes/routes.go`

```go
package routes

import (
    "bacon-api/db"
    "bacon-api/handlers"
    "bacon-api/middleware"
    "net/http"

    "github.com/gin-gonic/gin"
)

func SetupRouter(store *db.Store) *gin.Engine {
    // Use gin.New() instead of gin.Default() so we control the middleware stack
    r := gin.New()

    // Apply middleware to ALL routes
    r.Use(gin.Recovery())       // catch panics
    r.Use(middleware.CORS())    // set CORS headers
    r.Use(gin.Logger())         // log every request

    r.GET("/health", func(c *gin.Context) {
        c.JSON(http.StatusOK, gin.H{"status": "ok"})
    })

    gameHandler  := &handlers.GameHandler{Store: store}
    actorHandler := &handlers.ActorHandler{Store: store}

    api := r.Group("/api")
    {
        game := api.Group("/game")
        {
            game.GET("/start",     gameHandler.StartGame)
            game.POST("/complete", gameHandler.CompleteGame)
        }

        api.GET("/actor/:id/movies", actorHandler.GetActorMovies)
        api.GET("/movie/:id/cast",   actorHandler.GetMovieCast)
    }

    return r
}
```

---

## Part 4: Test CORS Headers

```bash
# An OPTIONS preflight request (what the browser sends before a real request)
curl -v -X OPTIONS http://localhost:8080/api/game/start \
  -H "Origin: http://localhost:5173" \
  -H "Access-Control-Request-Method: GET"
```

You should see in the response headers:
```
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Methods: GET,POST,OPTIONS
```

---

## Part 5: Test Recovery Middleware

To prove the server survives a panic, temporarily add a panicking route and
confirm it returns a 500 rather than crashing the process:

```go
// Add this temporarily to routes for testing — remove it after
r.GET("/panic-test", func(c *gin.Context) {
    panic("test panic")
})
```

```bash
curl http://localhost:8080/panic-test
# Should return {"error":"Internal Server Error"} not crash the server
```

Remove the test route after verifying recovery works.

---

## Concepts Learned

- **Middleware** — functions that run for every request before or after the handler
- **`r.Use(mw)`** — register a middleware on the router
- **`gin.Recovery()`** — catches panics and returns 500 without crashing
- **CORS** — the browser's same-origin policy; headers must explicitly allow cross-origin requests
- **`gin.New()` vs `gin.Default()`** — `New()` gives you a blank router; `Default()` pre-adds Logger and Recovery
- **OPTIONS preflight** — browser sends OPTIONS before the real request to check CORS policy

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `go get github.com/gin-contrib/cors` succeeds
- [ ] A curl OPTIONS request to any endpoint returns CORS headers
- [ ] The panic-test route returns a 500 JSON response (not a crash)
- [ ] All existing endpoints still work after the middleware changes
- [ ] You can explain why a Vue dev server at port 5173 needs CORS headers

---

## Up Next

Session 9: Error handling polish — consistent error responses and edge-case testing.
