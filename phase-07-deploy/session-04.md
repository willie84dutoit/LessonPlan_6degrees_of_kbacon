# Phase 7 — Session 4: Environment Variables + CORS
**Estimated time: 30 minutes**

---

## Today's Objective

Update the Go backend to allow CORS requests from the Cloudflare Pages URL,
store the allowed origin as a Fly.io secret (not hardcoded), and redeploy.

---

## Part 1: Why CORS Is Blocking Requests

When the browser at `https://bacon.pages.dev` calls `https://bacon-api.fly.dev`,
it is a **cross-origin** request. The browser sends a preflight `OPTIONS`
request and checks the `Access-Control-Allow-Origin` header in the response.

If the backend only allowed `http://localhost:5173`, the production frontend
gets blocked.

---

## Part 2: Read Allowed Origins from Environment

Update `backend/middleware/middleware.go`:

```go
package middleware

import (
	"os"
	"strings"

	"github.com/gin-contrib/cors"
	"github.com/gin-gonic/gin"
)

func SetupCORS(r *gin.Engine) {
	rawOrigins := os.Getenv("ALLOWED_ORIGINS")

	var origins []string
	if rawOrigins == "" {
		// Default: local dev
		origins = []string{
			"http://localhost:5173",
			"http://localhost:4173",
		}
	} else {
		for _, o := range strings.Split(rawOrigins, ",") {
			origins = append(origins, strings.TrimSpace(o))
		}
	}

	config := cors.DefaultConfig()
	config.AllowOrigins = origins
	config.AllowMethods = []string{"GET", "POST", "OPTIONS"}
	config.AllowHeaders = []string{"Origin", "Content-Type"}

	r.Use(cors.New(config))
}
```

---

## Part 3: Store the Secret in Fly.io

Never commit production URLs or secrets to git. Use `fly secrets`:

```powershell
fly secrets set ALLOWED_ORIGINS="https://bacon.pages.dev,https://bacon-abc123.pages.dev" `
  --app bacon-api
```

Fly.io encrypts secrets at rest and injects them as environment variables at
runtime. They do not appear in `fly.toml` or logs.

Verify the secret was set:

```powershell
fly secrets list --app bacon-api
```

You will see the key name but not the value (masked for security).

---

## Part 4: Redeploy

```powershell
cd backend
fly deploy
```

After deploy, test from curl with the `Origin` header to simulate a browser
preflight:

```powershell
curl -I -X OPTIONS https://bacon-api.fly.dev/api/game/start `
  -H "Origin: https://bacon.pages.dev" `
  -H "Access-Control-Request-Method: GET"
```

Expected headers in the response:

```
Access-Control-Allow-Origin: https://bacon.pages.dev
Access-Control-Allow-Methods: GET, POST, OPTIONS
```

---

## Part 5: Verify the Frontend Works

Open `https://bacon.pages.dev` (or your Cloudflare Pages URL) in a browser.

Open DevTools → Network tab → play the game and confirm:
- No CORS errors in the Console tab
- API calls return `200` status

---

## Part 6: Flutter — Update the API URL

In `mobile/lib/services/api_service.dart`, replace `10.0.2.2` with the live URL:

```dart
static const String _baseUrl = String.fromEnvironment(
  'API_URL',
  defaultValue: 'http://10.0.2.2:8080',
);
```

Build the release APK with the production URL injected:

```powershell
flutter build apk --release --dart-define=API_URL=https://bacon-api.fly.dev
```

> `--dart-define` passes compile-time constants. The APK will always point to
> the production API. For local dev, omit the flag.

---

## Concepts Practiced

- **`fly secrets`** — encrypted environment variables, not in git
- **CORS preflight (`OPTIONS`)** — browser's security check before cross-origin POST/GET
- **`strings.Split`** — read a comma-separated allow-list from a single env var
- **`--dart-define`** — Flutter compile-time constants (like `VITE_*` for Vue)

---

## ✅ Passing Outcome

You have passed this session when ALL of the following are true:

- [ ] CORS policy on the backend now includes the Cloudflare Pages origin
- [ ] `curl -X OPTIONS` shows the correct `Access-Control-Allow-Origin` header
- [ ] No CORS errors appear in the browser DevTools console
- [ ] The Flutter APK can be built with the production API URL injected

---

## Up Next

Session 5: Final smoke test and git tag `v1.0-deployed`.
