# Contributing

This is a ready-to-use template that you can customize for your project. If you're
using it as a base:

## Initial Setup

1. **Clone and configure**
   ```bash
   git clone <repo> dashboards
   cd dashboards
   cp .env.example .env
   ```

2. **Customize as needed**
   - Edit `PUBLIC_HOST` in `.env` if accessing from another machine
   - Change the secrets (see `README.md` → Production)
   - Remove or customize the hello-app

3. **Test locally**
   ```bash
   docker build -t hello-app ./apps/hello-app
   docker compose up -d
   # Visit http://localhost:8081
   ```

## Adding Your Dashboards

See [`apps/README.md`](./apps/README.md) for a complete step-by-step guide.

## Secrets and Environment

- **Never version `.env`** (it's in `.gitignore`)
- Use `.env.example` as a reference for new developers
- In CI/CD, inject `.env` or environment variables during build

## Reporting Issues

- Check `logs/container-logs/` if an app crashes
- Run `docker compose logs keycloak` and `docker compose logs shinyproxy` for debugging
- Verify that `docker compose config` is valid before reporting errors

## Improving the Template

Suggestions are welcome! Please:
1. Describe the change (bug fix, feature, documentation)
2. Test with `docker compose config --quiet`
3. Verify that the README still makes sense
