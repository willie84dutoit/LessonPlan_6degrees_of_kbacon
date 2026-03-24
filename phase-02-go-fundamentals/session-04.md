# Phase 2 — Session 4: Error Handling
**Estimated time: 1 hour**

---

## Today's Objective

Thoroughly understand Go's error handling pattern. This is the largest mental shift
from Python. By the end of this session `result, err := fn()` should feel natural.

---

## Background

**Python approach:** exceptions. If something goes wrong, an exception is raised
and propagates up the call stack until a `try/except` catches it. If nothing catches
it, the program crashes.

**Go approach:** errors are plain values returned from functions. The caller receives
the error and must explicitly decide what to do with it. There are no hidden flows.
Go does have `panic` (like an uncaught exception) but it is reserved for truly
unrecoverable situations — not for normal error handling.

### Why Go's approach is better for backends

In a web server, an exception that bubbles uncaught brings down the current request
and can crash the entire server. Go's approach makes every error explicit — you see
exactly where it can fail and exactly what the code does when it does fail.

---

## Part 1: The Basic Pattern

```go
package main

import (
    "errors"
    "fmt"
)

// A function that can fail returns (result, error)
// On success: return (result, nil)
// On failure: return (zero_value, error)
func findActor(id string) (string, error) {
    if id == "" {
        return "", errors.New("actor ID cannot be empty")
    }
    if id == "nm0000102" {
        return "Kevin Bacon", nil
    }
    return "", fmt.Errorf("actor not found: %s", id)
}

func main() {
    // CORRECT: always check the error
    name, err := findActor("nm0000102")
    if err != nil {
        fmt.Println("Error:", err)
        return
    }
    fmt.Println("Found:", name)

    // Error case
    name, err = findActor("nm9999999")
    if err != nil {
        fmt.Println("Error:", err)
        return
    }
    fmt.Println("Found:", name)
}
```

The `if err != nil` check after every function call that can fail is **mandatory**
in idiomatic Go. You will write it hundreds of times. It becomes automatic.

---

## Part 2: Creating Errors

```go
import (
    "errors"
    "fmt"
)

// errors.New — simple static message
err1 := errors.New("something went wrong")

// fmt.Errorf — formatted message (preferred for dynamic context)
actorID := "nm9999"
err2 := fmt.Errorf("actor not found: %s", actorID)

// Wrapping errors (Go 1.13+) — add context while preserving original
originalErr := errors.New("connection refused")
wrappedErr := fmt.Errorf("failed to open database: %w", originalErr)

// Unwrap to check the original error type
fmt.Println(errors.Is(wrappedErr, originalErr))  // true
```

---

## Part 3: Custom Error Types

For the API, you want to return different HTTP status codes for different errors
(404 Not Found vs 500 Internal Server Error). Custom error types let you carry
extra information:

```go
// Define a custom error type
type NotFoundError struct {
    Resource string
    ID       string
}

// Implement the error interface (just needs an Error() string method)
func (e *NotFoundError) Error() string {
    return fmt.Sprintf("%s with ID '%s' not found", e.Resource, e.ID)
}

func findActorByID(id string) (Actor, error) {
    // ... database lookup ...
    if actorNotFound {
        return Actor{}, &NotFoundError{Resource: "actor", ID: id}
    }
    return actor, nil
}

// In the handler, check if it's a NotFoundError:
actor, err := findActorByID("nm9999")
if err != nil {
    var notFound *NotFoundError
    if errors.As(err, &notFound) {
        // Return HTTP 404
    } else {
        // Return HTTP 500
    }
}
```

---

## Part 4: When to Use `panic`

`panic` is for situations that should never happen in correct code:

```go
// GOOD use of panic: programmer error that should be caught in development
func mustPositive(n int) int {
    if n <= 0 {
        panic(fmt.Sprintf("mustPositive called with %d", n))
    }
    return n
}

// BAD use of panic: a recoverable runtime condition (use error instead)
func openDB(path string) (*sql.DB, error) {
    // DON'T: panic("database not found")
    // DO:
    db, err := sql.Open("sqlite", path)
    if err != nil {
        return nil, fmt.Errorf("openDB: %w", err)
    }
    return db, nil
}
```

Rule: `panic` only if the program is in an invalid state that cannot be recovered from.
For all other cases, return an error.

---

## Part 5: Exercise

Write a function `parseBaconNumber(s string) (int, error)` that:
- Converts a string to an integer
- Returns an error if the string is not a valid integer
- Returns an error if the number is outside the valid range 0–6
- Returns the integer on success

```go
func parseBaconNumber(s string) (int, error) {
    // Use strconv.Atoi to parse the string
    // Return appropriate errors for invalid input and out-of-range values
}
```

Test it with: "3" (valid), "7" (too high), "-1" (too low), "hello" (not a number).

---

## Concepts Learned

- **Errors as values** — not exceptions; returned from functions, must be checked
- **`errors.New()`** — creates a simple static error
- **`fmt.Errorf()`** — creates an error with a formatted message
- **`%w` wrapping** — preserves the original error so callers can inspect it
- **Custom error types** — carry structured data alongside the error message
- **`errors.Is()` / `errors.As()`** — check if an error matches a specific type
- **`panic` vs `error`** — panic for programmer bugs; error for runtime conditions

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] You can write a function that returns `(result, error)`
- [ ] You never ignore an error — always `if err != nil`
- [ ] `parseBaconNumber()` exercise works for all four test cases
- [ ] You can explain the difference between `errors.New` and `fmt.Errorf("%w", ...)`
- [ ] You can explain in one sentence when to use `panic` vs returning an error

---

## Up Next

Session 5: Interfaces — Go's mechanism for writing flexible, reusable code without inheritance.
