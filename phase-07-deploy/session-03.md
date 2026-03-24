# Phase 7 — Session 3: Deploy Vue to Cloudflare Pages
**Estimated time: 1 hour**

---

## Today's Objective

Deploy the Vue SPA to Cloudflare Pages so it is hosted on a global CDN with
automatic HTTPS and a free `*.pages.dev` subdomain.

---

## Part 1: Point the Frontend at the Live API

Update `frontend/src/services/api.js` to use the deployed Fly.io URL:

```js
const BASE_URL = import.meta.env.VITE_API_URL ?? 'http://localhost:8080'
```

Create `frontend/.env.production`:

```
VITE_API_URL=https://bacon-api.fly.dev
```

Create `frontend/.env.development` (local dev still uses localhost):

```
VITE_API_URL=http://localhost:8080
```

> `import.meta.env.VITE_API_URL` is Vite's way of reading environment variables.
> Only variables prefixed with `VITE_` are exposed to the browser.

Test the production build locally:

```powershell
cd frontend
npm run build
npm run preview
# Visit http://localhost:4173 — should connect to the live Fly.io API
```

---

## Part 2: SPA Routing — `_redirects` File

Cloudflare Pages serves static files. If a user visits
`https://bacon.pages.dev/game` directly, Cloudflare will look for a file
called `game` and return 404.

Fix this by creating `frontend/public/_redirects`:

```
/*    /index.html    200
```

This tells Cloudflare to serve `index.html` for any path, letting Vue Router
handle the routing client-side.

---

## Part 3: Deploy via Cloudflare Dashboard

1. Push your code to GitHub if you haven't already:

```powershell
git add .
git commit -m "feat: deployment configuration"
git push
```

2. Go to [Cloudflare Dashboard](https://dash.cloudflare.com) → **Pages** → **Create a project**
3. Select **Connect to Git** → choose your repository
4. Configure the build:

| Setting | Value |
|---------|-------|
| Framework preset | Vue |
| Build command | `npm run build` |
| Build output directory | `dist` |
| Root directory | `frontend` |

5. Add environment variable:

| Key | Value |
|-----|-------|
| `VITE_API_URL` | `https://bacon-api.fly.dev` |

6. Click **Save and Deploy**.

Cloudflare runs `npm run build` in the `frontend/` directory and hosts the
`dist/` folder. Build time is typically 30–60 seconds.

---

## Part 4: Verify the Deployment

Once the build completes, Cloudflare shows a URL like:

```
https://bacon-abc123.pages.dev
```

Or if you named the project `bacon`:

```
https://bacon.pages.dev
```

Test it:

1. Visit the URL — the home screen loads with Kevin Bacon and a target actor
2. Play a full game
3. Reload the page at `/game` — it should still work (thanks to `_redirects`)

---

## Part 5: Custom Domain (Optional)

If you own a domain (e.g. `baconkb.com`):

1. In Cloudflare Pages project → **Custom Domains** → **Set up a custom domain**
2. Enter your domain
3. Cloudflare automatically provisions an SSL certificate

---

## Concepts Practiced

- **`import.meta.env.VITE_*`** — Vite's environment variable injection
- **`.env.production` vs `.env.development`** — environment-specific config files
- **`_redirects`** — Cloudflare Pages SPA routing fix
- **CI on push** — every `git push` to the main branch triggers a new deploy

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] `npm run build` succeeds with `VITE_API_URL` pointing to Fly.io
- [ ] Cloudflare Pages build succeeds (green check in dashboard)
- [ ] The deployed URL loads the game and connects to the live API
- [ ] Directly visiting `https://your-app.pages.dev/game` shows the game (not 404)

---

## Up Next

Session 4: Environment variables and CORS — update the backend to accept
requests from the Cloudflare Pages domain.
