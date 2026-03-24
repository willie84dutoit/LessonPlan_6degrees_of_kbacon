# Phase 1 — Session 10: Final Verification & CLI Query Tool
**Estimated time: 1 hour**

---

## Today's Objective

Run a complete verification of the data pipeline, confirm the database is correct
and complete, build a small command-line tool to look up any actor's Bacon number,
and commit the work as version `v0.1-data`.

---

## Background

Before moving to Phase 2 (learning Go), you want to be completely confident the
database is correct. The Go API in Phase 3 will use this database as its source of
truth. Any data errors now become game logic errors later.

---

## Part 1: Full Verification Checklist

Run `verify.py` (from Session 7) and confirm each item:

### Database structure
```python
# Add to verify.py

print("\n=== Schema Check ===")
tables = conn.execute(
    "SELECT name FROM sqlite_master WHERE type='table' ORDER BY name"
).fetchall()
expected_tables = {'actors', 'actor_movie', 'bacon_numbers', 'movies'}
found_tables = {t[0] for t in tables}
missing = expected_tables - found_tables
if missing:
    print(f"  FAIL — Missing tables: {missing}")
else:
    print("  PASS — All 4 tables present")

indexes = conn.execute(
    "SELECT name FROM sqlite_master WHERE type='index'"
).fetchall()
print(f"  Indexes: {[i[0] for i in indexes]}")
```

### Data integrity
```python
print("\n=== Data Integrity ===")

# Check for orphaned links (links pointing to non-existent actors)
orphan_actors = conn.execute("""
    SELECT COUNT(*) FROM actor_movie am
    LEFT JOIN actors a ON am.actor_id = a.id
    WHERE a.id IS NULL
""").fetchone()[0]
print(f"  Orphaned actor links: {orphan_actors} (should be 0)")

# Check for orphaned links (links pointing to non-existent movies)
orphan_movies = conn.execute("""
    SELECT COUNT(*) FROM actor_movie am
    LEFT JOIN movies m ON am.movie_id = m.id
    WHERE m.id IS NULL
""").fetchone()[0]
print(f"  Orphaned movie links: {orphan_movies} (should be 0)")

# Check bacon_numbers actor IDs all exist in actors table
orphan_bacon = conn.execute("""
    SELECT COUNT(*) FROM bacon_numbers bn
    LEFT JOIN actors a ON bn.actor_id = a.id
    WHERE a.id IS NULL
""").fetchone()[0]
print(f"  Orphaned bacon_numbers: {orphan_bacon} (should be 0)")
```

### Known Bacon numbers

Verify these known correct values:

| Actor | Expected Bacon Number |
|---|---|
| Kevin Bacon | 0 (not in bacon_numbers table) |
| Tom Hanks | 1 |
| Tom Cruise | 1 |
| Chuck Norris | ≤ 4 |
| Bruce Lee | ≤ 4 |

```python
print("\n=== Known Bacon Numbers ===")
known = [('Tom Hanks', 1), ('Tom Cruise', 1)]
for name, expected_max in known:
    row = conn.execute("""
        SELECT bn.degree FROM bacon_numbers bn
        JOIN actors a ON bn.actor_id = a.id
        WHERE a.name = ?
    """, (name,)).fetchone()
    if row:
        status = "PASS" if row[0] <= expected_max else "CHECK"
        print(f"  {status} — {name}: degree {row[0]} (expected ≤ {expected_max})")
    else:
        print(f"  FAIL — {name} not found in bacon_numbers")
```

---

## Part 2: Build the CLI Query Tool

Create `data/lookup.py` — a tool you can use during development to look up any actor:

```python
import sqlite3
import json
import sys


def lookup_actor(conn, search_name):
    """Find actor by name (partial match) and print their Bacon number and path."""

    # Search — case-insensitive partial match
    rows = conn.execute(
        "SELECT id, name FROM actors WHERE name LIKE ? LIMIT 10",
        (f'%{search_name}%',)
    ).fetchall()

    if not rows:
        print(f"No actor found matching '{search_name}'")
        return

    if len(rows) > 1:
        print(f"Multiple matches for '{search_name}':")
        for actor_id, name in rows:
            print(f"  {actor_id}: {name}")
        print("Be more specific.")
        return

    actor_id, actor_name = rows[0]
    print(f"\nActor: {actor_name} (ID: {actor_id})")

    # Check if it's Kevin Bacon himself
    if actor_id == 'nm0000102':
        print("This IS Kevin Bacon. Bacon number: 0")
        return

    # Look up Bacon number
    bn_row = conn.execute(
        "SELECT degree, path_json FROM bacon_numbers WHERE actor_id = ?",
        (actor_id,)
    ).fetchone()

    if not bn_row:
        print("Not reachable from Kevin Bacon in this dataset.")
        return

    degree, path_json = bn_row
    path = json.loads(path_json)

    print(f"Bacon number: {degree}")
    print(f"Path ({len(path)} nodes):")

    for i, node_id in enumerate(path):
        if i % 2 == 0:  # actor
            name = conn.execute(
                "SELECT name FROM actors WHERE id = ?", (node_id,)
            ).fetchone()[0]
            print(f"  → {name}")
        else:            # movie
            row = conn.execute(
                "SELECT title, year FROM movies WHERE id = ?", (node_id,)
            ).fetchone()
            print(f"     via [{row[0]} ({row[1]})]")


if __name__ == '__main__':
    if len(sys.argv) < 2:
        print("Usage: python lookup.py <actor name>")
        print('Example: python lookup.py "Chuck Norris"')
        sys.exit(1)

    search_name = ' '.join(sys.argv[1:])
    conn = sqlite3.connect('movies.db')
    lookup_actor(conn, search_name)
    conn.close()
```

### Test the CLI tool

```bash
cd data
python lookup.py "Chuck Norris"
python lookup.py "Tom Hanks"
python lookup.py "Meryl Streep"
python lookup.py "Bruce Lee"
```

Each should print a Bacon number and a clear, logical path of real actors and movies.

---

## Part 3: Git Commit

```bash
cd ..   # back to project root
git init
git add data/import.py data/bfs.py data/verify.py data/lookup.py
git commit -m "Phase 1 complete: data pipeline, SQLite schema, BFS precomputation"
git tag v0.1-data
```

Do NOT add `movies.db` or the `.tsv.gz` files to git — they are too large.
Create a `.gitignore` file:

```
data/*.db
data/*.tsv.gz
data/*.tsv
```

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `verify.py` runs and all checks pass (0 orphaned rows)
- [ ] Tom Hanks and Tom Cruise have Bacon number 1
- [ ] `lookup.py "Chuck Norris"` prints a valid 3-step path with real names
- [ ] `lookup.py "Meryl Streep"` returns a result (any valid path)
- [ ] `.gitignore` excludes the database and TSV files
- [ ] Git commit tagged `v0.1-data` exists
- [ ] You could explain the full pipeline (download → filter → load → BFS → store) to someone without looking at notes

---

## Phase 1 Complete

**You have built:**
- A filtered SQLite database of ~500,000+ actors, 100,000+ movies, 1M+ connections
- A complete ETL pipeline in Python
- A BFS algorithm that finds shortest paths across millions of nodes
- Precomputed Bacon numbers for every reachable actor
- A CLI debugging tool

**Next:** Phase 2 — Learn Go before building the API.
