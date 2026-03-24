# Phase 2 — Session 7: HTTP Server Basics
**Estimated time: 1 hour**

---

## Today's Objective

Build a working JSON API server using only Go's standard library `net/http`.
By the end of this session you will have a server running on `localhost:8080`
that responds to HTTP requests with JSON.

---

## Background

Go's `net/http` package is powerful enough to build production servers — many
companies run it without any framework. You will learn it here to understand
what frameworks like Gin are doing underneath. Next session you will move to Gin.

HTTP fundamentals you need to know:
- **Request** — a message from client (browser/Vue/Flutter) to server
- **Response** — the server's reply: status code + headers + body
- **Handler** — a Go function that receives a request and writes a response
- **Route** — the URL pattern that maps to a handler

---

## Part 1: Your First HTTP Server

```go
package main

import (
    "encoding/json"
    "fmt"
    "net/http"
)

func main() {
    // Register a handler function for the path /hello
    http.HandleFunc("/hello", helloHandler)

    // Start the server — this blocks forever until you Ctrl+C
    fmt.Println("Server running on http://localhost:8080")
    err := http.ListenAndServe(":8080", nil)
    if err != nil {
        fmt.Println("Server error:", err)
    }
}

func helloHandler(w http.ResponseWriter, r *http.Request) {
    // w = ResponseWriter: you write the response to this
    // r = *Request: the incoming request (URL, headers, body, method)

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(map[string]string{"message": "Hello from Go"})
}
```

Run it: `go run main.go`

Test it in a new terminal: `curl http://localhost:8080/hello`

Expected output: `{"message":"Hello from Go"}`

---

## Part 2: HTTP Methods and Status Codes

```go
func actorHandler(w http.ResponseWriter, r *http.Request) {
    // Only allow GET requests
    if r.Method != http.MethodGet {
        http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
        return
    }

    // Set status code BEFORE writing the body
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusOK) // 200
    json.NewEncoder(w).Encode(map[string]string{"name": "Kevin Bacon"})
}
```

Common status codes you will use:
| Code | Constant | Meaning |
|------|----------|---------|
| 200  | `http.StatusOK` | Success |
| 201  | `http.StatusCreated` | Resource created |
| 400  | `http.StatusBadRequest` | Client sent bad data |
| 404  | `http.StatusNotFound` | Resource not found |
| 500  | `http.StatusInternalServerError` | Server bug |

---

## Part 3: Reading the Request

```go
func searchHandler(w http.ResponseWriter, r *http.Request) {
    w.Header().Set("Content-Type", "application/json")

    // Read a query parameter: /search?name=kevin+bacon
    name := r.URL.Query().Get("name")
    if name == "" {
        w.WriteHeader(http.StatusBadRequest)
        json.NewEncoder(w).Encode(map[string]string{"error": "name is required"})
        return
    }

    // Read a header
    contentType := r.Header.Get("Content-Type")
    fmt.Println("Content-Type:", contentType)

    json.NewEncoder(w).Encode(map[string]string{"searching_for": name})
}
```

Test: `curl "http://localhost:8080/search?name=kevin+bacon"`

---

## Part 4: A Helper to Write JSON Responses

Writing the header + encoder every time is repetitive. Create a helper:

```go
func writeJSON(w http.ResponseWriter, status int, v any) {
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(status)
    json.NewEncoder(w).Encode(v)
}

// Usage becomes clean:
func helloHandler(w http.ResponseWriter, r *http.Request) {
    writeJSON(w, http.StatusOK, map[string]string{"message": "Hello from Go"})
}
```

You will use this helper throughout the backend.

---

## Part 5: Exercise — Build a 3-Route Server

Create a server with these three routes:

1. `GET /health` → `{"status": "ok"}`

2. `GET /actor` with required query param `?id=<imdb_id>` →
   - If `id` is `nm0000102`: return `{"id":"nm0000102","name":"Kevin Bacon","bacon_number":0}`
   - Otherwise: return 404 `{"error":"actor not found"}`

3. `GET /` → `{"message": "Six Degrees of Kevin Bacon API"}`

Test all three with `curl`.

---

## Concepts Learned

- **`http.HandleFunc(path, fn)`** — register a handler for a URL path
- **`http.ListenAndServe(addr, nil)`** — start the server (blocks)
- **`http.ResponseWriter`** — write status, headers, and body to the response
- **`*http.Request`** — access method, URL, query params, headers, body
- **`r.URL.Query().Get("key")`** — read a query parameter
- **`r.Method`** — the HTTP verb (GET, POST, etc.)
- **`http.StatusXxx` constants** — readable status codes
- **`writeJSON` helper** — own your boilerplate

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `go run main.go` starts a server with no errors
- [ ] `curl localhost:8080/health` returns `{"status":"ok"}`
- [ ] `curl "localhost:8080/actor?id=nm0000102"` returns Kevin Bacon's data
- [ ] `curl "localhost:8080/actor?id=nm9999"` returns a 404 JSON error
- [ ] You can explain what `w` and `r` are in a handler function

---

## Up Next

Session 8: URL Path Parameters — extract IDs from `/actor/nm0000102` style URLs,
then preview how Gin makes all of this easier.
