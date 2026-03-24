# Phase 2: Go Fundamentals — Overview
**Weeks 3–4 | 10 Sessions | Go**

---

## Phase Goal

Learn the Go language well enough to confidently write the REST API backend in Phase 3.
These two weeks are **pure learning** — you do not touch the project files. You build small,
isolated programs for each concept. The goal is to understand the language before applying it.

---

## Why Go?

Go is a compiled, statically typed language created at Google. It compiles to a **single
binary** with no runtime, no interpreter, and no dependencies to install on a server.
Copy the file and run it. It is exceptionally clean for writing REST APIs.

Key differences from Python (your existing language):

| Concept | Python | Go |
|---|---|---|
| Types | Dynamic — checked at runtime | Static — checked at compile time |
| Compilation | Interpreted line-by-line | Compiled to native binary |
| Error handling | `try / except` | Return two values: `result, err` |
| Classes | `class` with inheritance | `struct` + `interface` (no inheritance) |
| Loops | `for`, `while`, comprehensions | `for` only (handles all three cases) |
| Unused imports | Warning | **Compile error** — will not build |
| Unused variables | Fine | **Compile error** — will not build |
| Null | `None` | `nil` |

The compile errors for unused imports and variables feel strict at first but
create much cleaner code. Embrace it.

---

## Setup

1. Download and install Go from golang.org (current stable version)
2. Verify: run `go version` in your terminal
3. Install the VS Code "Go" extension by Google
4. Create a practice folder: `go-exercises/` in your project root

---

## Sessions

| # | Topic | Key Skill |
|---|---|---|
| 1 | Setup, variables, types, functions | Write and run a Go program |
| 2 | Slices, maps, loops | Work with Go's collection types |
| 3 | Structs | Model data without classes |
| 4 | Error handling | The `result, err` pattern |
| 5 | Interfaces | Polymorphic behaviour |
| 6 | JSON | Marshal/unmarshal structs |
| 7 | HTTP server basics | A JSON-responding endpoint |
| 8 | URL parameters and query strings | Extract values from requests |
| 9 | Reading SQLite from Go | Query your own database |
| 10 | Mini project: Actor CLI tool | Combine all concepts |

---

## Phase Passing Outcome

- [ ] Can run a Go program from the terminal
- [ ] Can write functions with multiple return values (result + error)
- [ ] Can define a struct and add a method to it
- [ ] Can create an HTTP server that returns JSON
- [ ] Can query SQLite from Go using parameterised queries
- [ ] CLI actor lookup tool queries `movies.db` and prints the result
- [ ] Git commit tagged `v0.2-go-basics`
