# Phase 1 — Session 6: Load Data into SQLite
**Estimated time: 1–1.5 hours**

---

## Today's Objective

Write the load functions that INSERT the three lists from Sessions 2–4 into the
SQLite tables created in Session 5, using transactions and batch operations to
make the load as fast as possible.

---

## Background

### Why performance matters here

You have millions of rows to insert. Doing them one at a time is extremely slow because
SQLite writes to disk after every single INSERT by default:

| Method | ~4 million rows | Why |
|---|---|---|
| One INSERT per row, no transaction | 30–60 minutes | Disk write per row |
| `executemany()` in a transaction | 1–3 minutes | One disk write for the whole batch |

The difference is enormous. Always use `executemany()` inside a transaction for bulk inserts.

### Transactions in practice

```python
with conn:           # conn acts as a context manager
    conn.executemany("INSERT ...", rows)
# If anything inside the `with` block raises an exception,
# the transaction is automatically rolled back (undone).
# On success, it is automatically committed.
```

---

## Step-by-Step Instructions

### Step 1: Add load functions to `import.py`

```python
# ─────────────────────────────────────────────
# STEP 5: Load data into SQLite
# ─────────────────────────────────────────────

def load_into_database(conn, actor_rows, movie_rows, link_rows):
    """
    Insert all filtered rows into the database in a single transaction.
    Uses executemany() for performance.
    """
    print("Inserting actors...")
    with conn:
        conn.executemany(
            "INSERT OR IGNORE INTO actors (id, name) VALUES (?, ?)",
            actor_rows
        )
    print(f"  Inserted {len(actor_rows):,} actors")

    print("Inserting movies...")
    with conn:
        conn.executemany(
            "INSERT OR IGNORE INTO movies (id, title, year) VALUES (?, ?, ?)",
            movie_rows
        )
    print(f"  Inserted {len(movie_rows):,} movies")

    print("Inserting actor-movie links...")
    with conn:
        conn.executemany(
            "INSERT OR IGNORE INTO actor_movie (actor_id, movie_id) VALUES (?, ?)",
            link_rows
        )
    print(f"  Inserted {len(link_rows):,} links")
```

### Step 2: Why `INSERT OR IGNORE`?

`INSERT OR IGNORE` silently skips a row if inserting it would violate a constraint
(such as a duplicate primary key). This is safer than plain `INSERT` when you can not
guarantee your input data is perfectly clean.

### Step 3: Update the `__main__` block in `import.py`

Your `__main__` block should now look like this:

```python
if __name__ == '__main__':
    DB_PATH = 'movies.db'

    print("=== Loading actors ===")
    actor_rows = load_actors('name.basics.tsv.gz')
    print(f"Found {len(actor_rows):,} actors")

    print("\n=== Loading movies ===")
    movie_rows = load_movies('title.basics.tsv.gz')
    print(f"Found {len(movie_rows):,} movies")

    print("\n=== Loading links ===")
    actor_id_set = {r[0] for r in actor_rows}
    movie_id_set = {r[0] for r in movie_rows}
    link_rows = load_links('title.principals.tsv.gz', actor_id_set, movie_id_set)
    print(f"Found {len(link_rows):,} links")

    print("\n=== Creating database ===")
    conn = create_database(DB_PATH)

    print("\n=== Loading into database ===")
    load_into_database(conn, actor_rows, movie_rows, link_rows)

    conn.close()
    print("\n=== Done! ===")
```

### Step 4: Run the full pipeline

```bash
cd data
python import.py
```

This will take 10–30 minutes total (most time is reading `title.principals.tsv.gz`).
Go make coffee. When it finishes, `movies.db` will exist in your `data/` folder.

### Step 5: Verify with a quick query

After the script finishes:

```python
# Add this temporarily to the __main__ block after conn.close()
conn = sqlite3.connect('movies.db')

# Row counts
print("actors:", conn.execute("SELECT COUNT(*) FROM actors").fetchone()[0])
print("movies:", conn.execute("SELECT COUNT(*) FROM movies").fetchone()[0])
print("links:", conn.execute("SELECT COUNT(*) FROM actor_movie").fetchone()[0])

# Kevin Bacon's movies
print("\nKevin Bacon's movies:")
rows = conn.execute("""
    SELECT m.title, m.year
    FROM movies m
    JOIN actor_movie am ON m.id = am.movie_id
    WHERE am.actor_id = 'nm0000102'
    ORDER BY m.year DESC
    LIMIT 10
""").fetchall()
for row in rows:
    print(f"  {row[1]}: {row[0]}")

conn.close()
```

---

## Concepts Learned

- **`executemany()`** — inserts thousands of rows in a single database call
  using a list of tuples as parameters
- **`with conn:` context manager** — automatically commits on success, rolls back
  on any error. Never forget to commit!
- **`INSERT OR IGNORE`** — silently skip duplicate rows rather than crashing
- **Transaction batching** — why one large transaction is orders of magnitude faster
  than thousands of tiny auto-committed inserts

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `data/movies.db` exists after running `import.py`
- [ ] The file is less than 500MB
- [ ] `SELECT COUNT(*) FROM actors` returns more than 500,000
- [ ] `SELECT COUNT(*) FROM movies` returns more than 100,000
- [ ] `SELECT COUNT(*) FROM actor_movie` returns more than 1,000,000
- [ ] Kevin Bacon's filmography query returns Footloose (1984) in the results
- [ ] You can explain the difference between `executemany()` and a loop of individual INSERTs

---

## Up Next

Session 7: Add database indexes and run verification queries to confirm the data
is correctly structured.
