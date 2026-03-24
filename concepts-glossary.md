# Concepts Glossary

Plain-language definitions for every technical term used in this curriculum.
When you encounter an unfamiliar word in a session file, look it up here first.

---

## Data & Algorithms

**ETL (Extract, Transform, Load)**
The three steps of moving data from a source to a destination. Extract = read the raw
files. Transform = filter, clean, reshape. Load = write into the destination database.
Phase 1 is one complete ETL pipeline.

**TSV (Tab-Separated Values)**
A text file where columns are separated by a tab character `\t`. Similar to CSV
(comma-separated). IMDb distributes its free datasets in this format.

**Graph (computer science)**
A data structure made of nodes (things) and edges (connections between things).
In this project: actors and movies are nodes. An "appeared in" relationship is an edge.
The entire game is a graph problem.

**BFS (Breadth-First Search)**
An algorithm that finds the shortest path through a graph. It explores all nodes
one step away first, then two steps, then three — like ripples in water. The first
time it reaches the target node, that path is the shortest possible.

**DFS (Depth-First Search)**
The opposite of BFS. Goes as deep as possible down one branch before backtracking.
Does NOT guarantee the shortest path. Not used here — mentioned only for comparison.

**Precomputation**
Running an expensive calculation once and storing the result so you can retrieve it
instantly later. In Phase 1 we run BFS once and store every actor's Bacon number.
At runtime, the API just does a fast database lookup instead of re-running BFS.

**Adjacency**
Two nodes in a graph are adjacent if there is a direct edge between them.
Kevin Bacon is adjacent to every actor in every movie he appeared in.

---

## Databases & SQL

**Relational Database**
A database that stores data in tables (rows and columns). Tables relate to each other
through shared ID columns. SQLite, PostgreSQL, and MySQL are all relational databases.

**SQLite**
A relational database that lives entirely in a single file on disk. No server, no
configuration, no installation beyond a library. The most widely deployed database
in the world — it's inside every Android phone and every web browser.

**Primary Key**
A column (or combination of columns) that uniquely identifies each row in a table.
No two rows can have the same primary key. Example: `actor_id TEXT PRIMARY KEY`.

**Composite Key**
A primary key made of two or more columns combined. In `actor_movie`, the combination
of `actor_id + movie_id` is the primary key — because one actor can appear in many
movies, and one movie has many actors, but the specific pairing must be unique.

**Foreign Key**
A column in one table that references the primary key of another table.
`actor_movie.actor_id` is a foreign key referencing `actors.id`. It enforces that
you cannot insert an actor-movie link for an actor who doesn't exist in `actors`.

**JOIN**
An SQL operation that combines rows from two or more tables based on a matching column.
Example: `JOIN actor_movie ON actors.id = actor_movie.actor_id` lets you ask
"show me all movies for actor X" by linking across both tables in one query.

**Index (database)**
A separate data structure built alongside a table to make lookups faster. Without an
index, a query must scan every row (O(n) — slow for millions of rows). With an index,
it jumps directly to matching rows (O(log n)). Always index columns used in WHERE
clauses and JOINs on large tables.

**Transaction**
A group of database operations that either all succeed or all fail together — never
partially. Wrapping thousands of INSERTs in a single transaction is also far faster
than auto-committing each row one by one.

**Parameterised Query**
A SQL query where user-supplied input is passed as a separate parameter (placeholder `?`)
rather than embedded in the query string. **Always use this.** It is the only reliable
defence against SQL injection.

**SQL Injection**
An attack where a user puts SQL code into an input field, tricking the database into
running unintended commands. Example: entering `'; DROP TABLE actors; --` as a name.
Completely prevented by parameterised queries.

---

## Backend / API

**REST (Representational State Transfer)**
A widely-followed convention for HTTP API design. Key rules:
- Resources are nouns: `/actors/nm0000102` not `/getActor`
- HTTP verbs carry meaning: GET = read, POST = create, PUT = replace, DELETE = remove
- Responses use standard HTTP status codes

**HTTP Status Codes**
- `200 OK` — Request succeeded, here is your data
- `201 Created` — A new resource was created
- `400 Bad Request` — The client sent invalid or malformed data
- `404 Not Found` — The requested resource does not exist
- `500 Internal Server Error` — Something broke on the server

**JSON (JavaScript Object Notation)**
A human-readable text format for structured data: `{"name": "Kevin Bacon", "degree": 0}`.
The universal data exchange format for REST APIs.

**CORS (Cross-Origin Resource Sharing)**
A browser security rule that blocks JavaScript running on one domain/port from calling
a server on a different domain/port — unless the server explicitly allows it. Your Vue
app at `localhost:5173` calling the Go API at `localhost:8080` requires CORS headers
on the Go side. This is a browser restriction, not a Go or Vue restriction.

**Middleware**
Code that runs on every incoming HTTP request before the actual handler function.
Common uses: CORS headers, logging, authentication checks, request validation.

**Binary (compiled Go program)**
Go compiles your source code into a single standalone executable file. No runtime
needed, no interpreter, no external dependencies. Copy the file to a server and run it.

---

## Frontend — Vue 3

**Component**
A reusable, self-contained piece of UI with its own logic, template, and styles.
In Vue: a `.vue` file. Think of components as Lego bricks — you build complex UIs
by composing small, single-purpose pieces.

**Reactivity**
The system that automatically updates the UI when underlying data changes. In Vue:
wrapping a value in `ref()` makes it reactive — any template using it re-renders
when the value changes. You do not manually touch the DOM.

**`ref()`**
Vue's way of making a single value reactive: `const count = ref(0)`. Access the
value inside `<script>` via `.value`. Inside `<template>`, Vue handles `.value` for you.

**`computed()`**
A value that is automatically derived from other reactive values and cached
until its dependencies change: `const total = computed(() => items.value.length)`.

**`watch()`**
Run a side effect (e.g., an API call, a console log) whenever a reactive value changes.

**Props**
Data passed from a parent component down to a child component. The child reads props
but cannot modify them. Data flows **down** via props.

**Emits**
Events sent from a child component up to its parent. The parent listens and responds.
Data flows **up** via emits. Together: props down, emits up.

**Directive**
A special HTML attribute in Vue that adds behaviour to elements.
- `v-for` — render a list
- `v-if` / `v-else` — conditional rendering
- `v-bind:` (shorthand `:`) — bind a dynamic value to an attribute
- `v-on:` (shorthand `@`) — attach an event listener

**Pinia**
Vue 3's official global state management library. Defines a "store" — a shared
reactive object that any component in the app can read from or write to.
Avoids passing the same data through many levels of props ("prop drilling").

**Vue Router**
The official routing library for Vue. Maps URL paths to components (screens).
Enables SPA navigation without full page reloads.

**SPA (Single-Page Application)**
A web app that loads a single HTML page once and updates the UI dynamically via
JavaScript, rather than reloading the entire page on every navigation.

---

## Mobile — Flutter & Dart

**Widget (Flutter)**
The fundamental building block of every Flutter UI. Text, buttons, layout containers,
padding, images — everything is a widget. You build UIs by composing widget trees.

**StatelessWidget**
A widget that renders once based on its input data and never changes internally.
Good for static, display-only UI pieces.

**StatefulWidget**
A widget that has internal mutable state. When state changes (via `setState()`),
Flutter rebuilds the widget. Equivalent to Vue's `ref()` + `v-model`.

**`setState()`**
The Flutter method that tells the framework "my state changed, re-render this widget."

**FutureBuilder**
A Flutter widget that builds different UI depending on the state of an async operation.
Shows a spinner while waiting, an error message on failure, and the result on success.

**Riverpod**
A popular Flutter state management package. Defines Providers — reactive data sources
that any widget can read, without threading data through constructor parameters.

**Null Safety (Dart)**
A Dart language feature requiring you to explicitly declare which variables can be null
using `?`. `String name` can never be null. `String? name` can be null. This catches
an entire class of crashes at compile time before you ever run the app.

**APK (Android Package)**
The file format for Android applications. Roughly equivalent to a `.exe` for Android.
`flutter build apk` produces this file. You can install it directly on any Android
device with "Install from unknown sources" enabled.

**`10.0.2.2` (Android emulator)**
The Android emulator's special IP address that maps to `localhost` on your development
machine. Use this instead of `localhost` or `127.0.0.1` when calling your Go API
from inside the Android emulator.

---

## Deployment

**Dockerfile**
A text file with step-by-step instructions telling Docker how to build a container
image for your application. Used to deploy the Go backend to Fly.io.

**CDN (Content Delivery Network)**
A globally distributed network of servers that cache and serve static files (HTML, CSS,
JS) from a location physically close to each user. Cloudflare Pages is a CDN. It makes
your Vue app load fast everywhere in the world.

**Environment Variable**
A configuration value passed to an application through the operating system environment,
not hardcoded in source code. Database URLs, API addresses, and secret keys should
always be environment variables. In Vite, prefix with `VITE_` to expose to the browser.

**`VITE_` prefix**
Vite only exposes environment variables to browser code if their name starts with
`VITE_`. Any variable without this prefix stays server-side. This prevents accidentally
leaking secrets into your frontend bundle.
