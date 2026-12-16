## 6. Dockerfile: building your own images

A Dockerfile is a list of instructions executed top to bottom to produce an image. Build it with `docker build -t myapp:1.0 .` where `.` is the build context (the folder sent to the builder).

### Instruction reference

| Instruction | Purpose | Example |
| --- | --- | --- |
| `FROM` | Base image; starts a build stage | `FROM node:22-slim AS build` |
| `WORKDIR` | Set (and create) the working directory | `WORKDIR /app` |
| `COPY` | Copy files from the build context | `COPY package*.json ./` |
| `ADD` | Like COPY, also extracts local tars and fetches URLs; prefer COPY | `ADD app.tar.gz /opt/` |
| `RUN` | Execute a command at build time, creating a layer | `RUN npm ci` |
| `ENV` | Environment variable at build and run time | `ENV PORT=3000` |
| `ARG` | Build-time variable only | `ARG VERSION=1.0` |
| `EXPOSE` | Documents the port the app listens on (does not publish it) | `EXPOSE 3000` |
| `USER` | Switch to a non-root user | `USER node` |
| `VOLUME` | Declare a mount point for persistent data | `VOLUME /data` |
| `CMD` | Default command; easily overridden at `docker run` | `CMD ["node", "server.js"]` |
| `ENTRYPOINT` | Fixed executable; `CMD` becomes its default arguments | `ENTRYPOINT ["python", "app.py"]` |
| `HEALTHCHECK` | Command Docker runs to judge health | `HEALTHCHECK CMD curl -f http://localhost:3000/ \|\| exit 1` |
| `LABEL` | Metadata key/value | `LABEL org.opencontainers.image.source=…` |

**CMD vs ENTRYPOINT:** use `ENTRYPOINT` when the container should always run one program; use `CMD` for a sensible default that users may replace. Always prefer the JSON (exec) form `["cmd", "arg"]` so your process is PID 1 and receives signals.

### Build cache: order matters

- Docker reuses a cached layer if the instruction and its inputs are unchanged. Once one layer changes, every layer after it rebuilds.
- Put rarely-changing steps first (install OS packages, copy dependency manifests, install dependencies), and copy source code last.
- Combine related commands in one `RUN` and clean up in the same step:

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends curl && rm -rf /var/lib/apt/lists/*
```

### `.dockerignore`

Keeps files out of the build context: faster builds, smaller images, no leaked secrets.

```
node_modules
.git
.env
*.log
dist
Dockerfile
```

### Example: a Node.js API

```dockerfile
FROM node:22-slim
WORKDIR /app

# 1. Dependencies first, so this layer is cached until package files change
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# 2. Then the source code
COPY . .

ENV NODE_ENV=production PORT=3000
EXPOSE 3000
USER node
CMD ["node", "server.js"]
```

### Multi-stage builds

Use one stage with all build tools, then copy only the result into a small runtime stage. The final image contains no compilers or source.

```dockerfile
# --- build stage ---
FROM golang:1.23 AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app ./cmd/server

# --- runtime stage ---
FROM gcr.io/distroless/static-debian12
COPY --from=build /out/app /app
USER nonroot
ENTRYPOINT ["/app"]
```

This typically shrinks an image from around 800 MB to under 20 MB.

### Build commands

```bash
docker build -t myapp:1.0 .                              # build from ./Dockerfile
docker build -f docker/Dockerfile.prod -t myapp:prod .   # other Dockerfile
docker build --build-arg VERSION=2.0 -t myapp:2.0 .
docker build --target build -t myapp:debug .             # stop at a named stage
docker build --no-cache -t myapp:1.0 .                   # ignore the cache
docker buildx build --platform linux/amd64,linux/arm64 -t user/myapp:1.0 --push .   # multi-arch
```