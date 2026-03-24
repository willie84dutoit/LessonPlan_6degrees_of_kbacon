# Phase 7: Deploy
## Six Degrees of Kevin Bacon — Live on the Internet

---

## Overview

In this final phase you deploy the project so anyone can play it from their
browser. The Go API goes to **Fly.io** (a platform-as-a-service optimised for
small containerised apps) and the Vue frontend goes to **Cloudflare Pages**
(free static hosting with global CDN).

---

## What You Are Deploying

| Component | Platform | URL pattern |
|-----------|----------|-------------|
| Go API + SQLite | Fly.io | `https://bacon-api.fly.dev` |
| Vue SPA | Cloudflare Pages | `https://bacon.pages.dev` |
| Flutter APK | GitHub Releases | Attached to `v0.6-flutter` tag |

---

## Architecture After Deployment

```
Browser / Flutter app
        │
        │ HTTPS
        ▼
Cloudflare Pages           Fly.io
(static files: HTML/JS)   (bacon-api binary + sqlite.db)
        │                        ▲
        │ fetch /api/*            │
        └────────────────────────┘
```

---

## Sessions

| # | Title | Key Skills |
|---|-------|-----------|
| 01 | Containerise the Go API | `Dockerfile`, multi-stage build, `fly launch` |
| 02 | Deploy to Fly.io | `fly deploy`, volumes for SQLite, health check |
| 03 | Deploy Vue to Cloudflare Pages | `npm run build`, Cloudflare dashboard, `_redirects` for SPA |
| 04 | Environment Variables + CORS | `fly secrets`, update allowed origins in middleware |
| 05 | Final Smoke Test + Git Tag | End-to-end via deployed URLs, `v1.0-deployed` |

---

## Prerequisites

Before starting Phase 7:

- [ ] `v0.5-vue-frontend` and `v0.6-flutter` tags committed
- [ ] [Fly.io account](https://fly.io) created (free tier is sufficient)
- [ ] [Cloudflare account](https://cloudflare.com) created (free tier is sufficient)
- [ ] `flyctl` CLI installed
- [ ] Git repository connected to GitHub (for Cloudflare Pages CI)

---

## Install `flyctl`

```powershell
# Windows (PowerShell)
iwr https://fly.io/install.ps1 -useb | iex
fly auth login
```

---

## Phase Goal

By the end of Phase 7:

- The game is accessible at a public URL
- The Go API is running 24/7 on Fly.io with the SQLite database persisted
- Cloudflare distributes the Vue SPA globally
- git tag `v1.0-deployed` marks the production release
