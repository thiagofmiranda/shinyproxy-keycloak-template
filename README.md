# ShinyProxy + Keycloak — R/Shiny Dashboard Platform

A minimal containerized environment for deploying R/Shiny dashboards with authentication.
3 services: **Postgres** (database), **Keycloak** (SSO), **ShinyProxy** (app portal).

> ⚠️ **This is a development template.** The default secrets (admin/admin, etc.)
> are insecure. **Change all values before production** (see "Production" section).

## Components

| Service      | Image                                | Port   |
|--------------|--------------------------------------|--------|
| `postgres`   | `postgres:16`                        | —      |
| `keycloak`   | `quay.io/keycloak/keycloak:26.5`     | 8080   |
| `shinyproxy` | `openanalytics/shinyproxy:3.2.4`     | 8081   |

Versions in [`.env`](./.env).

## Project Structure

```
dashboards/
├── README.md                          # Start here
├── CONTRIBUTING.md                    # For contributors
├── docker-compose.yml                 # 3 services
├── .env                               # Dev defaults (not versioned)
├── .env.example                       # Template for git
├── keycloak/
│   └── realm-export.json              # Realm shinyproxy (edit if PUBLIC_HOST changes)
├── shinyproxy/
│   └── application.yml                # ShinyProxy config (OIDC + app specs)
└── apps/                              # Your dashboards (1 folder = 1 app)
    ├── README.md                      # How to add apps
    └── hello-app/                     # Minimal example
        ├── Dockerfile
        └── app.R
```

## Quick Start

```bash
# 1) Copy and configure
cp .env.example .env    # Edit PUBLIC_HOST if accessing from another machine

# 2) Build the example app
docker build -t hello-app ./apps/hello-app

# 3) Start the stack
docker compose up -d

# 4) Access
# Portal: http://localhost:8081 (login: demo/demo)
# Keycloak admin: http://localhost:8080 (admin/admin)
```

## Configuration: The PUBLIC_HOST Variable

The only difference between local and production is one line in `.env`:

```ini
PUBLIC_HOST=localhost              # local, or VM IP/domain
PUBLIC_SCHEME=http                 # http in dev, https behind reverse proxy
```

It feeds `KC_HOSTNAME` (Keycloak) and ShinyProxy URLs.

## Adding a New Dashboard

See [`apps/README.md`](./apps/README.md) for a complete step-by-step guide.

1. Create `apps/<your-app>/` with `app.R` + `Dockerfile` (based on `hello-app`)
2. `docker build -t <your-app> ./apps/<your-app>`
3. Add a spec in `shinyproxy/application.yml`:
   ```yaml
   - id: your-app
     display-name: Your Dashboard
     description: Brief description
     container-image: your-app
     container-network: sp-network
     port: 3838
   ```
4. `docker compose restart shinyproxy`

## Keycloak Authentication

The `shinyproxy` realm comes pre-configured with:
- **OIDC Client**: `shinyproxy` (secret: `shinyproxy-secret`)
- **Test User**: `demo` / `demo`
- **Redirects**: to `http://localhost:8081/*` (edit if changing `PUBLIC_HOST`)

### Adding Users and Roles (via admin console)

1. Open http://localhost:8080 (admin / admin)
2. Select realm **shinyproxy**
3. **Roles** → Create `user` and `admin` (or as needed)
4. **Users** → Add users and assign roles
5. By default, any authenticated user can access all dashboards. To restrict by
   dashboard, use `access-groups` in each spec of `application.yml`.

## Deploying on a Linux VM

```bash
# 1) Copy (exclude logs/)
rsync -av --exclude logs/ dashboards/ user@vm:/opt/dashboards/

# 2) Edit .env and realm
cd /opt/dashboards
nano .env                # PUBLIC_HOST=<VM-IP-or-domain>, PUBLIC_SCHEME=https if TLS
sed -i "s|http://localhost:8081|${PUBLIC_SCHEME}://${PUBLIC_HOST}:8081|g" keycloak/realm-export.json

# 3) Build and start
docker build -t hello-app ./apps/hello-app
docker compose up -d
```

**Note:** The realm is imported only on first startup (empty database). If you've
already run with a different `PUBLIC_HOST`, regenerate: `docker compose down -v && docker compose up -d`
(only Postgres is deleted; other volumes are preserved).

## Troubleshooting

- **Web login doesn't work** → Incorrect `PUBLIC_HOST`? Edit `.env`, update
  `redirectUris` in the realm, and regenerate: `docker compose down -v && up -d`.
- **ShinyProxy "Permission denied" on docker.sock** → Expected; image runs as
  root to access the socket. Required for dashboards to start.
- **Logs of a crashed app** → Check `logs/container-logs/` (via `container-log-path`
  in `application.yml`).

## Useful Commands

```bash
docker compose ps                    # Status
docker compose logs -f keycloak      # Keycloak logs
docker compose logs -f shinyproxy    # ShinyProxy logs
docker compose down                  # Stop (data persists)
docker compose down -v               # Stop and delete Postgres volume
```

## Production

**Before deploying to production, MANDATORY to change all secrets:**

```bash
# 1) Generate new values
KEYCLOAK_ADMIN_PASSWORD="new-secure-password"
POSTGRES_PASSWORD="another-secure-password"
OIDC_CLIENT_SECRET="random-long-secret"

# 2) Update .env
nano .env
# KEYCLOAK_ADMIN_PASSWORD=...
# POSTGRES_PASSWORD=...
# OIDC_CLIENT_SECRET=...

# 3) Update the realm with the new secret
nano keycloak/realm-export.json
# Find "secret": "shinyproxy-secret" and replace with your new OIDC_CLIENT_SECRET
```

**General recommendations:**
- Do not version `.env` (it's in `.gitignore`)
- Use `.env.example` as a template for collaborators
- Put a reverse proxy (Nginx/Traefik) with HTTPS in front
- Change `start-dev` to `start` in Keycloak (`docker-compose.yml`)
- Set `KC_PROXY_HEADERS=xforwarded` if using a proxy
- Define resource limits per spec (`container-memory-limit`, etc.)
- Manage users/roles via Keycloak console and use `access-groups` in specs to restrict access

---

Versions:
[ShinyProxy 3.2.4](https://www.shinyproxy.io/downloads/) ·
[Keycloak 26.5](https://www.keycloak.org/downloads) ·
[Postgres 16](https://www.postgresql.org/)
