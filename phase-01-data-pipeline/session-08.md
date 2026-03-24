# Phase 1 — Session 8: Implement BFS (Breadth-First Search)
**Estimated time: 1.5 hours**

---

## Today's Objective

Understand the Breadth-First Search algorithm thoroughly, then implement it in Python
to find the shortest path from Kevin Bacon to every other reachable actor in the database.

This is the most intellectually demanding session in Phase 1. Take your time.

---

## Part 1: Understanding BFS — Read This First

### The problem
Given: a graph of actors connected through shared movies.
Find: the shortest path from Kevin Bacon to any other actor.

### Why BFS and not DFS?

**DFS (Depth-First Search)** dives deep into one branch before backtracking.
It might find *a* path, but not the *shortest* path.

**BFS** explores all nodes exactly 1 step away first, then all nodes 2 steps away,
then 3 steps, and so on. The first time BFS reaches any node, it has found the
**guaranteed shortest path** to that node.

### Visualising BFS on the actor graph

```
Kevin Bacon (degree 0)
    ↓ appeared in Footloose
    ↓ appeared in A Few Good Men
    ↓ appeared in Apollo 13 ...

All co-stars of Kevin Bacon (degree 1)
    John Lithgow, Lori Singer, Tom Cruise, Jack Nicholson, Tom Hanks ...

    ↓ all movies each of those actors appeared in

All actors 2 hops away (degree 2)
    Anyone who appeared with Cruise, Hanks, Nicholson, etc. but NOT yet seen

    ... and so on until degree 6
```

### The BFS graph is bipartite

Our graph alternates between two types of nodes: **actors** and **movies**.
- Hop from actor → movie (actor appeared in film)
- Hop from movie → actor (film has co-star)

So "1 degree of separation" = actor → movie → actor = 2 graph edges.

BFS depth 2 in our graph = 1 degree of Kevin Bacon.

### Core BFS data structures

```python
from collections import deque

queue = deque()          # nodes to visit next (FIFO — first in, first out)
visited = set()          # nodes already processed (avoid revisiting)
distances = {}           # node_id → (degree, path_list)
```

Why `deque`? A `deque` supports O(1) append to the right and O(1) pop from the left.
A regular Python list is O(n) for pop from the left. For millions of nodes, use `deque`.

---

## Part 2: Implementation

### Step 1: Create `data/bfs.py`

```python
import sqlite3
import json
from collections import deque


def get_actor_movies(conn, actor_id):
    """Return list of movie IDs the actor appeared in."""
    rows = conn.execute(
        "SELECT movie_id FROM actor_movie WHERE actor_id = ?",
        (actor_id,)
    ).fetchall()
    return [row[0] for row in rows]


def get_movie_actors(conn, movie_id):
    """Return list of actor IDs who appeared in the movie."""
    rows = conn.execute(
        "SELECT actor_id FROM actor_movie WHERE actor_id = movie_id",  # BUG: see step 2
    ).fetchall()
    return [row[0] for row in rows]


def bfs_from_kevin_bacon(conn, start_id='nm0000102', max_degree=6):
    """
    BFS from start_id across the actor-movie graph.
    Returns a dict: {actor_id: (degree, path_list)}
    path_list is a list of alternating IDs: [actor_id, movie_id, actor_id, ...]
    """
    # distances stores: actor_id → (degree, path)
    # We only track ACTOR nodes in distances (movies are intermediate)
    distances = {start_id: (0, [start_id])}

    # queue contains actor IDs to process
    queue = deque([start_id])

    actors_processed = 0

    while queue:
        actor_id = queue.popleft()
        current_degree, current_path = distances[actor_id]

        # Don't go deeper than max_degree
        if current_degree >= max_degree:
            continue

        actors_processed += 1
        if actors_processed % 10000 == 0:
            print(f"  Processed {actors_processed:,} actors, "
                  f"queue size: {len(queue):,}, "
                  f"reachable: {len(distances):,}")

        # Explore all movies this actor appeared in
        for movie_id in get_actor_movies(conn, actor_id):
            # Explore all co-stars in this movie
            for co_actor_id in get_movie_actors(conn, movie_id):
                if co_actor_id in distances:
                    continue  # already found a shorter path to this actor

                # Found a new actor — record their degree and path
                new_degree = current_degree + 1
                new_path = current_path + [movie_id, co_actor_id]
                distances[co_actor_id] = (new_degree, new_path)
                queue.append(co_actor_id)

    return distances
```

### Step 2: Fix the bug

Look at `get_movie_actors()` — it has a bug. The SQL is wrong.
Find it and fix it.

Hint: the WHERE clause is comparing the wrong things.

The correct query is:
```sql
SELECT actor_id FROM actor_movie WHERE movie_id = ?
```

### Step 3: Add a main block to test BFS

```python
if __name__ == '__main__':
    conn = sqlite3.connect('movies.db')

    print("Running BFS from Kevin Bacon...")
    print("(This may take 10-30 minutes on the full dataset)\n")

    distances = bfs_from_kevin_bacon(conn)

    print(f"\nBFS complete. Reached {len(distances):,} actors.")

    # Check Chuck Norris
    # Find Chuck Norris's ID first
    chuck = conn.execute(
        "SELECT id FROM actors WHERE name = 'Chuck Norris'"
    ).fetchone()

    if chuck:
        chuck_id = chuck[0]
        if chuck_id in distances:
            degree, path = distances[chuck_id]
            # Resolve IDs to names for readable output
            print(f"\nChuck Norris Bacon number: {degree}")
            print("Path:")
            for i, node_id in enumerate(path):
                if i % 2 == 0:  # actor (even index)
                    name = conn.execute(
                        "SELECT name FROM actors WHERE id = ?", (node_id,)
                    ).fetchone()[0]
                    print(f"  Actor:  {name}")
                else:  # movie (odd index)
                    title = conn.execute(
                        "SELECT title FROM movies WHERE id = ?", (node_id,)
                    ).fetchone()[0]
                    print(f"  Movie:  {title}")
        else:
            print("Chuck Norris is not reachable from Kevin Bacon in this dataset.")
    else:
        print("Chuck Norris not found in actors table.")

    conn.close()
```

### Step 4: Run BFS (test on a small subset first)

Before running on the full database, test on a tiny subset so you can see
if the algorithm is working:

Temporarily change `max_degree=2` and run:

```bash
cd data
python bfs.py
```

You should see actors being processed and a growing reachable count.
Check the Chuck Norris output — is the path logical?

Once you are satisfied the algorithm works, restore `max_degree=6` and let it run
fully. **This will take 10–30 minutes on the full dataset.** That is normal.

---

## Concepts Learned

- **Graph traversal** — systematically visiting every node in a connected graph
- **BFS vs DFS** — BFS guarantees shortest path; DFS does not
- **Bipartite traversal** — alternating between two types of nodes (actors and movies)
- **`collections.deque`** — why a deque is used instead of a list for a queue
- **Visited set** — preventing infinite loops in cyclic graphs
- **Path recording** — storing the full path, not just the distance

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `data/bfs.py` exists with correct `bfs_from_kevin_bacon()` function
- [ ] The bug in `get_movie_actors()` is identified and fixed
- [ ] BFS runs without errors on `max_degree=2`
- [ ] You can explain to someone what BFS does differently from DFS in one minute
- [ ] Chuck Norris appears in the output with a path printed (may need to test on small degree first)
- [ ] You understand why `degree` counts only actor hops, not movie hops

---

## Up Next

Session 9: Save the BFS results to the `bacon_numbers` table so the Go API can
look them up instantly without re-running BFS.
