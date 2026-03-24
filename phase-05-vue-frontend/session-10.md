# Phase 5 — Session 10: Final Integration Test + Git Tag
**Estimated time: 45 minutes**

---

## Today's Objective

Do a complete end-to-end walkthrough of the game, fix any remaining issues,
then tag the release.

---

## Part 1: Pre-Flight Checklist

Verify the backend is running before starting:

```powershell
# In the backend/ directory:
.\bacon-api.exe
# or: go run main.go
```

Check:
```
curl http://localhost:8080/health
# Expected: {"status":"ok"}
```

Start the Vue dev server:

```powershell
# In the frontend/ directory:
npm run dev
```

---

## Part 2: Full Game Walkthrough

Open `http://localhost:5173` and play a full game:

| Step | Action | Expected Behaviour |
|------|--------|--------------------|
| 1 | Page loads | Kevin Bacon's movies appear, target actor shown in banner |
| 2 | Click a movie | Cast grid fades in with directional animation |
| 3 | Click an actor | Movie grid fades back in for that actor |
| 4 | Chain bar | Blue actor chips and green movie chips, degree counter updates |
| 5 | Target found | Gold border on target actor card, "TARGET" badge visible |
| 6 | Click target actor | Submit button pops in with scale animation |
| 7 | Click Submit | POST fires, success modal appears with chain replay |
| 8 | Play Again | Modal closes, new game starts with new actors |
| 9 | Network offline | Error box appears with Retry button |
| 10 | Retry (online) | Request succeeds, error clears |

If any step fails, debug and fix before proceeding to the tag.

---

## Part 3: Component File Checklist

Ensure all components exist:

```
frontend/src/
├── App.vue                    ← app shell, wires all components
├── main.js                    ← createApp + Pinia + Router
├── style.css                  ← global styles and animations
├── stores/
│   └── game.js                ← full Pinia game store
├── services/
│   └── api.js                 ← startGame / getActorMovies / getMovieCast / completeGame
└── components/
    ├── MovieGrid.vue           ← session 2: clickable movie grid
    ├── CastGrid.vue            ← session 3: clickable cast grid
    ├── ChainBar.vue            ← session 5: chain path + degree counter
    ├── TargetBanner.vue        ← session 6: target name + Submit button
    ├── ResultModal.vue         ← session 7: success / failure modal
    ├── LoadingOverlay.vue      ← session 8: global spinner overlay
    └── ErrorMessage.vue        ← session 8: inline error + Retry button
```

---

## Part 4: Build for Production

Run the production build to confirm no TypeScript / Vite errors:

```powershell
npm run build
# Should complete with:
# ✓ built in Xms
# dist/index.html
# dist/assets/index-[hash].js
```

Preview the production build locally:

```powershell
npm run preview
# Opens http://localhost:4173
```

Repeat the walkthrough in the preview build to catch any env-specific issues.

---

## Part 5: Cross-Origin Test

By default Vue dev server proxies API calls. In production the frontend and
backend may be on different origins. Confirm the backend's CORS config allows
the Cloudflare Pages domain you'll use later.

In `backend/middleware/middleware.go`, verify:

```go
config.AllowOrigins = []string{
    "http://localhost:5173",
    "http://localhost:4173",
    // Cloudflare Pages URL will go here in Phase 7
}
```

---

## Part 6: Git Tag

```powershell
git add .
git commit -m "feat: complete Vue frontend with all game components"
git tag v0.5-vue-frontend
git log --oneline -5
```

Expected output (approximately):

```
abc1234 feat: complete Vue frontend with all game components
def5678 feat: Go backend complete
ghi9012 feat: Python ETL pipeline complete
```

---

## Phase 5 Summary

You have built a fully functional web frontend for the Six Degrees of Kevin
Bacon game:

| Component | Purpose |
|-----------|---------|
| `MovieGrid.vue` | Clicking a movie loads its cast |
| `CastGrid.vue` | Clicking an actor loads their movies |
| `ChainBar.vue` | Visualises the growing chain path |
| `TargetBanner.vue` | Shows the target and reveals Submit |
| `ResultModal.vue` | Success/failure result with chain replay |
| `LoadingOverlay.vue` | Blocks interaction during API calls |
| `ErrorMessage.vue` | Inline error with Retry button |
| `game.js` (Pinia) | Single source of truth for all game state |
| `api.js` | Centralised fetch calls — no fetch in components |

**Tech used:** Vue 3, Vite, Pinia, Vue Router 4, CSS Grid, `<Transition>`

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] Full walkthrough (all 10 steps in Part 2) passes without issues
- [ ] `npm run build` completes without errors
- [ ] Production preview (`npm run preview`) is also playable
- [ ] `git tag v0.5-vue-frontend` exists in the repository

---

## Up Next

**Phase 6: Flutter** — rebuild the game as a native mobile app using the same
Go API you just tested.
