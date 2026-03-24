# Phase 1 — Session 7: Add Indexes and Verify the Database
**Estimated time: 1 hour**

---

## Today's Objective

Add database indexes to make queries fast at runtime, then run a suite of verification
queries to confirm the data loaded correctly before you write the BFS algorithm.

---

## Background

### Why indexes matter

Your `actor_movie` table has millions of rows. The game backend will regularly run queries like:

```sql
-- "Show me all movies actor X appeared in"
SELECT * FROM movies m
JOIN actor_movie am ON m.id = am.movie_id
WHERE am.actor_id = 'nm0000102'
```

Without an index on `actor_movie.actor_id`, this query scans every row in `actor_movie`
to find matches (millions of comparisons).

With an index, SQLite jumps directly to the matching rows in microseconds.

### Index cost
- Indexes speed up reads but slightly slow down writes (they must be updated on INSERT).
- Since your data is loaded once and read thousands of times, this tradeoff is
  strongly in favour of adding indexes.

---

## Step-by-Step Instructions

### Step 1: Add indexes to `create_database()` in `import.py`

Add these three `CREATE INDEX` statements to your `executescript()` in `create_database()`:

```sql
-- After the CREATE TABLE statements:

CREATE INDEX idx_am_actor ON actor_movie(actor_id);
CREATE INDEX idx_am_movie ON actor_movie(movie_id);
CREATE INDEX idx_actors_name ON actors(name);
```

**What each index does:**
- `idx_am_actor` — speeds up "find all movies for actor X" (used every time a player picks an actor)
- `idx_am_movie` — speeds up "find all actors in movie X" (used every time a player picks a movie)
- `idx_actors_name` — speeds up name search (useful for debugging and future search feature)

### Step 2: Rebuild the database

Since you changed `create_database()` to include the indexes, re-run the full
import script. The `create_database()` function deletes and recreates the file:

```bash
cd data
python import.py
```

### Step 3: Create `data/verify.py`

This is a separate verification script. Run it any time you want to inspect the database.

```python
import sqlite3

conn = sqlite3.connect('movies.db')

print("=== Row Counts ===")
for table in ['actors', 'movies', 'actor_movie', 'bacon_numbers']:
    count = conn.execute(f"SELECT COUNT(*) FROM {table}").fetchone()[0]
    print(f"  {table:20s}: {count:>10,}")

print("\n=== Kevin Bacon's Filmography (most recent 10) ===")
rows = conn.execute("""
    SELECT m.title, m.year
    FROM movies m
    JOIN actor_movie am ON m.id = am.movie_id
    WHERE am.actor_id = 'nm0000102'
    ORDER BY m.year DESC
    LIMIT 10
""").fetchall()
for title, year in rows:
    print(f"  {year}: {title}")

print("\n=== Cast of Footloose (tt0087277) ===")
rows = conn.execute("""
    SELECT a.name
    FROM actors a
    JOIN actor_movie am ON a.id = am.actor_id
    WHERE am.movie_id = 'tt0087277'
    ORDER BY a.name
""").fetchall()
for (name,) in rows:
    print(f"  {name}")

print("\n=== Index check ===")
indexes = conn.execute(
    "SELECT name, tbl_name FROM sqlite_master WHERE type='index'"
).fetchall()
for name, table in indexes:
    print(f"  Index '{name}' on table '{table}'")

conn.close()
print("\nVerification complete.")
```

### Step 4: Run verify.py

```bash
python verify.py
```

Check that:
- Row counts match what you saw after Session 6
- Kevin Bacon's filmography includes recognisable titles (Footloose, A Few Good Men, Apollo 13)
- Footloose has a cast of at least 10 actors
- Your three indexes appear in the index list

### Step 5: Measure query speed (optional, educational)

```python
import time

conn = sqlite3.connect('movies.db')

# Warm up
conn.execute("SELECT COUNT(*) FROM actor_movie").fetchone()

# Time a filmography lookup
start = time.perf_counter()
conn.execute("""
    SELECT m.title FROM movies m
    JOIN actor_movie am ON m.id = am.movie_id
    WHERE am.actor_id = 'nm0000102'
""").fetchall()
elapsed = time.perf_counter() - start
print(f"Filmography query: {elapsed*1000:.1f}ms")

conn.close()
```

With indexes, this should be under 10ms. Without indexes it would be seconds.

---

## Concepts Learned

- **`CREATE INDEX`** — the SQL command that builds an index on a column
- **Index naming convention** — `idx_<table>_<column>` is the standard pattern
- **B-tree index** — SQLite indexes use a B-tree structure, giving O(log n) lookup
- **EXPLAIN QUERY PLAN** (bonus) — `EXPLAIN QUERY PLAN SELECT ...` shows whether
  SQLite uses an index or a full table scan for your query
- **Build-once, read-many pattern** — accepting slow writes to get fast reads is a
  classic database trade-off

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] Three indexes exist in the database (`idx_am_actor`, `idx_am_movie`, `idx_actors_name`)
- [ ] `verify.py` runs and prints correct row counts
- [ ] Kevin Bacon's filmography includes Footloose (1984) and at least 5 other recognisable films
- [ ] Footloose cast query returns at least 10 actor names
- [ ] A filmography query runs in under 50ms
- [ ] You can explain in one sentence what a database index does

---

## Up Next

Session 8: Learn and implement the BFS (Breadth-First Search) algorithm — the
mathematical heart of the entire project.
