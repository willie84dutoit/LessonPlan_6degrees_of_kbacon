# Phase 2 — Session 1: Setup, Variables, Types, and Functions
**Estimated time: 1 hour**

---

## Today's Objective

Install Go, run your first program, and write functions that use Go's core types.
By the end of this session you should feel comfortable reading and writing basic Go syntax.

---

## Step 1: Install and Verify Go

1. Download from golang.org — choose the Windows installer
2. Open a new terminal (important — existing terminals won't see the new PATH)
3. Run: `go version`
4. Expected output: `go version go1.22.x windows/amd64` (version may differ)

Also install the VS Code Go extension:
- Open VS Code → Extensions (`Ctrl+Shift+X`) → search "Go" → install the one by Google
- When prompted, click "Install All" to install the Go toolchain tools

---

## Step 2: Your First Program

Create the folder `go-exercises/` in your project root.
Inside it, create `go-exercises/session01/main.go`:

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Kevin Bacon")
}
```

Run it:
```bash
go run go-exercises/session01/main.go
```

Build it to a binary:
```bash
go build -o go-exercises/session01/hello go-exercises/session01/main.go
go-exercises/session01/hello
```

**Key concepts:**
- Every Go file starts with `package main` (for executable programs)
- `import "fmt"` imports the format/print package
- `func main()` is the entry point — always present in an executable
- `go run` compiles and runs in one step
- `go build` produces a standalone binary

---

## Step 3: Variables and Types

```go
package main

import "fmt"

func main() {
    // Short declaration (most common inside functions)
    name := "Kevin Bacon"
    degree := 0
    isActor := true
    rating := 8.5

    fmt.Println(name, degree, isActor, rating)

    // Explicit type declaration
    var movieTitle string = "Footloose"
    var year int = 1984

    fmt.Println(movieTitle, year)

    // Constants
    const KevinBaconID = "nm0000102"
    fmt.Println(KevinBaconID)
}
```

**Go's basic types:**

| Type | Example | Python equivalent |
|---|---|---|
| `string` | `"Kevin Bacon"` | `str` |
| `int` | `42` | `int` |
| `int64` | `1234567890` | `int` (always 64-bit) |
| `float64` | `8.5` | `float` |
| `bool` | `true` / `false` | `bool` (lowercase in Go!) |

**Important:** Once a variable's type is set, it cannot hold a different type.
`degree := 0` means `degree` is an `int` forever. You cannot later do `degree = "zero"`.

---

## Step 4: Functions

```go
package main

import "fmt"

// Basic function: takes two ints, returns one int
func add(a int, b int) int {
    return a + b
}

// Function returning a string
func baconLabel(degree int) string {
    if degree == 0 {
        return "Kevin Bacon himself"
    }
    if degree == 1 {
        return "1 degree of separation"
    }
    return fmt.Sprintf("%d degrees of separation", degree)
}

// Multiple return values — used constantly in Go
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("cannot divide %.1f by zero", a)
    }
    return a / b, nil
}

func main() {
    fmt.Println(add(3, 4))
    fmt.Println(baconLabel(0))
    fmt.Println(baconLabel(1))
    fmt.Println(baconLabel(3))

    result, err := divide(10, 2)
    if err != nil {
        fmt.Println("Error:", err)
    } else {
        fmt.Println("Result:", result)
    }

    _, err = divide(10, 0)   // underscore _ discards a value you don't need
    if err != nil {
        fmt.Println("Error:", err)
    }
}
```

**Multiple return values** (`float64, error`) are the most important Go pattern to internalise.
Unlike Python's `try/except`, Go does not have exceptions. Errors are plain values.

---

## Step 5: Exercise

Write a function `connectionSummary(actorName string, degree int, movieTitle string) string`
that returns a sentence like:

```
"Tom Hanks is 1 degree from Kevin Bacon, connected through Apollo 13"
```

Handle the special case of degree 0 (Kevin Bacon himself).

---

## Concepts Learned

- `package main` and `func main()` are required for executable programs
- `:=` for short variable declaration (type is inferred)
- `var` for explicit declaration or package-level variables
- Go is statically typed — type cannot change after declaration
- Functions can return multiple values — this is Go's error handling mechanism
- `nil` is Go's null — a `nil` error means success

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `go version` prints a version number in your terminal
- [ ] `main.go` runs with `go run` and prints "Hello, Kevin Bacon"
- [ ] You have written and run the `baconLabel()` function
- [ ] You have written and run the `divide()` function with error handling
- [ ] `connectionSummary()` exercise function works correctly
- [ ] You can explain in one sentence why Go uses `result, err :=` instead of `try/except`

---

## Up Next

Session 2: Slices, maps, and loops — Go's equivalents of Python lists and dictionaries.
