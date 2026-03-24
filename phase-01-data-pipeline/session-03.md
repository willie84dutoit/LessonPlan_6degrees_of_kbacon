# Phase 1 — Session 3: Filter Movies from title.basics
**Estimated time: 1 hour**

---

## Today's Objective

Add a second function to `import.py` that reads `title.basics.tsv.gz` and returns
only rows that are actual theatrical movies released in 1970 or later, discarding
TV shows, short films, documentaries, and anything too old to be relevant.

---

## Background

`title.basics.tsv.gz` contains ~10 million rows covering everything IMDb tracks:
feature films, TV episodes, TV series, mini-series, short films, video games,
TV movies, documentaries, and more. You only want `titleType == "movie"`.

### Why filter by year (≥ 1970)?
- Kevin Bacon was born in 1958. His earliest films are from the late 1970s.
- Very old films have tiny casts and rarely connect to modern actors.
- Filtering to post-1970 reduces the dataset significantly without losing
  any useful connections within 6 degrees.

### Columns to keep
| Column | Why |
|---|---|
| `tconst` | Unique ID — links to `title.principals` |
| `primaryTitle` | The display name in the game UI |
| `startYear` | Shown to players to disambiguate similarly named movies |

### IMDb `titleType` values (for reference)
- `movie` ← **KEEP this one**
- `tvSeries`, `tvEpisode`, `tvMovie`, `tvMiniSeries`, `tvSpecial` ← skip
- `short`, `videoGame`, `video`, `musicVideo` ← skip

---

## Step-by-Step Instructions

### Step 1: Add `load_movies()` to `data/import.py`

```python
# ─────────────────────────────────────────────
# STEP 2: Load movies from title.basics.tsv.gz
# ─────────────────────────────────────────────

def load_movies(filepath, min_year=1970):
    """
    Read title.basics.tsv.gz and return a list of (tconst, primaryTitle, year)
    tuples for theatrical movies released in min_year or later.
    """
    movies = []

    with gzip.open(filepath, 'rt', encoding='utf-8') as f:
        reader = csv.DictReader(f, delimiter='\t')
        for row in reader:
            # Only keep theatrical movies
            if row['titleType'] != 'movie':
                continue

            # Handle missing year (\N)
            year_raw = row['startYear']
            if year_raw == r'\N':
                continue

            year = int(year_raw)
            if year < min_year:
                continue

            movies.append((
                row['tconst'],
                row['primaryTitle'],
                year,
            ))

    return movies
```

### Step 2: Update the `__main__` block

```python
if __name__ == '__main__':
    print("Loading actors...")
    actor_rows = load_actors('name.basics.tsv.gz')
    print(f"Found {len(actor_rows):,} actors/actresses")

    print("\nLoading movies...")
    movie_rows = load_movies('title.basics.tsv.gz')
    print(f"Found {len(movie_rows):,} movies (1970+)")
    print("Sample:", movie_rows[:5])
```

### Step 3: Run and check

Expected output (approximate):
```
Found 2,847,133 actors/actresses
Found 312,000 movies (1970+)
Sample: [('tt0066892', 'Fiddler on the Roof', 1971), ...]
```

Your movie count will be somewhere in the hundreds of thousands.

### Step 4: Spot-check a known movie

Add a quick sanity check — find "Footloose" (Kevin Bacon's famous 1984 film):

```python
footloose = [m for m in movie_rows if 'Footloose' in m[1] and m[2] == 1984]
print("Footloose found:", footloose)
```

Note: there may be more than one movie with "Footloose" in the title. The 1984
original should have tconst `tt0087277`.

---

## Concepts Learned

- **Type coercion** — IMDb stores `startYear` as a string. You must convert to `int`
  with `int(year_raw)` before comparing numerically. Always check for `\N` first
  or the `int()` call will raise a ValueError.
- **Filtering at read time** — using `continue` to skip rows as you read them is
  more memory-efficient than loading everything and filtering afterwards.
- **`csv.DictReader` reuse** — the same pattern from Session 2 applies here.
  Once you know the pattern, applying it to a new file is fast.

---

## Common Mistakes

**Mistake:** Comparing `year_raw >= '1970'` as a string comparison.
- `'1969' >= '1970'` is False ✓
- `'200' >= '1970'` is False ✗ (string comparison goes char by char)
- Always convert to `int` before numeric comparison.

**Mistake:** Forgetting to check for `\N` before calling `int()`.
- `int('\N')` raises `ValueError` and crashes the script.
- Always guard with `if year_raw == r'\N': continue`.

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `load_movies()` function is added to `data/import.py`
- [ ] Running `import.py` prints a movie count greater than 100,000
- [ ] Footloose (1984, tconst `tt0087277`) is confirmed present in the list
- [ ] You can explain why `int(year_raw)` is needed instead of comparing strings
- [ ] Script runs without any errors or exceptions

---

## Up Next

Session 4: Filter `title.principals.tsv.gz` to keep only actor-movie links that
connect the actors from Session 2 to the movies from Session 3.
