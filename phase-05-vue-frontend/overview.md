# Phase 5 — Vue Frontend Overview
**Phase duration: ~2 weeks (10 sessions × ~1 hour)**

---

## Phase Goal

Build the complete web game UI. By the end of this phase, players can open the
app in a browser, receive a target actor, navigate through movies and actors by
clicking, and submit their chain for validation.

---

## What You Will Build

```
┌─────────────────────────────────────────────────────────────┐
│  Six Degrees of Kevin Bacon                      [New Game]  │
├─────────────────────────────────────────────────────────────┤
│  START: Kevin Bacon          TARGET: Chuck Norris           │
├─────────────────────────────────────────────────────────────┤
│  Chain so far (1 degree):                                   │
│    Kevin Bacon → Footloose → ...                            │
├─────────────────────────────────────────────────────────────┤
│  Current: Kevin Bacon's movies                              │
│  ┌──────────────────┐  ┌──────────────────┐                │
│  │  Footloose 1984  │  │  JFK 1991        │  ...           │
│  └──────────────────┘  └──────────────────┘                │
└─────────────────────────────────────────────────────────────┘
```

---

## Game Flow

1. Player clicks "New Game" → API returns Kevin Bacon + target actor
2. Kevin Bacon's movies are loaded automatically
3. Player clicks a movie → that movie's cast loads
4. Player clicks an actor → that actor's movies load
5. If the actor matches the target → submit button appears
6. Player clicks "Submit" → chain is validated by the API
7. Success or failure screen shown

---

## Sessions

| Session | Topic | Passing Outcome |
|---------|-------|-----------------|
| 01 | Game store + layout | Header, start/target, chain bar visible |
| 02 | Movie grid component | Clickable movie cards render |
| 03 | Cast grid component | Click movie → cast loads |
| 04 | Actor selection | Click actor → their movies load |
| 05 | Chain tracking | Chain bar updates as you navigate |
| 06 | Target detection | Submit button appears when target found |
| 07 | Chain submission | POST to API; result modal displayed |
| 08 | Loading and error states | All async states handled gracefully |
| 09 | Polish — styles and animations | App looks and feels good |
| 10 | Final integration test + git tag | Complete game playable end-to-end |

---

## Prerequisites

- Phase 3 backend running (`go run .` in `backend/`)
- Phase 4 Vue project exists with Pinia and Vue Router installed

---

## ✅ Phase Passing Outcome

The phase is complete when:

- [ ] A new game loads Kevin Bacon and a random target actor
- [ ] Clicking movies and actors navigates the graph correctly
- [ ] The chain bar shows the current path
- [ ] Submitting a valid chain shows a success message with degree count
- [ ] Submitting an invalid chain shows a clear error
- [ ] Git tag `v0.5-vue-frontend` exists
