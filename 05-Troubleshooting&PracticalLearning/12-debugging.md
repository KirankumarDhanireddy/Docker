## 12. Debugging and troubleshooting

Start every investigation with `docker ps -a` (is it running? what exit code?), then `docker logs`, then `docker inspect` or a shell inside the container.

### Debugging workflow

1. `docker ps -a` — check STATUS, e.g. `Exited (1)`.
2. `docker logs <name>` — read the app's error output.
3. `docker inspect <name> --format '{{.State.ExitCode}} {{.State.Error}}'` — exit reason.
4. `docker exec -it <name> sh` — look around inside (`env`, `ls`, `cat` config, `curl` other services).
5. Container exits instantly? Override the command to keep it alive: `docker run -it --entrypoint sh myapp:1.0`.
6. Image has no shell (distroless)? Use `docker debug <name>` (Docker Desktop) or attach a helper: `docker run -it --network container:<name> nicolaka/netshoot`.
7. Build failing? `docker build --progress=plain --no-cache .` shows every step's full output.

### Common problems

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| `Cannot connect to the Docker daemon` | Daemon not running, or no permission | Start Docker Desktop / `sudo systemctl start docker`; add user to `docker` group |
| `port is already allocated` | Another process or container uses that host port | Choose another host port or stop the other one (`lsof -i :8080`) |
| Container exits immediately, code 0 | Main command finished (e.g. a shell with no terminal) | Run a long-lived foreground process; use `-it` for shells |
| Exit code 137 | Killed by SIGKILL, often out of memory | Raise `--memory`, fix the leak; check `docker inspect` → `OOMKilled` |
| Exit code 127 / `exec format error` | Command not found, or image built for another CPU architecture | Check `CMD` path; build with `--platform` for the right arch |
| App unreachable from the browser | App listens on `127.0.0.1` inside the container | Make the app listen on `0.0.0.0` |
| Service can't reach `localhost:5432` | `localhost` is the container itself | Use the service name (`db:5432`) on a shared network |
| `permission denied` on a mounted folder | UID mismatch between container user and host files | Align UIDs or `chown` the host folder |
| Changes to code don't appear | Image was not rebuilt | `docker compose up --build`, or use a bind mount in dev |
| Disk full | Old images, containers, build cache | `docker system df`, then `docker system prune` |

### Useful `--format` tricks

```bash
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web   # container IP
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
docker events          # live stream of daemon events (starts, stops, OOM kills)
```