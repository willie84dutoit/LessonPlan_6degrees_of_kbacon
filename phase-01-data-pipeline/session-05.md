# Phase 1 — Session 5: Design the SQLite Schema
**Estimated time: 1 hour**

---

## Today's Objective

Design and create the three SQLite tables that will hold your filtered data.
Write the CREATE TABLE SQL statements, understand what each constraint does,
and set up the database connection in `import.py` before any data is loaded.

---

## Background

A database **schema** is the structure definition — what tables exist, what columns
they have, what types those columns are, and what rules they enforce.
Getting the schema right before loading data is far easier than changing it after.

### Your Three Tables

```
actors          movies          actor_movie
─────────────   ─────────────   ─────────────────────
id (PK)         id (PK)         actor_id (FK → actors)
name            title           movie_id (FK → movies)
                year            PRIMARY KEY (actor_id, movie_id)
```

The `actor_movie` table is called a **join table** (or bridge table). It stores the
many-to-many relationship between actors and movies: one actor appears in many movies,
one movie has many actors.

---

## Step-by-Step Instructions

### Step 1: Add database setup to `import.py`

Add these imports at the top of the file:

```python
import sqlite3
import os
```

Then add a function to create the database and its tables:

```python
# ─────────────────────────────────────────────
# STEP 4: Create SQLite database and schema
# ─────────────────────────────────────────────

def create_database(db_path):
    """
    Create the SQLite database at db_path with the required schema.
    If the file already exists, it is deleted first to start fresh.
    Returns an open database connection.
    """
    if os.path.exists(db_path):
        os.remove(db_path)
        print(f"Removed existing database at {db_path}")

    conn = sqlite3.connect(db_path)

    # Enable WAL mode for faster writes
    conn.execute("PRAGMA journal_mode=WAL")

    conn.executescript("""
        CREATE TABLE actors (
            id   TEXT PRIMARY KEY,
            name TEXT NOT NULL
        );

        CREATE TABLE movies (
            id    TEXT PRIMARY KEY,
            title TEXT NOT NULL,
            year  INTEGER NOT NULL
        );

        CREATE TABLE actor_movie (
            actor_id TEXT NOT NULL,
            movie_id TEXT NOT NULL,
            PRIMARY KEY (actor_id, movie_id),
            FOREIGN KEY (actor_id) REFERENCES actors(id),
            FOREIGN KEY (movie_id) REFERENCES movies(id)
        );

        CREATE TABLE bacon_numbers (
            actor_id  TEXT PRIMARY KEY,
            degree    INTEGER NOT NULL,
            path_json TEXT NOT NULL
        );
    """)

    conn.commit()
    print(f"Database created at {db_path}")
    return conn
```

### Step 2: Understand each constraint

Work through each line and make sure you understand it:

**`TEXT PRIMARY KEY`**
- `TEXT` — stored as a string (IMDb IDs like `nm0000102` are strings)
- `PRIMARY KEY` — every row must have a unique value; no duplicates allowed; fast lookup

**`NOT NULL`**
- Prevents inserting a row without providing this column's value
- If you try `INSERT INTO actors VALUES (NULL, 'Kevin Bacon')` it will fail

**`PRIMARY KEY (actor_id, movie_id)` — composite key**
- The combination of both columns must be unique
- Kevin Bacon (`nm0000102`) + Footloose (`tt0087277`) can appear only once
- But Kevin Bacon can appear with many other movies, and Footloose can have many actors

**`FOREIGN KEY (actor_id) REFERENCES actors(id)`**
- Declares a relationship: `actor_movie.actor_id` must exist in `actors.id`
- Enforces data integrity — no orphaned links

**`PRAGMA journal_mode=WAL`**
- WAL = Write-Ahead Logging. A SQLite setting that makes bulk writes significantly faster
- Always set this when doing large imports

### Step 3: Test the schema in isolation

Before connecting it to the import pipeline, verify the schema works:

```python
if __name__ == '__main__':
    # Test: create an empty database and check the tables exist
    conn = create_database('test.db')
    tables = conn.execute(
        "SELECT name FROM sqlite_master WHERE type='table'"
    ).fetchall()
    print("Tables created:", tables)
    conn.close()
    os.remove('test.db')
    print("Test passed — schema is valid")
```

Run it and confirm you see four table names printed.

### Step 4: Also create `bacon_numbers` table

You added it in the `executescript` above. It will be populated in Session 9 (BFS results).

| Column | Purpose |
|---|---|
| `actor_id` | Foreign key to `actors.id` |
| `degree` | How many "hops" from Kevin Bacon |
| `path_json` | JSON string of the full path: `["nm0000102","tt0087277","nm0001234",...]` |

---

## Concepts Learned

- **Schema design** — defining structure before inserting data
- **SQL data types** — `TEXT`, `INTEGER`, `REAL` in SQLite
- **NULL constraints** — `NOT NULL` guarantees a column always has a value
- **Composite primary key** — uniqueness enforced across two columns together
- **Foreign keys** — link tables together and enforce referential integrity
- **WAL mode** — a SQLite performance optimisation for write-heavy workloads
- **`executescript()`** — runs multiple SQL statements in one call

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `create_database()` function is in `data/import.py`
- [ ] Running the test block creates 4 tables (`actors`, `movies`, `actor_movie`, `bacon_numbers`)
- [ ] Test completes without any SQL errors
- [ ] You can draw the three-table schema on paper (no looking) and label all constraints
- [ ] You can explain the difference between a primary key and a foreign key in plain words

---

## Up Next

Session 6: Load the three lists from Sessions 2–4 into the SQLite database.
