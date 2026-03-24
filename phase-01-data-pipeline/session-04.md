# Phase 1 — Session 4: Filter Actor-Movie Links from title.principals
**Estimated time: 1–1.5 hours**

---

## Today's Objective

Add a function that reads `title.principals.tsv.gz` and returns only the actor-movie
links where BOTH the movie AND the actor passed the filters from Sessions 2 and 3.
This cross-reference step is what makes the final database compact instead of huge.

---

## Background

`title.principals.tsv.gz` is the largest file (~60 million rows). Each row says:
"person X had role Y in title Z". It covers actors, directors, writers, composers,
producers, and more, across all title types (not just movies).

You need rows where:
1. The `tconst` (title) is in your filtered movie set from Session 3
2. The `nconst` (person) is in your filtered actor set from Session 2
3. The `category` is `"actor"` or `"actress"`

### Why cross-reference both sets?
- `title.principals` has rows for TV shows and shorts — filtering by movie IDs removes those
- `title.principals` has rows for directors and writers — filtering by category removes those
- An actor in your actors list may have only appeared in TV shows (not movies) — cross-referencing removes them

The final link set will be much smaller than 60 million rows.

---

## Step-by-Step Instructions

### Step 1: Build lookup sets for fast membership testing

When filtering 60 million rows, the speed of "is this ID in my list?" matters.

A Python `list` lookup is O(n) — slow for millions of items.
A Python `set` lookup is O(1) — instant regardless of size.

You will convert the actor and movie lists to sets of IDs before the big loop.

### Step 2: Add `load_links()` to `data/import.py`

```python
# ─────────────────────────────────────────────
# STEP 3: Load actor-movie links from title.principals.tsv.gz
# ─────────────────────────────────────────────

def load_links(filepath, actor_id_set, movie_id_set):
    """
    Read title.principals.tsv.gz and return a list of (actor_id, movie_id)
    tuples where both IDs appear in the provided sets and the category is
    'actor' or 'actress'.

    actor_id_set: set of nconst strings from load_actors()
    movie_id_set: set of tconst strings from load_movies()
    """
    links = []
    target_categories = {'actor', 'actress'}

    with gzip.open(filepath, 'rt', encoding='utf-8') as f:
        reader = csv.DictReader(f, delimiter='\t')
        for row in reader:
            # Fast set lookups — O(1) each
            if row['tconst'] not in movie_id_set:
                continue
            if row['category'] not in target_categories:
                continue
            if row['nconst'] not in actor_id_set:
                continue

            links.append((row['nconst'], row['tconst']))

    return links
```

### Step 3: Update the `__main__` block

```python
if __name__ == '__main__':
    print("Loading actors...")
    actor_rows = load_actors('name.basics.tsv.gz')
    print(f"Found {len(actor_rows):,} actors/actresses")

    print("\nLoading movies...")
    movie_rows = load_movies('title.basics.tsv.gz')
    print(f"Found {len(movie_rows):,} movies (1970+)")

    # Build ID sets for fast lookup
    actor_id_set = {row[0] for row in actor_rows}   # set of nconst strings
    movie_id_set = {row[0] for row in movie_rows}    # set of tconst strings

    print("\nLoading actor-movie links...")
    link_rows = load_links('title.principals.tsv.gz', actor_id_set, movie_id_set)
    print(f"Found {len(link_rows):,} actor-movie links")
    print("Sample:", link_rows[:5])
```

### Step 4: Run it

This will take 5–15 minutes (reading 60 million rows). Let it run.

Expected output:
```
Found 2,847,133 actors/actresses
Found 312,000 movies (1970+)
Found 4,200,000 actor-movie links
```

Your link count will be in the low millions.

### Step 5: Verify Kevin Bacon's links

```python
kb_links = [link for link in link_rows if link[0] == 'nm0000102']
print(f"\nKevin Bacon appears in {len(kb_links)} movies in the filtered set")
print("Movie IDs:", [link[1] for link in kb_links[:10]])
```

Cross-check: find the title of `tt0087277` in your movie_rows to confirm Footloose
is among his movies.

---

## Concepts Learned

- **Set vs list for membership testing** — `id in my_set` is O(1). `id in my_list`
  is O(n). For 60 million rows, this difference is the gap between 5 minutes and an hour.
- **Set comprehension** — `{row[0] for row in actor_rows}` creates a set of all IDs
  in one readable line. The `{}` braces (not `[]`) make it a set, not a list.
- **Early `continue` guards** — putting the cheapest check first (`tconst` in movie set)
  means you skip most rows before doing the more expensive checks.
- **Cross-referencing datasets** — a fundamental pattern in data engineering: enrich
  or filter one dataset using information from another.

---

## Understanding What You Have Now

At this point you have three Python lists in memory:
- `actor_rows` — list of `(nconst, name)` tuples
- `movie_rows` — list of `(tconst, title, year)` tuples
- `link_rows` — list of `(nconst, tconst)` tuples

These three lists fully describe the graph. In Session 5 and 6 you will push them into SQLite.

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `load_links()` function is added to `data/import.py`
- [ ] Script runs to completion without errors (even if it takes 15 minutes)
- [ ] Link count is above 1,000,000
- [ ] Kevin Bacon has at least 30 movie links in the filtered set
- [ ] You can explain in one sentence why a `set` is used instead of a `list` for the ID lookups
- [ ] You understand the three lists now represent the entire game graph

---

## Up Next

Session 5: Design the SQLite database schema — three tables that will hold this data.
