## 11. Best practices and security

The biggest wins are small images, non-root users, no secrets baked in, and pinned versions.

### Building good images

1. Start from a small, official base (`-slim`, `alpine`, distroless) and pin its version.
2. Order instructions from least to most frequently changing to maximise cache hits.
3. Use multi-stage builds so build tools never reach the final image.
4. Keep a `.dockerignore` file.
5. One process type per container; log to stdout/stderr.
6. Use the exec form for `CMD`/`ENTRYPOINT` so signals reach your app.
7. Add a `HEALTHCHECK` (or a Compose/Kubernetes health probe).
8. Add OCI labels (source repo, version) for traceability.

### Security checklist

- [ ] Run as a non-root user (`USER app`); create one with `RUN useradd -r -u 10001 app` if the base has none.
- [ ] Never put secrets in `ENV`, `ARG` or copied files: they stay in image layers and `docker history`. Use runtime env vars, Compose `secrets`, or `RUN --mount=type=secret` during builds.
- [ ] Scan images for vulnerabilities: `docker scout cves myapp:1.0` or Trivy (`trivy image myapp:1.0`).
- [ ] Rebuild regularly to pick up base-image security patches.
- [ ] Use `--read-only` root filesystems with a `--tmpfs /tmp` where possible.
- [ ] Drop Linux capabilities: `--cap-drop ALL --cap-add NET_BIND_SERVICE` (add back only what you need).
- [ ] Add `--security-opt no-new-privileges`.
- [ ] Never use `--privileged` or mount `/var/run/docker.sock` unless you fully understand it: both effectively give root on the host.
- [ ] Set memory and CPU limits so one container cannot starve the host.
- [ ] Bind dev-only ports to `127.0.0.1`. Note that published ports can bypass host firewalls such as `ufw` on Linux.
- [ ] Consider rootless Docker or Podman for extra isolation.

### Housekeeping

```bash
docker system df                   # disk used by images, containers, volumes, build cache
docker system prune                # remove stopped containers, unused networks, dangling images, cache
docker system prune -a --volumes   # aggressive: everything unused, including volumes
docker builder prune               # clear build cache only
```
