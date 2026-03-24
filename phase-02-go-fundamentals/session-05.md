# Phase 2 — Session 5: Interfaces
**Estimated time: 1 hour**

---

## Today's Objective

Understand Go interfaces: what they are, how they differ from inheritance, and why
they are the key to writing flexible, testable Go code.

---

## Background

Python uses duck typing: "if it has a `.quack()` method, it's a duck." Go formalises
this with **interfaces**: a named list of method signatures. Any type that implements
all the methods *automatically* satisfies the interface — no `implements` keyword,
no inheritance.

This is called **structural typing** or **implicit implementation**.

---

## Part 1: Defining and Satisfying an Interface

```go
package main

import "fmt"

// Define an interface
type Describable interface {
    Describe() string
}

// Actor satisfies Describable — it has a Describe() method
type Actor struct {
    Name       string
    BaconNumber int
}

func (a Actor) Describe() string {
    return fmt.Sprintf("%s (Bacon #%d)", a.Name, a.BaconNumber)
}

// Movie satisfies Describable — it also has a Describe() method
type Movie struct {
    Title string
    Year  int
}

func (m Movie) Describe() string {
    return fmt.Sprintf("%s (%d)", m.Title, m.Year)
}

// This function accepts ANY type that satisfies Describable
func printDescription(d Describable) {
    fmt.Println(d.Describe())
}

func main() {
    bacon := Actor{Name: "Kevin Bacon", BaconNumber: 0}
    footloose := Movie{Title: "Footloose", Year: 1984}

    // Both work — because both implement Describable
    printDescription(bacon)
    footloose.printDescription(footloose)
}
```

---

## Part 2: The `error` Interface

You have been using interfaces already. `error` is a built-in interface:

```go
// This is the entire definition of Go's built-in error interface
type error interface {
    Error() string
}
```

Any type with an `Error() string` method satisfies the `error` interface. That is
why your custom `NotFoundError` from Session 4 could be returned as an `error`.

---

## Part 3: The `fmt.Stringer` Interface

The `fmt` package checks if a value implements `Stringer`. If it does, `fmt.Println`
calls `.String()` automatically:

```go
import "fmt"

type Actor struct {
    ID          string
    Name        string
    BaconNumber int
}

func (a Actor) String() string {
    return fmt.Sprintf("[%s] %s — Bacon #%d", a.ID, a.Name, a.BaconNumber)
}

func main() {
    a := Actor{ID: "nm0000102", Name: "Kevin Bacon", BaconNumber: 0}
    fmt.Println(a) // calls a.String() automatically
    // Output: [nm0000102] Kevin Bacon — Bacon #0
}
```

Implement `String()` on your domain types. It makes debugging much easier.

---

## Part 4: Interface as a Contract for Testing

Interfaces shine when you want to swap out implementations — for example, a real
database vs a mock for tests:

```go
// Define what the repository (data layer) must do
type ActorRepository interface {
    FindByID(id string) (Actor, error)
    FindByName(name string) ([]Actor, error)
}

// Real SQLite implementation
type SQLiteActorRepo struct {
    db *sql.DB
}

func (r *SQLiteActorRepo) FindByID(id string) (Actor, error) {
    // ... real database query ...
}

// Mock for tests — no database required
type MockActorRepo struct {
    actors map[string]Actor
}

func (m *MockActorRepo) FindByID(id string) (Actor, error) {
    a, ok := m.actors[id]
    if !ok {
        return Actor{}, fmt.Errorf("not found: %s", id)
    }
    return a, nil
}

// The handler takes an interface — works with both real and mock
type GameHandler struct {
    repo ActorRepository
}
```

You will use this pattern exactly in Phase 3 when building the API.

---

## Part 5: The Empty Interface and `any`

```go
// interface{} (or its alias 'any') accepts any type whatsoever
func printAnything(v any) {
    fmt.Printf("type=%T value=%v\n", v, v)
}

printAnything(42)           // type=int value=42
printAnything("hello")      // type=string value=hello
printAnything(Actor{...})   // type=main.Actor value=...
```

Use `any` sparingly. It removes compile-time type safety. Prefer concrete types or
specific interfaces wherever possible.

---

## Part 6: Exercise

1. Define a `GameNode` interface with two methods:
   - `NodeID() string` — returns a unique identifier
   - `NodeLabel() string` — returns a human-readable name

2. Make both `Actor` and `Movie` satisfy `GameNode`.

3. Write a function `buildChain(nodes []GameNode) string` that joins all labels
   with " → " and returns the full chain string.

4. Test: a chain of `[Kevin Bacon, Footloose, Tom Hanks]` should produce
   `"Kevin Bacon → Footloose → Tom Hanks"`.

---

## Concepts Learned

- **Interfaces** — a named set of method signatures; satisfied implicitly
- **Structural typing** — no `implements` keyword; any type with the right methods qualifies
- **`error` interface** — the standard Go error representation (`Error() string`)
- **`fmt.Stringer`** — implement `String()` for readable debug output
- **Interface-based testing** — swap real implementations for mocks behind an interface
- **`any`** — the empty interface; accepts all types; use sparingly

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `Actor` and `Movie` both satisfy `Describable` without inheriting anything
- [ ] `fmt.Println(actor)` calls your `String()` method automatically
- [ ] `GameNode` exercise compiles and `buildChain()` returns the expected string
- [ ] You can explain why the `ActorRepository` interface makes testing easier
- [ ] You can state what the built-in `error` type actually is

---

## Up Next

Session 6: JSON — marshal structs to JSON for the API responses, unmarshal incoming request bodies.
