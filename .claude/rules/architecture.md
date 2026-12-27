# Portal Architecture

## sub_filter Contract

**sub_filter contract**: each game's `index.html` must contain the literal string `<base href="/"` — the portal nginx rewrites it to `<base href="/<game>/">`. Exact-string match; don't reformat the tag in game repos.

## Shared Auth

One JWT signing key across every server. The portal auth server issues tokens; game clients read the token from `localStorage["jwt"]` and send it as `Authorization: Bearer` on every API call.

```
Player logs in at portal
  → POST /api/auth/login → { token }
  → stored in localStorage["jwt"]

Player opens a game
  → game client reads localStorage["jwt"]
  → proxies API calls through game nginx → portal auth server
  → portal auth server validates JWT, records scores
```

JWT claims: `sub` (user ID), `unique_name` (username), `exp` (30 days — long-lived so a docker restart doesn't force re-login).

Game clients expose **no** `/register` or `/login`. Auth is portal-only.

## Per-Game Stack Contract

Every game client's nginx must proxy these paths to `portal-auth:5001`:

| Game path | Proxies to |
|-----------|-----------|
| `= /api/scores` | `/api/scores/{game-slug}` |
| `= /api/scores/me` | `/api/leaderboard/{game-slug}/me` |
| `/api/leaderboard` | `/api/leaderboard/{game-slug}` |

Games have **no** API server of their own. No game-specific DB.
