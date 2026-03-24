# Phase 1: Data Pipeline — Overview
**Weeks 1–2 | 10 Sessions | Python + SQLite**

---

## Phase Goal

Build the foundation that the entire game runs on. By the end of this phase you will
have a real SQLite database, populated from free IMDb data, with every actor's
connection to Kevin Bacon precomputed and ready to query instantly.

---

## Why This Phase Comes First

You already know Python. This phase lets you make real progress on the project while
learning only one new thing (SQLite + SQL). You will also encounter the core computer
science concept of the whole project — graph traversal and BFS — before writing a
single line of Go or Vue.

---

## What You Will Build

```
data/
├── import.py       ← Filters and loads IMDb TSV files into SQLite
├── bfs.py          ← BFS algorithm, populates bacon_numbers table
└── movies.db       ← The SQLite database file (created by the scripts)
```

---

## Concepts Introduced This Phase

| Concept | Session |
|---|---|
| TSV files and parsing with Python | 1 |
| Filtering large datasets | 2–4 |
| Relational database design | 5 |
| SQL: CREATE, INSERT, SELECT, JOIN | 5–7 |
| Database indexes | 7 |
| Transactions | 6 |
| Graphs (nodes and edges) | 8 |
| BFS algorithm | 8 |
| Precomputation | 9 |

---

## Sessions

| # | Topic | Key Output |
|---|---|---|
| 1 | Download & explore IMDb files | Understand all column names |
| 2 | Filter actors | `actor_rows` list in Python |
| 3 | Filter movies | `movie_rows` list in Python |
| 4 | Filter actor-movie links | `link_rows` list in Python |
| 5 | Design SQLite schema | Three CREATE TABLE statements |
| 6 | Load data into SQLite | Populated database file |
| 7 | Add indexes and verify | Fast queries, Kevin Bacon's filmography visible |
| 8 | Implement BFS | Shortest path function in Python |
| 9 | Store BFS results | `bacon_numbers` table populated |
| 10 | Final verification | KB → Chuck Norris = 3, CLI query tool |

---

## Phase Passing Outcome

- [ ] `data/movies.db` exists and is under 500MB
- [ ] Kevin Bacon (ID `nm0000102`) is in the `actors` table
- [ ] A SQL query returns Kevin Bacon's real filmography
- [ ] `bacon_numbers` table is populated with at least 50,000 actors
- [ ] Confirmed: Kevin Bacon → Chuck Norris = 3 degrees
- [ ] Git commit tagged `v0.1-data`
