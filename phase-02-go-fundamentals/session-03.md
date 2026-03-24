# Phase 2 — Session 3: Structs
**Estimated time: 1 hour**

---

## Today's Objective

Learn how Go models data using structs — the Go equivalent of classes without inheritance.
Understand how to attach methods to structs and use struct pointers.

---

## Background

Python uses `class` for almost everything. Go uses `struct` to group related data,
and separately defines methods that operate on that struct. There is no inheritance.

This leads to simpler, more explicit code. You always know exactly where a method
comes from — there is no inheritance chain to trace.

---

## Part 1: Basic Structs

```go
package main

import "fmt"

// Define a struct (the data)
type Actor struct {
    ID   string
    Name string
}

type Movie struct {
    ID    string
    Title string
    Year  int
}

// A struct can contain other structs
type Connection struct {
    Actor Actor
    Movie Movie
}

func main() {
    // Create an instance — field names are optional but recommended
    kb := Actor{
        ID:   "nm0000102",
        Name: "Kevin Bacon",
    }

    footloose := Movie{ID: "tt0087277", Title: "Footloose", Year: 1984}

    link := Connection{
        Actor: kb,
        Movie: footloose,
    }

    // Access fields with dot notation
    fmt.Println(kb.Name)
    fmt.Println(footloose.Title, footloose.Year)
    fmt.Printf("%s appeared in %s (%d)\n",
        link.Actor.Name, link.Movie.Title, link.Movie.Year)
}
```

---

## Part 2: Methods on Structs

```go
// A method is defined with a "receiver" — the struct it belongs to
// (a Actor) means "this method belongs to Actor"

func (a Actor) Label() string {
    return fmt.Sprintf("%s (ID: %s)", a.Name, a.ID)
}

func (m Movie) Decade() int {
    return (m.Year / 10) * 10  // 1984 → 1980
}

func (m Movie) String() string {
    return fmt.Sprintf("%s (%d)", m.Title, m.Year)
}

func main() {
    kb := Actor{ID: "nm0000102", Name: "Kevin Bacon"}
    footloose := Movie{ID: "tt0087277", Title: "Footloose", Year: 1984}

    fmt.Println(kb.Label())         // "Kevin Bacon (ID: nm0000102)"
    fmt.Println(footloose.Decade()) // 1980
    fmt.Println(footloose.String()) // "Footloose (1984)"
}
```

---

## Part 3: Pointer Receivers (Modifying Struct Data)

```go
type Chain struct {
    Items []string
    Steps int
}

// Value receiver (a Actor) — gets a COPY of the struct, cannot modify original
func (a Actor) Label() string {
    return a.Name  // reading only — value receiver is fine
}

// Pointer receiver (*Chain) — gets a POINTER, CAN modify the original
func (c *Chain) AddActor(actorName string) {
    c.Items = append(c.Items, actorName)
    c.Steps++
}

func main() {
    chain := Chain{}  // empty struct
    chain.AddActor("Kevin Bacon")     // Go automatically takes the address
    chain.AddActor("Tom Hanks")
    fmt.Println(chain.Items)  // [Kevin Bacon Tom Hanks]
    fmt.Println(chain.Steps)  // 2
}
```

**Rule of thumb:**
- Use a value receiver `(a Actor)` when the method only reads data
- Use a pointer receiver `(*Chain)` when the method needs to modify the struct
- If any method on a type uses a pointer receiver, all methods on that type should too (consistency)

---

## Part 4: Structs and JSON Tags

JSON tags tell the `encoding/json` package what to call fields in JSON output.
This is critical for your API — Go field names must start with a capital letter
(to be exported) but JSON convention uses lowercase.

```go
type Actor struct {
    ID   string `json:"id"`
    Name string `json:"name"`
}

type GameStart struct {
    StartActor   Actor `json:"start_actor"`
    TargetActor  Actor `json:"target_actor"`
    OptimalSteps int   `json:"optimal_steps"`
}
```

When this is serialised to JSON it becomes:
```json
{
  "start_actor": {"id": "nm0000102", "name": "Kevin Bacon"},
  "target_actor": {"id": "nm0000206", "name": "Chuck Norris"},
  "optimal_steps": 3
}
```

Without the `` `json:"..."` `` tags, the JSON output would use `"ID"`, `"Name"` —
the Go field names with capital letters.

---

## Part 5: Exercise

Define these structs with JSON tags. Write a `Summary()` method on `PathResult`
that returns a human-readable string:

```go
type Actor struct {
    ID   string `json:"id"`
    Name string `json:"name"`
}

type PathResult struct {
    Actor        Actor  `json:"actor"`
    BaconNumber  int    `json:"bacon_number"`
    IsReachable  bool   `json:"is_reachable"`
}

// Write this method:
func (p PathResult) Summary() string {
    // If not reachable: "Bruce Willis is not reachable from Kevin Bacon"
    // If degree 1: "Tom Hanks is 1 degree from Kevin Bacon"
    // Otherwise: "Chuck Norris is 3 degrees from Kevin Bacon"
}
```

---

## Concepts Learned

- **Struct** — groups related data fields, like a Python class but data-only
- **Method** — a function with a receiver, `func (a Actor) Method()`
- **Value receiver** — method gets a copy; suitable for read-only operations
- **Pointer receiver** — method gets a pointer; required for modified the struct
- **Exported fields** — must start with a capital letter to be visible outside the package
- **JSON struct tags** — control the JSON key names during marshal/unmarshal

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] You have defined `Actor`, `Movie`, and `Connection` structs
- [ ] You have written at least two methods on these structs
- [ ] One method uses a value receiver, one uses a pointer receiver
- [ ] All structs have JSON tags
- [ ] `PathResult.Summary()` exercise works correctly for all three cases
- [ ] You can explain in one sentence when to use a pointer receiver vs a value receiver

---

## Up Next

Session 4: Error handling — the most important Go pattern to learn before writing a backend.
