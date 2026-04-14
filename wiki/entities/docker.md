---
title: Docker
type: entity
tags: [docker, containers, devops, deployment]
sources: [docker-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Docker

Containerization platform. Packages app + dependencies into an image; runs as an isolated container. See [[entities/kubernetes]] (orchestration), [[concepts/twelve-factor-app]] (Factor VI — stateless processes).

---

## Core Concepts

- **Image** — read-only snapshot built from a Dockerfile. Named as `hostname/repository:tag`.
- **Container** — running instance of an image. Ephemeral by default.
- **Registry** — stores images (Docker Hub, IBM Cloud Container Registry, etc.)

---

## Dockerfile

```dockerfile
FROM node:14                          # base image
ENV NODE_ENV=production
ENV PORT=3000
WORKDIR /app
COPY package*.json ./
RUN npm install --production          # runs at build time
COPY . .
ADD public/index.html /app/public/    # ADD can fetch from URLs; COPY cannot
EXPOSE $PORT
CMD ["node", "app.js"]                # runs at container start
LABEL version="1.0"
HEALTHCHECK --interval=30s --timeout=10s --retries=3 CMD curl -fs http://localhost:$PORT || exit 1
USER node                             # run as non-root for security
```

Minimal Alpine example:
```dockerfile
FROM alpine
CMD ["echo", "Hello World"]
```

> [!important] `RUN` executes during `docker build` and creates a new image layer. `CMD` executes when the container starts. `ENTRYPOINT` sets the executable; `CMD` provides default args.

---

## Key CLI Commands

```bash
docker build -t my-app:v1 .          # build image from Dockerfile in current dir
docker images                         # list local images
docker run my-app:v1                  # create + start container
docker run -p 8080:80 nginx           # map host:container ports
docker ps                             # running containers
docker ps -a                          # all containers (including exited)
docker stop <container_id>
docker stop $(docker ps -q)           # stop all running
docker container rm <id>
docker kill <id>                      # force stop
docker pull nginx                     # pull from registry
docker push my-app:v1                 # push to registry
docker tag src-image:tag dst-image:tag
```

---

## Image Naming

```
hostname/repository:tag
# e.g.:
us.icr.io/my-namespace/my-app:v1
```

---

## Port Mapping

`-p host_port:container_port` — traffic on `host_port` is forwarded to `container_port` inside the container.

---

> [!gap] No notes on Docker Compose, volumes/bind mounts, networks, multi-stage builds, or `.dockerignore`. All important for real projects.
