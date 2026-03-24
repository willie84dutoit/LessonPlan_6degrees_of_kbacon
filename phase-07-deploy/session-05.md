# Phase 7 — Session 5: Final Smoke Test + Git Tag v1.0
**Estimated time: 45 minutes**

---

## Today's Objective

Run a complete end-to-end smoke test across all three deployed targets — the
live API, the web app, and the Android APK — then tag the production release.

---

## Part 1: API Smoke Test

Run each endpoint against the live Fly.io URL and verify the response codes
and JSON shapes:

```powershell
$API = "https://bacon-api.fly.dev"

# Health check
curl "$API/health"
# Expected: {"status":"ok"}

# Start game
curl "$API/api/game/start"
# Expected: {"start_actor":{...},"target_actor":{...}}

# Actor movies (Kevin Bacon)
curl "$API/api/actor/nm0000102/movies"
# Expected: {"actor":{...},"movies":[...]}

# Movie cast (Footloose)
curl "$API/api/movie/tt0087277/cast"
# Expected: {"movie":{...},"cast":[...]}

# Valid chain submission
curl -X POST "$API/api/game/complete" `
  -H "Content-Type: application/json" `
  -d '{"chain":["nm0000102","tt0087277","nm0000158"]}'
# Expected: {"valid":true,"degrees":1}

# Invalid chain (wrong order)
curl -X POST "$API/api/game/complete" `
  -H "Content-Type: application/json" `
  -d '{"chain":["nm0000102","nm0000158"]}'
# Expected: {"valid":false,"reason":"..."}
```

All six checks must pass before continuing.

---

## Part 2: Web App Smoke Test

Open `https://bacon.pages.dev` (your Cloudflare Pages URL) in a fresh
incognito window and complete the full game checklist:

| Step | Action | Expected |
|------|--------|----------|
| 1 | Open URL | Home screen with start and target actors |
| 2 | Click Play | Movie grid for start actor |
| 3 | Click a movie | Cast grid loads |
| 4 | Click an actor | Their movies load |
| 5 | Reach target | Gold border on target card |
| 6 | Click target | Submit button appears |
| 7 | Click Submit | Result modal (success) |
| 8 | Click Play Again | New game starts |
| 9 | Open DevTools Console | Zero errors, zero CORS warnings |
| 10 | Reload at `/game` | Game screen still loads (no 404) |

---

## Part 3: Flutter APK Smoke Test

Install the release APK (built in Phase 6 session 12 with the production URL):

```powershell
adb install build/app/outputs/flutter-apk/app-release.apk
```

Test on device:

| Step | Expected |
|------|----------|
| Open app | Home screen — actors load from live API |
| Tap Play | Movie grid renders |
| Play to completion | Result screen shows degree count |
| Tap Play Again | New game starts with different actors |

---

## Part 4: Performance Check

From the browser DevTools Network tab, record the API calls and note:

| Endpoint | Expected p50 response time |
|----------|---------------------------|
| `/api/game/start` | < 500 ms (may be slow on first cold start) |
| `/api/actor/:id/movies` | < 200 ms (simple DB query) |
| `/api/movie/:id/cast` | < 200 ms (simple DB query) |
| `/api/game/complete` | < 100 ms (in-memory validation) |

If any warm call exceeds 500 ms, check `fly logs` for slow query warnings.

---

## Part 5: Final README Update

Update the root `README.md` (create if it doesn't exist) with:

```markdown
# Six Degrees of Kevin Bacon

A game that challenges you to connect any actor to Kevin Bacon through
shared movie appearances.

## Live

- **Web app:** https://bacon.pages.dev
- **API:** https://bacon-api.fly.dev/health

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Data pipeline | Python 3, IMDb Non-Commercial Datasets |
| Backend API | Go 1.22 + Gin + SQLite (modernc) |
| Web frontend | Vue 3 + Vite + Pinia + Vue Router |
| Mobile app | Flutter 3 + Riverpod + go_router |
| Hosting | Fly.io (API) + Cloudflare Pages (web) |

## Development

See `training/` for step-by-step learning sessions.

### Quick start (backend)
\`\`\`bash
cd backend
go run main.go
\`\`\`

### Quick start (frontend)
\`\`\`bash
cd frontend
npm install && npm run dev
\`\`\`
```

---

## Part 6: Git Tag v1.0

```powershell
git add .
git commit -m "docs: final README, v1.0 production release"
git tag v1.0-deployed
git push
git push --tags
```

Verify all tags are present:

```powershell
git tag --list
```

Expected:
```
v0.1-data-pipeline
v0.2-go-basics
v0.3-backend
v0.4-vue-basics
v0.5-vue-frontend
v0.6-flutter
v1.0-deployed
```

---

## Project Complete 🎉

You have built and deployed a full-stack application from scratch:

| Phase | What you built | Tag |
|-------|---------------|-----|
| 1 — Data Pipeline | Python ETL → SQLite with BFS Bacon numbers | `v0.1` |
| 2 — Go Fundamentals | Types, structs, interfaces, HTTP, JSON | `v0.2` |
| 3 — Go Backend | REST API with Gin, all game endpoints | `v0.3` |
| 4 — Vue Fundamentals | Reactivity, Pinia, Vue Router | `v0.4` |
| 5 — Vue Frontend | Full game UI in 8 components | `v0.5` |
| 6 — Flutter | Native Android app, Riverpod, Dart | `v0.6` |
| 7 — Deploy | Fly.io + Cloudflare Pages, live in production | `v1.0` |

---

## ✅ Passing Outcome

You have passed this session (and the entire curriculum) when ALL of the
following are true:

- [ ] All 6 API smoke test checks pass
- [ ] Full web game walkthrough (10 steps) passes in incognito mode
- [ ] Flutter APK runs the game end-to-end on a real/emulated device
- [ ] `git tag v1.0-deployed` exists and is pushed to GitHub
- [ ] The web app URL is accessible from a phone or different computer

**Congratulations — you shipped it.**
