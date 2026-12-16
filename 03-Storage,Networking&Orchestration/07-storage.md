## 7. Data and storage

Use named volumes for data that must survive (databases, uploads), bind mounts for live-editing code during development, and tmpfs for scratch data that should never touch disk.

| Type | Where data lives | Managed by | Typical use | Syntax |
| --- | --- | --- | --- | --- |
| Named volume | Docker's storage area (`/var/lib/docker/volumes`) | Docker | Database files, persistent app data | `-v pgdata:/var/lib/postgresql/data` |
| Anonymous volume | Same, random name | Docker | Throwaway data from `VOLUME` | `-v /data` |
| Bind mount | Any host path you choose | You | Source code in dev, config files | `-v "$(pwd)":/app` |
| tmpfs | Host memory only | Kernel | Secrets, caches, temp files | `--tmpfs /tmp` |

### `-v` vs `--mount`

`--mount` is longer but explicit, and errors if a bind-mount source path does not exist:

```bash
docker run -d --mount type=volume,source=pgdata,target=/var/lib/postgresql/data postgres:17
docker run -d --mount type=bind,source="$(pwd)"/conf,target=/etc/nginx/conf.d,readonly nginx
```

Add `:ro` (or `readonly`) to make a mount read-only inside the container.

### Volume commands

```bash
docker volume create pgdata
docker volume ls
docker volume inspect pgdata     # shows the host mountpoint
docker volume rm pgdata
docker volume prune              # remove unused volumes — careful, deletes data
```

### Backing up a volume

```bash
# Archive the volume's contents into ./backup.tar.gz using a temporary container
docker run --rm -v pgdata:/data -v "$(pwd)":/backup alpine \
  tar czf /backup/backup.tar.gz -C /data .
```

### Gotchas

- `docker rm` keeps named volumes; `docker rm -v` also removes anonymous ones; `docker compose down -v` removes the project's volumes.
- A bind mount hides whatever the image had at that path (e.g. mounting over `/app` hides `node_modules` baked into the image).
- File ownership: the container's user ID must be allowed to write to a bind-mounted folder. Match UIDs or fix permissions.
- On macOS and Windows, bind mounts are slower than volumes because files cross the VM boundary.