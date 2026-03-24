# Phase 1 — Session 2: Filter Actors from name.basics
**Estimated time: 1 hour**

---

## Today's Objective

Write a Python function that reads `name.basics.tsv.gz` and returns only the rows for
people who are actors or actresses, keeping only the columns you actually need.

---

## Background

`name.basics.tsv.gz` contains ~13 million rows — directors, writers, composers,
producers, and actors all mixed together. You only want actors and actresses.

The `primaryProfession` column contains a comma-separated list of roles.
Examples:
- `"actor,producer,director"` → keep this (is an actor)
- `"actress,soundtrack"` → keep this (is an actress)
- `"director,writer"` → skip this (not an actor)
- `"miscellaneous"` → skip
- `\N` → skip (unknown)

### Columns to keep
| Column | Why |
|---|---|
| `nconst` | Unique ID — links to `title.principals` |
| `primaryName` | The display name in the game UI |

You do NOT need `birthYear`, `deathYear`, `knownForTitles` — drop them now
to keep memory usage low.

---

## Step-by-Step Instructions

### Step 1: Create `data/import.py`

This will be your main ETL script. You will add to it in sessions 2–6.

```python
import gzip
import csv

# ─────────────────────────────────────────────
# STEP 1: Load actors from name.basics.tsv.gz
# ─────────────────────────────────────────────

def load_actors(filepath):
    """
    Read name.basics.tsv.gz and return a list of (nconst, primaryName) tuples
    for people whose primaryProfession includes 'actor' or 'actress'.
    """
    actors = []
    target_professions = {'actor', 'actress'}

    with gzip.open(filepath, 'rt', encoding='utf-8') as f:
        reader = csv.DictReader(f, delimiter='\t')
        for row in reader:
            professions_raw = row['primaryProfession']

            # IMDb uses \N for missing values — skip those rows
            if professions_raw == r'\N':
                continue

            # primaryProfession is comma-separated: "actor,producer"
            professions = set(professions_raw.split(','))

            # Keep the row if any profession is actor or actress
            if professions & target_professions:
                actors.append((
                    row['nconst'],
                    row['primaryName'],
                ))

    return actors


if __name__ == '__main__':
    print("Loading actors...")
    actor_rows = load_actors('name.basics.tsv.gz')
    print(f"Found {len(actor_rows):,} actors/actresses")
    print("Sample:", actor_rows[:5])
```

### Step 2: Run it

```bash
cd data
python import.py
```

This will take 1–3 minutes — it is reading ~13 million rows line by line.

### Step 3: Check the output

You should see something like:
```
Found 2,847,133 actors/actresses
Sample: [('nm0000001', 'Fred Astaire'), ('nm0000002', 'Lauren Bacall'), ...]
```

The exact count will vary but should be in the millions.

### Step 4: Verify Kevin Bacon is included

Add this check temporarily:

```python
# Verify Kevin Bacon is present
kb = [row for row in actor_rows if row[0] == 'nm0000102']
print("Kevin Bacon found:", kb)
```

---

## Concepts Learned

- **`csv.DictReader`** — reads each TSV row as a dictionary keyed by column header
  (easier than indexing by position like `row[0]`, `row[1]`)
- **Set intersection (`&`)** — `{'actor', 'producer'} & {'actor', 'actress'}` returns
  `{'actor'}`. Truthy if any match exists — a clean one-liner check.
- **`\N` handling** — always check for IMDb's null sentinel before processing a column
- **Memory note** — you are building a list of tuples in RAM. Two million tuples of
  two short strings is roughly 300–400MB. This is fine. If you were working with
  billions of rows you would stream directly to the database instead.

---

## Understanding the Data Size

At this point `actor_rows` has ~2–3 million entries. The final database will be much
smaller because in Session 4 you will cross-reference against which actors actually
appear in the filtered movies. Most of those 2+ million people have appeared only in
obscure titles you will filter out.

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `load_actors()` function exists in `data/import.py`
- [ ] Running `import.py` prints a count of actors without errors
- [ ] The count is above 1,000,000 (if it is much lower, your profession filter is wrong)
- [ ] Kevin Bacon with ID `nm0000102` is confirmed present in the list
- [ ] You understand what `csv.DictReader` does differently from `csv.reader`

---

## Up Next

Session 3: Filter `title.basics.tsv.gz` to keep only movies (not TV shows).
