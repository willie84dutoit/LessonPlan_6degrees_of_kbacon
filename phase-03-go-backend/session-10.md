# Phase 3 — Session 10: Final Verification + Git Tag
**Estimated time: 1 hour**

---

## Today's Objective

Do a complete end-to-end walkthrough of the API, fix any remaining issues,
write a short README for the backend, and tag the repository.

---

## Part 1: Full End-to-End Game Simulation

Walk through a complete game using only curl. This proves the entire API
works together as a system.

```bash
# Step 1: Start a game
curl -s localhost:8080/api/game/start | python -m json.tool
# Note the target_actor.id — write it down

# Example output: target is nm0001567 (Chuck Norris)
TARGET_ID="nm0001567"

# Step 2: Get Kevin Bacon's filmography
curl -s localhost:8080/api/actor/nm0000102/movies | python -m json.tool
# Find a movie that might connect to $TARGET_ID
# Try: A Few Good Men = tt0104257

# Step 3: Get that movie's cast
curl -s localhost:8080/api/movie/tt0104257/cast | python -m json.tool
# Look for $TARGET_ID or an actor who has appeared with them

# Step 4: Keep navigating until you find TARGET_ID in a cast

# Step 5: Submit the chain
curl -s -X POST localhost:8080/api/game/complete \
  -H "Content-Type: application/json" \
  -d "{\"chain\":[\"nm0000102\",\"tt0104257\",\"nm0000129\",\"tt0XXXXXX\",\"$TARGET_ID\"]}" \
  | python -m json.tool
```

If `"valid": true` — you have a working API.

---

## Part 2: Run the Full Test Suite

```bash
bash test_api.sh
```

All tests must pass before continuing.

---

## Part 3: `backend/README.md`

```markdown
# Six Degrees of Kevin Bacon — Backend API

Go + Gin REST API backed by SQLite.

## Requirements
- Go 1.21+
- `movies.db` in the parent `data/` directory (built in Phase 1)

## Run

```bash
cd backend
go run .
```

Server starts on `http://localhost:8080`.

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `DB_PATH` | `../data/movies.db` | Path to the SQLite database |
| `PORT` | `8080` | Server port |

## Endpoints

| Method | Path | Description |
|--------|------|-------------|
| GET | `/health` | Liveness check |
| GET | `/api/game/start` | New game: Kevin Bacon + random target |
| GET | `/api/actor/:id/movies` | Actor's filmography |
| GET | `/api/movie/:id/cast` | Movie's cast |
| POST | `/api/game/complete` | Submit and validate a chain |

## Chain Format

`POST /api/game/complete` expects:
```json
{
  "chain": ["nm0000102", "tt0087277", "nm0001567"]
}
```
Alternating actor IDs (`nmXXX`) and movie IDs (`ttXXX`).
Must start with Kevin Bacon (`nm0000102`).
```

---

## Part 4: Go Build Check

```bash
# Build a binary to verify no compile errors
go build -o bacon-api .

# Run it and test /health
./bacon-api &
curl localhost:8080/health
kill %1

# Clean up
rm bacon-api
```

---

## Part 5: Git Commit and Tag

```bash
git add .
git commit -m "phase-03: Go backend complete — 5 endpoints, CORS, error handling"
git tag v0.3-backend
```

---

## Phase 3 Retrospective

You now have a production-quality REST API. Take a moment to look at what you built:

```
GET  /health                    — 10 lines
GET  /api/game/start            — returns Kevin Bacon + random target
GET  /api/actor/:id/movies      — filmography lookup
GET  /api/movie/:id/cast        — cast lookup
POST /api/game/complete         — full chain validation with human-readable errors
```

The API:
- Validates all input before touching the database
- Returns consistent `{"error":"..."}` JSON for every error
- Handles SQL injection attempts at two layers
- Never crashes — `gin.Recovery()` catches any panic
- Supports CORS so the Vue frontend can connect

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `bash test_api.sh` passes all 10 tests
- [ ] Manual end-to-end game simulation returns `"valid": true`
- [ ] `backend/README.md` exists and is accurate
- [ ] `go build -o bacon-api .` produces a working binary
- [ ] Git tag `v0.3-backend` exists

---

## Phase 3 Complete

The backend is done. In Phase 4 you will learn Vue 3 fundamentals before
building the web frontend that connects to this API.
