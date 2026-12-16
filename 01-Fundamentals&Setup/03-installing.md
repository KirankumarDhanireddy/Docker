## 3. Installing Docker

On Windows and macOS install Docker Desktop; on Linux install Docker Engine from Docker's official apt or dnf repository. Desktop runs a small Linux VM behind the scenes because containers need a Linux kernel.

| Platform | What to install | Notes |
| --- | --- | --- |
| Windows 10/11 | Docker Desktop | Uses the WSL 2 backend; enable WSL first |
| macOS (Intel or Apple silicon) | Docker Desktop | Apple silicon runs arm64 images natively |
| Linux (Ubuntu, Debian, Fedora…) | Docker Engine + CLI + Compose plugin | Follow docs.docker.com/engine/install for your distro |

### Linux post-install steps

```bash
# Run docker without sudo (log out and back in afterwards)
sudo usermod -aG docker $USER

# Start the daemon now and on every boot
sudo systemctl enable --now docker
```

> **Note:** membership of the `docker` group is equivalent to root access on that host. Only add trusted users.

### Verify the setup

```bash
docker version          # client and server versions; server missing = daemon not running
docker info             # storage driver, number of containers and images
docker run hello-world  # pulls a tiny image and prints a success message
docker compose version  # Compose v2 is a plugin: "docker compose", not "docker-compose"
```

If `docker run hello-world` prints its welcome text, the client, daemon, registry access and runtime all work.