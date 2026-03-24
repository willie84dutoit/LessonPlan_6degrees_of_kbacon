# Phase 2 — Session 2: Slices, Maps, and Loops
**Estimated time: 1 hour**

---

## Today's Objective

Master Go's two primary collection types — slices (ordered lists) and maps
(key-value stores) — and the single `for` loop that handles every looping pattern.

---

## Part 1: Slices

A slice is Go's dynamic array — equivalent to a Python list.

```go
package main

import "fmt"

func main() {
    // Declare and initialise a slice
    movies := []string{"Footloose", "A Few Good Men", "Apollo 13"}

    // Append (does NOT modify original — returns a new slice)
    movies = append(movies, "Mystic River")
    movies = append(movies, "The Wild Things")

    fmt.Println("Movies:", movies)
    fmt.Println("Count:", len(movies))
    fmt.Println("First:", movies[0])
    fmt.Println("Last:", movies[len(movies)-1])

    // Slicing a slice (same syntax as Python)
    fmt.Println("First two:", movies[:2])
    fmt.Println("Last two:", movies[len(movies)-2:])

    // nil slice vs empty slice
    var nilSlice []string    // nil — not yet initialised
    emptySlice := []string{} // empty but initialised

    fmt.Println("nil slice:", nilSlice == nil)    // true
    fmt.Println("empty slice:", emptySlice == nil) // false
    fmt.Println("nil len:", len(nilSlice))          // 0 — safe to range over
}
```

**Important difference from Python:**
- `append()` must be assigned back: `movies = append(movies, "new")`
- If you write `append(movies, "new")` without the assignment, the original is unchanged

---

## Part 2: Maps

A map is Go's dictionary — equivalent to a Python dict.

```go
func mapsExample() {
    // Declare and initialise
    baconNumbers := map[string]int{
        "Tom Hanks":    1,
        "Tom Cruise":   1,
        "Chuck Norris": 3,
    }

    // Add/update
    baconNumbers["Julia Roberts"] = 2

    // Read
    fmt.Println("Tom Hanks:", baconNumbers["Tom Hanks"])

    // Check if key exists — ALWAYS do this before using the value
    degree, exists := baconNumbers["Unknown Actor"]
    if exists {
        fmt.Println("Found:", degree)
    } else {
        fmt.Println("Not found — map returns zero value:", degree) // 0 for int
    }

    // Delete
    delete(baconNumbers, "Julia Roberts")

    // Length
    fmt.Println("Count:", len(baconNumbers))
}
```

**Critical Go map rule:**
- Reading a missing key does NOT panic — it returns the zero value (`0` for int, `""` for string)
- This can cause silent bugs. Always use the two-value form: `value, exists := m[key]`

---

## Part 3: The `for` Loop

Go has only one loop keyword: `for`. It handles all looping patterns:

```go
func loopsExample() {
    movies := []string{"Footloose", "A Few Good Men", "Apollo 13"}

    // Pattern 1: traditional (like C/Java for loop)
    for i := 0; i < len(movies); i++ {
        fmt.Printf("%d: %s\n", i, movies[i])
    }

    // Pattern 2: range over slice (most common)
    for index, title := range movies {
        fmt.Printf("%d: %s\n", index, title)
    }

    // Pattern 3: range, ignore index
    for _, title := range movies {
        fmt.Println(title)
    }

    // Pattern 4: range over map
    baconNumbers := map[string]int{"Tom Hanks": 1, "Chuck Norris": 3}
    for actor, degree := range baconNumbers {
        fmt.Printf("%s: %d degrees\n", actor, degree)
    }

    // Pattern 5: while-style loop
    count := 0
    for count < 5 {
        fmt.Println("count:", count)
        count++
    }

    // Pattern 6: infinite loop with break
    for {
        fmt.Println("once")
        break
    }
}
```

---

## Part 4: Exercise

Write a function `filterByDegree(actors map[string]int, maxDegree int) []string`
that takes a map of `actor name → Bacon number` and returns a sorted slice of
actor names whose Bacon number is less than or equal to `maxDegree`.

Hint: Use `sort.Strings()` from the `sort` package to sort the result.

```go
import "sort"

func filterByDegree(actors map[string]int, maxDegree int) []string {
    // Your code here
}
```

Expected:
```go
actors := map[string]int{
    "Tom Hanks": 1, "Chuck Norris": 3, "Tom Cruise": 1, "Deep Space Actor": 6,
}
fmt.Println(filterByDegree(actors, 2))
// Output: [Tom Cruise Tom Hanks]
```

---

## Concepts Learned

- **Slice** — dynamic array, zero-indexed, `append()` must be assigned back
- **Map** — key-value store, always use two-value lookup `val, ok := m[key]`
- **Zero values** — missing map keys return zero values silently (gotcha!)
- **`for range`** — the idiomatic Go loop for iterating slices and maps
- **`_` (blank identifier)** — discards values you don't need from `range`
- **`nil` vs empty** — a nil slice has length 0 and is safe to `range` over;
  a nil map will PANIC if you try to write to it (always initialise maps before writing)

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] You can create a slice, append to it, and range over it
- [ ] You always use the two-value `val, ok := m[key]` form when checking map membership
- [ ] `filterByDegree()` exercise works correctly with sorted output
- [ ] You can explain the difference between a nil slice and an empty slice
- [ ] You understand why `append(movies, "new")` without assignment does nothing

---

## Up Next

Session 3: Structs — how Go models data without using classes.
