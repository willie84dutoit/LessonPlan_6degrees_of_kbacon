# Phase 1 — Session 1: Download & Explore the IMDb Dataset
**Estimated time: 1–1.5 hours**

---

## Today's Objective

Download the three free IMDb dataset files and write a Python script that reads and
prints the first few rows of each one so you understand exactly what data is available
before writing a single line of filtering logic.

---

## Background

IMDb (Internet Movie Database) publishes a subset of their data for free at:
**https://datasets.imdb.com/**

No account needed. No API key. Just download.

The files are compressed with gzip (`.tsv.gz`). Python's standard library can read
gzip files directly without decompressing them first.

### Files You Need

| Filename | What It Contains |
|---|---|
| `name.basics.tsv.gz` | Every person IMDb knows about — actors, directors, writers, etc. |
| `title.basics.tsv.gz` | Every title — movies, TV shows, short films, etc. |
| `title.principals.tsv.gz` | Who was involved in each title (actor, director, writer…) |

### Key IDs
- Every person has an **nconst** — a unique ID like `nm0000102`
- Every title has a **tconst** — a unique ID like `tt0087277`
- Kevin Bacon's nconst is: **`nm0000102`**

---

## Step-by-Step Instructions

### Step 1: Create the data folder

In your project root, create a `data/` folder. This is where all data files and scripts live.

### Step 2: Download the files

Go to https://datasets.imdb.com/ and download these three files into your `data/` folder:
- `name.basics.tsv.gz`
- `title.basics.tsv.gz`
- `title.principals.tsv.gz`

> **Note:** These files are large. `title.principals.tsv.gz` is ~700MB compressed.
> The download may take 10–20 minutes depending on your connection.

### Step 3: Create `data/explore.py`

```python
import gzip
import csv

def peek(filename, num_rows=5):
    """Print the first num_rows rows of a gzipped TSV file."""
    print(f"\n{'='*60}")
    print(f"FILE: {filename}")
    print(f"{'='*60}")

    with gzip.open(filename, 'rt', encoding='utf-8') as f:
        reader = csv.reader(f, delimiter='\t')
        headers = next(reader)
        print(f"COLUMNS ({len(headers)}): {headers}")
        print()
        for i, row in enumerate(reader):
            if i >= num_rows:
                break
            # Print each column with its header name
            for header, value in zip(headers, row):
                print(f"  {header:25s}: {value}")
            print()


if __name__ == '__main__':
    peek('name.basics.tsv.gz')
    peek('title.basics.tsv.gz')
    peek('title.principals.tsv.gz')
```

### Step 4: Run it

```bash
cd data
python explore.py
```

### Step 5: Understand what you see

After running, answer these questions in a comment at the bottom of `explore.py`:

For `name.basics`:
- What column holds the person's unique ID?
- What column holds their name?
- What column lists their professions?

For `title.basics`:
- What column holds the title's unique ID?
- What column tells you if it's a movie vs a TV show vs a short film?
- What column has the release year?

For `title.principals`:
- What column holds the title ID?
- What column holds the person ID?
- What column describes their role (actor, director, etc.)?

### Step 6: Find Kevin Bacon manually

Add this to `explore.py` and run it:

```python
def find_kevin_bacon(filename):
    """Search name.basics for Kevin Bacon and print his row."""
    print("\nSearching for Kevin Bacon...")
    with gzip.open(filename, 'rt', encoding='utf-8') as f:
        reader = csv.reader(f, delimiter='\t')
        headers = next(reader)
        for row in reader:
            if 'Kevin Bacon' in row:
                for header, value in zip(headers, row):
                    print(f"  {header:25s}: {value}")
                return
    print("Not found.")

find_kevin_bacon('name.basics.tsv.gz')
```

Write down his `nconst` value — you will use it throughout the entire project.

---

## Concepts Learned

- **TSV format** — tab-delimited text files, read with `csv.reader(delimiter='\t')`
- **gzip.open()** — reading compressed files without decompressing to disk
- **`\N` in IMDb data** — IMDb uses `\N` to represent NULL / missing values
- **nconst / tconst** — IMDb's ID system for people and titles

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] All three `.tsv.gz` files are downloaded into the `data/` folder
- [ ] `explore.py` runs without errors and prints rows from all three files
- [ ] You can name all the columns in `name.basics` from memory (without looking)
- [ ] You have confirmed Kevin Bacon's nconst is `nm0000102` by running your script
- [ ] You have answered the 7 "understand what you see" questions in a comment

---

## Up Next

Session 2: Filter `name.basics` to keep only actors and actresses.
