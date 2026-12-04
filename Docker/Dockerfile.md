# 1. ARG (before FROM): Define build-time variables usable inside FROM
ARG PYTHON_VERSION=3.12-slim

# 2. FROM: Set the base image (must be the first non-ARG instruction)
FROM python:${PYTHON_VERSION} AS builder

# 3. LABEL: Add metadata to the image (replaces deprecated MAINTAINER)
LABEL maintainer="dev@example.com" \
      version="1.0" \
      description="Complete Dockerfile reference example"

# 4. ENV: Set persistent environment variables available during build and runtime
ENV APP_HOME=/app \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# 5. SHELL: Override the default shell used for the shell form of commands
SHELL ["/bin/bash", "-c"]

# 6. WORKDIR: Set the working directory for subsequent instructions
WORKDIR ${APP_HOME}

# 7. RUN: Execute commands during the build to create a new image layer
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

# 8. ADD: Copy files, extract local tar archives, or fetch remote URLs
ADD https://example.com /tmp/config.tar.gz

# 9. COPY: Copy local files and directories from the build context (preferred over ADD)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .

# 10. USER: Create and switch to a non-root user for better security
RUN useradd --create-home appuser && chown -R appuser:appuser ${APP_HOME}
USER appuser

# 11. VOLUME: Create a mount point for externally mounted volumes or persistent data
VOLUME ["/app/data"]

# 12. EXPOSE: Document the network port(s) the container listens on at runtime
EXPOSE 8000

# 13. HEALTHCHECK: Tell Docker how to test if the container is still working
HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

# 14. STOPSIGNAL: Set the system call signal sent to the container to exit
STOPSIGNAL SIGTERM

# 15. ONBUILD: Add a trigger instruction executed when THIS image is used as a base for another
ONBUILD COPY . /app/downstream-src

# 16. ENTRYPOINT: Configure the main executable that always runs when the container starts
ENTRYPOINT ["python", "app.py"]

# 17. CMD: Provide default arguments to ENTRYPOINT (or default command if no ENTRYPOINT)
CMD ["--port", "8000"]
