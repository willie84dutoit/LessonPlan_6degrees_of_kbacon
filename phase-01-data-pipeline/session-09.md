# Phase 1 — Session 9: Store BFS Results in the Database
**Estimated time: 1 hour**

---

## Today's Objective

Persist the BFS results from Session 8 into the `bacon_numbers` table so that the
Go backend can answer "what is this actor's Bacon number and path?" with a single
instant SQL query instead of re-running BFS at runtime.

---

## Background

### Why precompute?

BFS on the full dataset takes 10–30 minutes. You cannot make a player wait 30 minutes
after clicking "New Game". The solution is to compute once and store.

The `bacon_numbers` table (which you created in Session 5) is designed for exactly this:

| Column | Type | Purpose |
|---|---|---|
| `actor_id` | TEXT PK | The actor |
| `degree` | INTEGER | Their Bacon number (1–6) |
| `path_json` | TEXT | JSON array of the full path |

### What the path looks like

For a 3-degree connection, `path_json` would be:
```json
["nm0000102", "tt0099165", "nm0000241", "tt0462322", "nm0000206"]
```

Breaking it down:
- `nm0000102` = Kevin Bacon
- `tt0099165` = some movie
- `nm0000241` = some actor
- `tt0462322` = another movie
- `nm0000206` = Chuck Norris

Alternating: actor → movie → actor → movie → actor.

Storing this as a JSON string is simpler than creating additional tables for paths.
The Go backend just reads the JSON and returns it to the frontend.

---

## Step-by-Step Instructions

### Step 1: Add the save function to `bfs.py`

```python
def save_bacon_numbers(conn, distances):
    """
    Save BFS results into the bacon_numbers table.
    distances: dict of {actor_id: (degree, path_list)} from bfs_from_kevin_bacon()
    Kevin Bacon himself (degree 0) is excluded — he is always the start.
    """
    rows = []
    for actor_id, (degree, path) in distances.items():
        if degree == 0:
            continue  # Skip Kevin Bacon himself
        rows.append((
            actor_id,
            degree,
            json.dumps(path),   # convert Python list to JSON string
        ))

    print(f"Saving {len(rows):,} Bacon numbers to database...")
    with conn:
        conn.execute("DELETE FROM bacon_numbers")   # clear previous run
        conn.executemany(
            "INSERT INTO bacon_numbers (actor_id, degree, path_json) VALUES (?, ?, ?)",
            rows
        )
    print("Saved.")
```

### Step 2: Update the `__main__` block in `bfs.py`

```python
if __name__ == '__main__':
    conn = sqlite3.connect('movies.db')

    print("Running BFS from Kevin Bacon...")
    distances = bfs_from_kevin_bacon(conn)
    print(f"BFS complete. Reached {len(distances):,} actors.")

    save_bacon_numbers(conn, distances)

    # Verification queries
    print("\n=== Verification ===")

    # Total with bacon numbers
    total = conn.execute("SELECT COUNT(*) FROM bacon_numbers").fetchone()[0]
    print(f"Actors with Bacon number: {total:,}")

    # Degree distribution
    print("\nDegree distribution:")
    rows = conn.execute("""
        SELECT degree, COUNT(*) as count
        FROM bacon_numbers
        GROUP BY degree
        ORDER BY degree
    """).fetchall()
    for degree, count in rows:
        bar = '█' * (count // 10000)
        print(f"  Degree {degree}: {count:>8,}  {bar}")

    # Chuck Norris
    chuck_id_row = conn.execute(
        "SELECT id FROM actors WHERE name = 'Chuck Norris'"
    ).fetchone()

    if chuck_id_row:
        result = conn.execute(
            "SELECT degree, path_json FROM bacon_numbers WHERE actor_id = ?",
            (chuck_id_row[0],)
        ).fetchone()
        if result:
            degree, path_json = result
            path = json.loads(path_json)
            print(f"\nChuck Norris — Bacon number: {degree}")
            print("Full path IDs:", path)

    conn.close()
    print("\nDone!")
```

### Step 3: Run the full pipeline

```bash
cd data

# First: run the full import if you haven't done so recently
# python import.py

# Then: run BFS and save results
python bfs.py
```

The BFS step will take 10–30 minutes. After it finishes, the verification output
should show a populated degree distribution.

### Step 4: Decode the Chuck Norris path to human-readable names

Add a helper to verify the path makes sense:

```python
def decode_path(conn, path):
    """
    Given a path of alternating actor/movie IDs, print human-readable names.
    """
    for i, node_id in enumerate(path):
        if i % 2 == 0:  # even index = actor
            row = conn.execute(
                "SELECT name FROM actors WHERE id = ?", (node_id,)
            ).fetchone()
            label = row[0] if row else f"Unknown actor ({node_id})"
            print(f"  [{i}] ACTOR: {label}")
        else:            # odd index = movie
            row = conn.execute(
                "SELECT title, year FROM movies WHERE id = ?", (node_id,)
            ).fetchone()
            if row:
                label = f"{row[0]} ({row[1]})"
            else:
                label = f"Unknown movie ({node_id})"
            print(f"  [{i}] MOVIE: {label}")
```

Call `decode_path(conn, json.loads(path_json))` in your verification block.

The output should read as a logical chain of real actors and real movies.

---

## Concepts Learned

- **`json.dumps()` / `json.loads()`** — serialising Python objects to/from JSON strings
  for storage in a TEXT column
- **`DELETE FROM` before re-insert** — a simple way to handle re-running the script:
  clear the old results before writing new ones (idiomatic for precomputation scripts)
- **Degree distribution** — understanding how the Bacon numbers spread across the graph.
  Most actors are degree 2 or 3. Very few are degree 5 or 6.
- **Precomputation pattern** — compute expensive results once, store, serve instantly

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `save_bacon_numbers()` function exists in `data/bfs.py`
- [ ] After running `bfs.py`, `SELECT COUNT(*) FROM bacon_numbers` returns > 50,000
- [ ] Degree distribution shows the most actors at degree 2 and 3
- [ ] Chuck Norris's Bacon number is confirmed in the database (not just printed in Python)
- [ ] The decoded path for Chuck Norris shows recognisable real actor and movie names
- [ ] You understand why `json.dumps()` is used to store the path as a TEXT column

---

## Up Next

Session 10: Final verification of the complete data pipeline and a standalone
command-line query tool to explore the database.
