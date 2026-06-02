# ShinyProxy + Keycloak — R/Shiny Dashboard Platform

A minimal containerized environment for deploying R/Shiny dashboards with authentication.
3 services: **Postgres** (database), **Keycloak** (SSO), **ShinyProxy** (app portal).

> ⚠️ **Development template.** Change all default secrets before production (see "Production" section).

## Quick Start

```bash
# 1) Setup
cp .env.example .env

# 2) Build example app
docker build -t hello-app ./apps/hello-app

# 3) Start
docker compose up -d

# 4) Access
# Portal: http://localhost:8081 (login: demo/demo)
# Keycloak admin: http://localhost:8080 (admin/admin)
```

## Adding Your Own Dashboard

1. Create `apps/<your-app>/` with `app.R` + `Dockerfile`
2. `docker build -t <your-app> ./apps/<your-app>`
3. Add to `shinyproxy/application.yml`:
   ```yaml
   - id: your-app
     display-name: Your Dashboard
     container-image: your-app
     container-network: sp-network
     port: 3838
   ```
4. `docker compose restart shinyproxy`

See [`apps/README.md`](./apps/README.md) for detailed instructions.

## Project Structure

```
dashboards/
├── docker-compose.yml        # 3 services
├── .env, .env.example        # Environment config
├── keycloak/realm-export.json
├── shinyproxy/application.yml
└── apps/hello-app/           # Example dashboard
```

## Configuration

The only thing that changes between environments is `.env`:

```ini
PUBLIC_HOST=localhost              # localhost (dev) or IP/domain (production)
PUBLIC_SCHEME=http                 # http (dev) or https (with reverse proxy)
```

## Keycloak Setup

Pre-configured realm: **shinyproxy**
- Test user: `demo` / `demo`
- To add users/roles: http://localhost:8080 (admin/admin)

## Useful Commands

```bash
docker compose ps                 # Status
docker compose logs -f keycloak   # Keycloak logs
docker compose logs -f shinyproxy # ShinyProxy logs
docker compose down               # Stop (data persists)
docker compose down -v            # Stop + delete Postgres
```

## Production

**Before deploying, change these secrets in `.env`:**
- `KEYCLOAK_ADMIN_PASSWORD`
- `POSTGRES_PASSWORD`
- `OIDC_CLIENT_SECRET`

And update the same `OIDC_CLIENT_SECRET` in `keycloak/realm-export.json`.

**Other recommendations:**
- Use HTTPS with reverse proxy (Nginx/Traefik)
- Change Keycloak `start-dev` to `start`
- Manage users/roles via Keycloak console
- Define resource limits per app spec

See [`CONTRIBUTING.md`](./CONTRIBUTING.md) for contributor guidelines.

---

Versions: [ShinyProxy 3.2.4](https://www.shinyproxy.io/downloads/) · [Keycloak 26.5](https://www.keycloak.org/downloads) · [Postgres 16](https://www.postgresql.org/)
