# Phase 3 — Session 9: Error Handling Polish
**Estimated time: 1 hour**

---

## Today's Objective

Review every endpoint for edge cases, ensure all error responses are consistent
JSON, and write a structured test script so you can verify the whole API
in one command.

---

## Part 1: Audit Every Endpoint

Work through this checklist for each endpoint.
For each case, run the curl command and verify the response is correct JSON,
not an HTML error page or an empty body.

### `GET /health`
```bash
curl -s localhost:8080/health
# ✓ {"status":"ok"}
```

### `GET /api/game/start`
```bash
# Normal case
curl -s localhost:8080/api/game/start | python -m json.tool
# ✓ start_actor = Kevin Bacon, target_actor varies
```

### `GET /api/actor/:id/movies`
```bash
# Valid actor
curl -s localhost:8080/api/actor/nm0000102/movies | python -m json.tool

# Unknown actor
curl -s localhost:8080/api/actor/nm0000001/movies
# ✓ {"error":"actor not found: nm0000001"} — or "Kevin Bacon" if that ID is him

# Malformed ID (too short, no nm prefix)
curl -s "localhost:8080/api/actor/bad/movies"
# ✓ {"error":"invalid actor ID format: bad"} — HTTP 400

# ID with SQL injection attempt (harmless due to parameterised query)
curl -s "localhost:8080/api/actor/nm0000102%27%20OR%201=1/movies"
# ✓ {"error":"invalid actor ID format: ..."} — caught by isValidPersonID
```

### `GET /api/movie/:id/cast`
```bash
# Valid movie (Footloose)
curl -s localhost:8080/api/movie/tt0087277/cast | python -m json.tool

# Unknown movie
curl -s localhost:8080/api/movie/tt0000001/cast
# ✓ 404 JSON

# Malformed ID
curl -s "localhost:8080/api/movie/notanid/cast"
# ✓ 400 JSON
```

### `POST /api/game/complete`
```bash
# Missing body
curl -s -X POST localhost:8080/api/game/complete \
  -H "Content-Type: application/json"
# ✓ 400 {"error":"invalid request body: ..."}

# Wrong Content-Type (no header)
curl -s -X POST localhost:8080/api/game/complete \
  -d '{"chain":["nm0000102","tt0087277","nm0001567"]}'
# ✓ 400 {"error":"..."}

# Chain too short
curl -s -X POST localhost:8080/api/game/complete \
  -H "Content-Type: application/json" \
  -d '{"chain":["nm0000102"]}'
# ✓ 400 {"error":"chain must contain at least 3 elements"}

# Chain even length
curl -s -X POST localhost:8080/api/game/complete \
  -H "Content-Type: application/json" \
  -d '{"chain":["nm0000102","tt0087277"]}'
# ✓ 400 {"error":"chain length must be odd ..."}
```

---

## Part 2: A Shell Test Script

Create `backend/test_api.sh`:

```bash
#!/bin/bash
# Quick smoke test for all API endpoints
# Run with: bash test_api.sh

BASE="http://localhost:8080"
PASS=0
FAIL=0

check() {
    local desc="$1"
    local expected="$2"
    local actual="$3"

    if echo "$actual" | grep -q "$expected"; then
        echo "  PASS: $desc"
        PASS=$((PASS + 1))
    else
        echo "  FAIL: $desc"
        echo "        Expected to contain: $expected"
        echo "        Got: $actual"
        FAIL=$((FAIL + 1))
    fi
}

echo "=== API Smoke Tests ==="

check "health" \
    '"status":"ok"' \
    "$(curl -s $BASE/health)"

check "game/start has start_actor" \
    '"start_actor"' \
    "$(curl -s $BASE/api/game/start)"

check "game/start Kevin Bacon is start" \
    'nm0000102' \
    "$(curl -s $BASE/api/game/start)"

check "actor/movies valid" \
    '"movies"' \
    "$(curl -s $BASE/api/actor/nm0000102/movies)"

check "actor/movies 404" \
    '"error"' \
    "$(curl -s $BASE/api/actor/nm0000001/movies)"

check "actor/movies bad ID 400" \
    '"error"' \
    "$(curl -s $BASE/api/actor/BADID/movies)"

check "movie/cast valid" \
    '"cast"' \
    "$(curl -s $BASE/api/movie/tt0087277/cast)"

check "movie/cast 404" \
    '"error"' \
    "$(curl -s $BASE/api/movie/tt0000001/cast)"

check "game/complete empty body 400" \
    '"error"' \
    "$(curl -s -X POST $BASE/api/game/complete -H 'Content-Type: application/json')"

check "game/complete short chain 400" \
    '"error"' \
    "$(curl -s -X POST $BASE/api/game/complete -H 'Content-Type: application/json' -d '{\"chain\":[\"nm0000102\"]}')"

echo ""
echo "Results: $PASS passed, $FAIL failed"
```

Run it (with the server already running):
```bash
bash test_api.sh
```

All 10 tests should pass.

---

## Part 3: Consistent Error Format

Every error response in the API should be `{"error": "..."}`. Review your handlers
and confirm none return:
- Plain text strings
- HTML error pages
- Empty bodies
- Inconsistent key names (`"message"` vs `"error"`)

If you find any inconsistencies, fix them now. The Vue and Flutter frontends will
parse the `"error"` key to display error messages.

---

## Concepts Learned

- **Smoke testing** — quick verification that all endpoints are alive and returning expected structure
- **Shell test script** — a repeatable, zero-dependency way to test a REST API
- **Consistent error format** — the frontend expects `{"error":"..."}` every time
- **Security note** — SQL injection attempts are blocked at two layers: `isValidPersonID` and `?` placeholders

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `bash test_api.sh` reports 10/10 tests passing
- [ ] Every error response body contains an `"error"` key (not `"message"`)
- [ ] No endpoint returns an empty body or HTML on error
- [ ] `go build ./...` compiles cleanly

---

## Up Next

Session 10: Final verification, integration test, and git tag `v0.3-backend`.
