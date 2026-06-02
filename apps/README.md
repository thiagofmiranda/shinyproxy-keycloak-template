# Apps — Adding Dashboards

Each subfolder here is an R/Shiny dashboard packaged as a Docker image.

## Structure of an App

```
apps/
└── my-app/
    ├── Dockerfile       # How to build the image
    ├── app.R            # (or ui.R + server.R, global.R, DESCRIPTION, etc.)
    └── ...
```

## Minimal Example: hello-app

The `hello-app` demonstrates:
- `Dockerfile`: rocker/shiny + `app.R` + `shiny::runApp()` on port 3838
- `app.R`: Interactive slider that plots a histogram

## How to Add a New App

### 1. Create the folder and files

```bash
mkdir -p apps/my-app
cd apps/my-app
```

**Create `app.R`** (or `ui.R` + `server.R` if you prefer modular structure):

```R
library(shiny)

ui <- fluidPage(
  titlePanel("My Dashboard"),
  p("Your content here")
)

server <- function(input, output) {
  # logic
}

shinyApp(ui, server)
```

**Create `Dockerfile`** (based on `hello-app`):

```dockerfile
FROM rocker/shiny:4.4.1

# Install dependencies for your app (if any)
# RUN R -q -e "install.packages(c('package1', 'package2'))"

COPY app.R /srv/shiny-app/app.R

EXPOSE 3838

CMD ["R", "-q", "-e", "shiny::runApp('/srv/shiny-app', host = '0.0.0.0', port = 3838)"]
```

### 2. Build the image

```bash
docker build -t my-app ./apps/my-app
```

Verify it worked: `docker images my-app`

### 3. Register with ShinyProxy

Add to `shinyproxy/application.yml` (in the `proxy.specs` section):

```yaml
- id: my-app
  display-name: My Dashboard
  description: A brief description
  container-image: my-app
  container-network: sp-network
  port: 3838
  # Optional: limit resources
  # container-memory-limit: 1g
```

### 4. Restart ShinyProxy

```bash
docker compose restart shinyproxy
```

Open http://localhost:8081 and your app should appear in the list.

## Notes

- Port **3838** is the Shiny standard; always use it (inside the container).
- `container-network: sp-network` is mandatory (needs the shared Docker network).
- If your app is a **golem package** (like `golem::create_golem()`), the `Dockerfile`
  is similar; install the package with `R CMD INSTALL` before running (see `hello-app` for an example).
- **Persistent volumes**: if you need data that survives between sessions, use
  `container-volumes` (see main `README.md`).

## Troubleshooting

- **Image won't build** → Verify the `Dockerfile` is in the correct directory.
- **App doesn't appear in ShinyProxy** → Check if the `id` in `application.yml` matches
  the image name, and if the `container-image` exists: `docker images`.
- **App opens and crashes** → Check logs in `logs/container-logs/` or `docker logs <container-id>`.
- **R packages not found** → Add `RUN R -q -e "install.packages(...)"` to your `Dockerfile`.
