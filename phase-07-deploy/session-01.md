# Phase 7 — Session 1: Containerise the Go API
**Estimated time: 1 hour**

---

## Today's Objective

Write a `Dockerfile` for the Go API using a multi-stage build, test it
locally with Docker, and prepare it for Fly.io.

---

## Part 1: Why Docker?

Fly.io deploys containerised applications. Docker packages your binary and
the SQLite database file together, ensuring the exact same environment runs
both locally and in production.

---

## Part 2: Multi-Stage `Dockerfile`

Create `backend/Dockerfile`:

```dockerfile
# ── Stage 1: Build ────────────────────────────────────────────────────
FROM golang:1.22-alpine AS builder

WORKDIR /app

# Download dependencies first (cached separately from source)
COPY go.mod go.sum ./
RUN go mod download

# Copy source and build
COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -ldflags="-w -s" -o bacon-api .

# ── Stage 2: Runtime ──────────────────────────────────────────────────
FROM alpine:3.19

# ca-certificates for HTTPS outbound (optional here, good practice)
RUN apk --no-cache add ca-certificates

WORKDIR /app

# Copy the compiled binary from stage 1
COPY --from=builder /app/bacon-api .

# The database file will be mounted via a Fly.io volume (see session 2)
# For local testing, bind-mount the db file

EXPOSE 8080

CMD ["./bacon-api"]
```

> `CGO_ENABLED=0` is required because `modernc.org/sqlite` is a pure-Go SQLite
> implementation — it does not need CGO. The resulting binary is fully static.

---

## Part 3: `.dockerignore`

Create `backend/.dockerignore` to keep the image small:

```
*.db
*.db-shm
*.db-wal
*.md
.git
Dockerfile
.dockerignore
test_api.sh
```

> The database `.db` file is excluded from the image — it will be on a
> persistent volume at runtime.

---

## Part 4: Build and Test Locally

```powershell
# From the backend/ directory
docker build -t bacon-api:local .

# Run with the database file mounted from your local directory
docker run --rm -p 8080:8080 `
  -v "${PWD}/bacon.db:/app/bacon.db" `
  -e DB_PATH=/app/bacon.db `
  bacon-api:local
```

Verify:

```powershell
curl http://localhost:8080/health
# Expected: {"status":"ok"}

curl http://localhost:8080/api/game/start
# Expected: JSON with start_actor and target_actor
```

---

## Part 5: Make DB Path Configurable

The database path needs to switch between local and production. Update
`backend/main.go` to read from an environment variable:

```go
import "os"

func main() {
    dbPath := os.Getenv("DB_PATH")
    if dbPath == "" {
        dbPath = "./bacon.db"   // default for local development
    }

    store, err := db.Open(dbPath)
    // ...
}
```

And update `db/db.go` to accept the path:

```go
func Open(path string) (*Store, error) {
    database, err := sql.Open("sqlite", path)
    // ...
}
```

---

## Part 6: Initialise Fly.io App

```powershell
cd backend
fly launch --no-deploy
```

Fly.io will:
1. Detect this is a Go app (or use the Dockerfile)
2. Ask for an app name — enter `bacon-api`
3. Ask for a region — choose the nearest one
4. Generate `fly.toml`

Check `fly.toml` was created and contains:

```toml
app = 'bacon-api'
primary_region = 'lhr'   # or your chosen region

[http_service]
  internal_port = 8080
  force_https = true
  auto_stop_machines = true
  auto_start_machines = true

[[vm]]
  size = 'shared-cpu-1x'
  memory = '256mb'
```

---

## Concepts Practiced

- **Multi-stage Docker build** — builder image discarded; only the binary ships
- **`CGO_ENABLED=0`** — statically linked binary with no C dependencies
- **`-ldflags="-w -s"`** — strip debug symbols, reduces binary size ~30%
- **Environment variable for config** — same binary, different config per environment

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `docker build` completes without errors
- [ ] `docker run` starts the server and `/health` returns `{"status":"ok"}`
- [ ] `/api/game/start` returns real actor data from the mounted database
- [ ] `fly.toml` exists in `backend/`

---

## Up Next

Session 2: Deploy to Fly.io with a persistent volume for the SQLite database.
