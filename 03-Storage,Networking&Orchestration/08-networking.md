## 8. Networking

Put related containers on the same user-defined bridge network; they can then reach each other by container name (built-in DNS). Publish with `-p` only the ports the outside world needs.

### Network drivers

| Driver | What it does | Use when |
| --- | --- | --- |
| `bridge` (default) | Private virtual network on one host, NAT to the outside | Most single-host setups |
| `host` | Container uses the host's network stack directly, no isolation | Max network performance (Linux only) |
| `none` | No networking | Fully isolated batch jobs |
| `overlay` | Network spanning multiple hosts | Docker Swarm clusters |
| `macvlan` / `ipvlan` | Container gets its own address on the physical LAN | Legacy apps that expect to be on the LAN |

### Default bridge vs user-defined bridge

- The default `bridge` network has **no DNS** between containers; you would need IP addresses.
- A user-defined bridge gives automatic DNS by container name, better isolation, and lets you attach/detach containers live. Always create your own.

```bash
docker network create appnet
docker run -d --name db  --network appnet -e POSTGRES_PASSWORD=secret postgres:17
docker run -d --name api --network appnet -p 8080:3000 \
  -e DATABASE_URL=postgres://postgres:secret@db:5432/postgres myapi:1.0
# "db" resolves to the database container's IP inside appnet
```

### Port publishing

- `-p 8080:80` → host port 8080 forwards to container port 80, on all host interfaces.
- `-p 127.0.0.1:8080:80` → reachable only from the host itself (safer for dev databases).
- `-p 80` → random host port; find it with `docker port <name>`.
- `-P` → publish every `EXPOSE`d port to random host ports.
- Containers talk to each other on the **container** port (`db:5432`), never on the published host port.
- Inside a container, `localhost` means the container itself, not your machine. To reach the host, use `host.docker.internal` (built into Docker Desktop; on Linux add `--add-host=host.docker.internal:host-gateway`).

### Network commands

```bash
docker network ls
docker network inspect appnet          # connected containers and their IPs
docker network connect appnet web      # attach a running container
docker network disconnect appnet web
docker network rm appnet
docker network prune
```