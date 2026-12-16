## 5. Containers

A container is an isolated process (or group of processes) started from an image. It lives as long as its main process (PID 1) runs; when that process exits, the container stops.

### Lifecycle

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Created: docker create
    Created --> Running: docker start
    Running --> Paused: docker pause
    Paused --> Running: docker unpause
    Running --> Exited: stop, kill, or app exits
    Exited --> Running: start / restart
    Exited --> Removed: docker rm
    Created --> Removed: docker rm
    Removed --> [*]
```

`docker run` = `docker create` + `docker start`. A stopped container still exists (with its writable layer) until you `docker rm` it; `docker run --rm` removes it automatically on exit.

### `docker run` — the most important command

`docker run` = pull (if missing) + create + start. Common flags:

| Flag | Meaning | Example |
| --- | --- | --- |
| `-d` | Detached (background) | `docker run -d nginx` |
| `-it` | Interactive with a terminal | `docker run -it ubuntu bash` |
| `--name` | Give the container a name | `--name web` |
| `-p host:container` | Publish a port | `-p 8080:80` |
| `-e KEY=value` | Set an environment variable | `-e NODE_ENV=production` |
| `--env-file` | Load env vars from a file | `--env-file .env` |
| `-v source:target` | Mount a volume or host folder | `-v pgdata:/var/lib/postgresql/data` |
| `--rm` | Delete the container when it exits | `docker run --rm alpine echo hi` |
| `--network` | Attach to a network | `--network appnet` |
| `--restart` | Restart policy | `--restart unless-stopped` |
| `-w` | Working directory | `-w /app` |
| `--memory`, `--cpus` | Resource limits | `--memory 512m --cpus 1.5` |
| `-u` | Run as a user | `-u 1000:1000` |

Anything after the image name replaces the image's default command: `docker run alpine ls -la /`.

### Day-to-day container commands

```bash
docker ps                        # running containers
docker ps -a                     # all containers, including stopped
docker logs web                  # output of the main process
docker logs -f --tail 100 web    # follow the last 100 lines
docker exec -it web sh           # open a shell inside a running container
docker stop web                  # graceful stop: SIGTERM, then SIGKILL after 10 s
docker kill web                  # immediate SIGKILL
docker start web                 # start a stopped container
docker restart web
docker rm web                    # remove a stopped container (-f forces)
docker inspect web               # full JSON: IP, mounts, env, state
docker stats                     # live CPU, memory, network usage
docker top web                   # processes inside the container
docker cp web:/etc/nginx/nginx.conf .   # copy files out (or in)
docker container prune           # remove all stopped containers
```

### Restart policies

| Policy | Behaviour |
| --- | --- |
| `no` (default) | Never restart automatically |
| `on-failure[:N]` | Restart only on non-zero exit, optionally at most N times |
| `always` | Always restart, including after daemon restart |
| `unless-stopped` | Like `always`, but not if you stopped it manually |

### Key ideas to remember

- Containers are **ephemeral**: anything written to the writable layer is lost when the container is removed. Use volumes for data.
- One main concern per container (one process type). Run the web app and database as separate containers.
- Your app should log to stdout/stderr so `docker logs` can capture it.
- Handle SIGTERM in your app so `docker stop` shuts it down cleanly.