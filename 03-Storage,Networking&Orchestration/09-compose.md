## 9. Docker Compose

Compose describes a whole multi-container app (services, networks, volumes) in one `compose.yaml` and runs it with `docker compose up`. It replaces long chains of `docker run` commands and is the standard for local development.

### Full example: web API + PostgreSQL + Redis

```yaml
# compose.yaml
services:
  api:
    build: .                     # build from ./Dockerfile
    image: myapi:dev
    ports:
      - "8080:3000"
    environment:
      DATABASE_URL: postgres://app:${DB_PASSWORD}@db:5432/app
      REDIS_URL: redis://cache:6379
    env_file: .env
    depends_on:
      db:
        condition: service_healthy   # wait until the healthcheck passes
      cache:
        condition: service_started
    volumes:
      - ./src:/app/src            # bind mount for live reload in dev
    restart: unless-stopped

  db:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app"]
      interval: 5s
      retries: 5

  cache:
    image: redis:7-alpine

volumes:
  pgdata:
```

Compose automatically creates a network for the project, so `api` reaches the database at host `db` and Redis at `cache`. `${DB_PASSWORD}` is read from your shell or a `.env` file next to `compose.yaml`.

### Top-level keys

- `services` — each container type (required).
- `volumes` — named volumes the services use.
- `networks` — custom networks (optional; a default one is made for you).
- `configs` / `secrets` — files mounted into services.
- Note: the old `version:` key is obsolete and can be dropped.

### Compose commands

```bash
docker compose up -d                   # create and start everything in the background
docker compose up -d --build           # rebuild images first
docker compose ps                      # status of the project's containers
docker compose logs -f api             # follow one service's logs
docker compose exec api sh             # shell in a running service
docker compose run --rm api npm test   # one-off command in a new container
docker compose stop                    # stop, keep containers
docker compose down                    # stop and remove containers + network
docker compose down -v                 # ...and delete volumes (data loss!)
docker compose pull                    # pull newer images
docker compose config                  # print the fully resolved file (great for debugging)
docker compose watch                   # sync/rebuild on file changes (with a develop.watch section)
```

### Useful patterns

- **Overrides:** `compose.override.yaml` is merged automatically; use `-f compose.yaml -f compose.prod.yaml` for production differences.
- **Profiles:** mark optional services with `profiles: [debug]` and start them with `--profile debug`.
- **Scaling:** `docker compose up -d --scale worker=3` (no fixed host port on scaled services).
- `depends_on` only controls start order; use healthchecks plus `condition: service_healthy` when a service must be ready.