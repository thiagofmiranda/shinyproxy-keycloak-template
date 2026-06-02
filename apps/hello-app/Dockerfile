# ======================================================================
# hello-app: Minimal R/Shiny example for ShinyProxy
# The container listens on 0.0.0.0:3838 for ShinyProxy to proxy requests.
# ======================================================================
FROM rocker/shiny:4.4.1

# Copy the app code
COPY app.R /srv/shiny-app/app.R

# Expose port 3838 (must match "port" in application.yml spec)
EXPOSE 3838

# Run the Shiny app directly (not via shiny-server)
# ShinyProxy expects the app to listen on the container port.
CMD ["R", "-q", "-e", "shiny::runApp('/srv/shiny-app', host = '0.0.0.0', port = 3838)"]
