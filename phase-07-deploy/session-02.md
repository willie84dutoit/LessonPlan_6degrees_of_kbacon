# Phase 7 — Session 2: Deploy to Fly.io
**Estimated time: 1 hour**

---

## Today's Objective

Deploy the Go API to Fly.io, attach a persistent volume for the SQLite
database, upload the database file, and verify the live API works.

---

## Part 1: Create a Persistent Volume

SQLite stores data in a single file. Fly.io's Machine-based apps restart
fresh from the Docker image on every deploy — anything not on a volume is
lost. Create a persistent volume for the database:

```powershell
fly volumes create bacon_db --size 1 --region lhr --app bacon-api
```

> `--size 1` = 1 GB (free tier allows up to 3 GB total).
> Replace `lhr` with your chosen region.

---

## Part 2: Update `fly.toml` for the Volume

Edit `backend/fly.toml` and add the volume mount:

```toml
app = 'bacon-api'
primary_region = 'lhr'

[env]
  DB_PATH = '/data/bacon.db'

[[mounts]]
  source = 'bacon_db'
  destination = '/data'

[http_service]
  internal_port = 8080
  force_https = true
  auto_stop_machines = true
  auto_start_machines = true
  min_machines_running = 0

  [http_service.concurrency]
    type = 'connections'
    hard_limit = 25
    soft_limit = 20

[[vm]]
  size = 'shared-cpu-1x'
  memory = '256mb'
```

The `[env]` section sets `DB_PATH` to `/data/bacon.db` at runtime, which
maps to the mounted volume.

---

## Part 3: Deploy the App

```powershell
fly deploy
```

This builds the Docker image, pushes it to Fly's registry, and starts a
Machine. Watch the output — it should end with:

```
--> v1 deployed successfully
```

Check the app is running:

```powershell
fly status --app bacon-api
```

---

## Part 4: Upload the Database File

The volume exists but the database is empty. Upload your local `bacon.db`:

```powershell
fly sftp put ./bacon.db /data/bacon.db --app bacon-api
```

Alternatively, open an interactive SFTP shell:

```powershell
fly ssh sftp shell --app bacon-api
# Then from the sftp prompt:
put bacon.db /data/bacon.db
exit
```

---

## Part 5: Verify the Live API

```powershell
curl https://bacon-api.fly.dev/health
# Expected: {"status":"ok"}

curl https://bacon-api.fly.dev/api/game/start
# Expected: JSON with real actors

curl "https://bacon-api.fly.dev/api/actor/nm0000102/movies"
# Expected: Kevin Bacon's movies
```

---

## Part 6: Check Logs

If something isn't working, check the logs:

```powershell
fly logs --app bacon-api
```

Common issues:

| Error | Cause | Fix |
|-------|-------|-----|
| `unable to open database` | `DB_PATH` wrong or volume not mounted | Check `fly.toml` `[[mounts]]` and `[env]` |
| `port 8080 not responding` | App crashed on startup | Check `fly logs` for panic |
| `404 on all routes` | Router not wired correctly | Check `routes/routes.go` |

---

## Part 7: Auto-Stop Behaviour

`auto_stop_machines = true` means the Machine stops when there is no traffic
for ~5 minutes. The first request after idle takes ~2–3 seconds to cold start.
This is fine for a hobby project and keeps cost at $0.

---

## Concepts Practiced

- **Fly.io Volumes** — persistent storage that survives deploys
- **`[env]` in fly.toml** — non-secret environment variables
- **`fly sftp`** — securely copy files to/from a running Machine
- **Cold start** — trade-off between cost (auto-stop) and latency (warm start)

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `fly deploy` completes successfully
- [ ] `curl https://bacon-api.fly.dev/health` returns `{"status":"ok"}`
- [ ] `curl https://bacon-api.fly.dev/api/game/start` returns real actors
- [ ] `fly logs` shows no errors during startup

---

## Up Next

Session 3: Deploy the Vue frontend to Cloudflare Pages.
