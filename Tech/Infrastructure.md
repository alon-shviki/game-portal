# Infrastructure & Deployment

## Local Dev

Everything runs from the portal compose. One command starts the whole stack:

```bash
cd ~/Desktop/projects/game && docker compose up
# Portal shell  → http://localhost:3000
# Bullet Heaven → http://localhost:3000/bh/          (direct dev port: 8080)
# Orbit Break   → http://localhost:3000/orbit-break/ (direct dev port: 8081)
# Iron Crypt    → http://localhost:3000/iron-crypt/  (direct dev port: 8082)
```

Game client only (no auth/scores — for pure game dev):
```bash
cd ~/Desktop/projects/Bullet-Heaven/BulletHeaven.Client && dotnet run   # → http://localhost:5292
cd ~/Desktop/projects/orbit-break/OrbitBreak.Client && dotnet run        # Orbit Break
cd ~/Desktop/projects/iron-crypt/IronCrypt.Client && dotnet run          # Iron Crypt
```

---

## Current Architecture

```
docker-compose.yml  (~/Desktop/projects/game/)
  ├── nginx                :3000  → portal shell (static) + /api/auth/ → portal-auth
  │                                  + /bh/, /orbit-break/, /iron-crypt/ → game clients (base-href rewritten via sub_filter)
  ├── portal-auth          :5001  → ASP.NET Core — auth, scores, leaderboard (rate-limited login/register)
  ├── postgres             :5432  → portal DB (users + scores)
  ├── bh-client            :8080* → GHCR image (Blazor WASM + nginx)
  │                                  nginx proxies /api/scores, /api/leaderboard → portal-auth
  ├── orbit-break-client   :8081* → GHCR image (Blazor WASM + nginx), same proxy contract
  └── iron-crypt-client    :8082* → GHCR image (Blazor WASM + nginx), same proxy contract

  * dev-only direct ports — players go through :3000
```

Games have **no standalone API server**. Auth, scores and leaderboard live entirely in `portal-auth`.

---

## Docker Compose

```yaml
# ~/Desktop/projects/game/docker-compose.yml
services:
  nginx:                # portal — port 3000
  portal-auth:          # ASP.NET Core minimal API — port 5001 (built locally via `build: ./portal-auth`)
  postgres:             # portal DB
  bh-client:            # image: ghcr.io/alon-shviki/bh-client:latest — port 8080
  orbit-break-client:   # image: ghcr.io/alon-shviki/orbit-break-client:latest — port 8081
  iron-crypt-client:    # image: ghcr.io/alon-shviki/iron-crypt-client:latest — port 8082
```

See the actual file for full env var wiring. Port 80 is taken by `idp-control-plane` on the dev machine, so portal runs on 3000.

---

## nginx Routing (Portal, port 3000)

```nginx
location /api/auth/   → portal-auth:5001/api/     (auth, scores, leaderboard)
location /            → /usr/share/nginx/html       (portal shell static files)
```

BH's internal nginx (port 8080):
```nginx
location = /api/scores        → portal-auth:5001/api/scores/bullet-heaven
location = /api/scores/me     → portal-auth:5001/api/leaderboard/bullet-heaven/me
location /api/leaderboard     → portal-auth:5001/api/leaderboard/bullet-heaven
location /                    → Blazor WASM static files
```

---

## TLS (opt-in)

Default compose is plain HTTP (localhost dev). To serve HTTPS on **:3443**:

```bash
# one-time local certs (mkcert installs a local CA the browser trusts)
mkcert -install
mkcert -cert-file certs/cert.pem -key-file certs/key.pem localhost

docker compose -f docker-compose.yml -f docker-compose.tls.yml up
```

- `docker-compose.tls.yml` swaps the nginx config for `nginx-tls.conf` (same routing + a 443 server block with HSTS; port 80 redirects) and mounts `./certs` read-only.
- `certs/` is gitignored — for a real deploy, drop real certs there or terminate TLS upstream (e.g. a cloud load balancer) and keep the HTTP config.
- **Keep `nginx-tls.conf` location blocks in sync with `nginx.conf`** when adding a game.

---

## Environment Variables

| Variable | Where Used | Description |
|----------|-----------|-------------|
| `JWT_KEY` | portal-auth | JWT signing secret (shared with BH via same server) |
| `POSTGRES_PASSWORD` | postgres, portal-auth | DB password |

All secrets in `.env` (gitignored). Copy `.env.example` on a fresh clone.

---

## CI / Docker Images

| Image | Built & pushed by | Consumed by compose |
|-------|-------------------|---------------------|
| `ghcr.io/alon-shviki/bh-client` | BH `docker.yml`, merge to main | pulled |
| `ghcr.io/alon-shviki/orbit-break-client` | OB `docker.yml`, merge to main | pulled |
| `ghcr.io/alon-shviki/iron-crypt-client` | Iron Crypt `ci.yml`, merge to main | pulled |
| `ghcr.io/alon-shviki/portal-auth` | portal `ci.yml`, merge to main | **built locally** (`build: ./portal-auth`) — the pushed image isn't pulled by compose today |

Every workflow's `build` gate runs cache → format → build → test before the image is pushed — see [[Tech/CI and Branch Protection]].

**Portal-auth tests need Docker.** `PortalAuth.Tests` includes integration tests (`ApiTests.cs`) that spin up a real `postgres:17-alpine` via Testcontainers and hit every endpoint through `WebApplicationFactory` — migrations run unmodified, exactly like production. `dotnet test` therefore requires a running Docker daemon, both locally and in CI (GitHub's `ubuntu-latest` has one).

To deploy a game change: push to `main` → CI builds + pushes the new image → `docker compose up -d`. The game services have `pull_policy: always`, so `up` always checks GHCR for the newest image. Starting without internet: `docker compose up -d --pull never` uses the images already on the machine.
