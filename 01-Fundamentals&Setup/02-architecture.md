## 2. Docker architecture

Docker is a client–server system: the `docker` command you type is only a client that sends requests to a background daemon, which does the real work through lower-level runtimes.

```mermaid
flowchart LR
    CLI["docker CLI<br/>build · pull · run · compose"]

    subgraph HOST["Docker host"]
        D["dockerd (Docker daemon)<br/>Builds images; manages volumes, networks"]
        CD["containerd<br/>Pulls images, supervises containers"]
        R["runc<br/>Creates each container process"]
        C1["web"]
        C2["api"]
        C3["db"]
        K["Linux kernel: namespaces + cgroups"]
        D --> CD --> R
        R --> C1
        R --> C2
        R --> C3
    end

    REG["Registry<br/>Docker Hub · GHCR · ECR · ACR<br/>private registries"]

    CLI -- "REST API" --> D
    D <-- "push / pull" --> REG
```

The CLI sends each command over a REST API to `dockerd`; `dockerd` hands containers to `containerd`, which uses `runc` to create the isolated process, and pulls or pushes images from a registry.

### The components

- **Docker client (`docker` CLI):** sends commands to the daemon. It can talk to a remote daemon too (`DOCKER_HOST` or `docker context`).
- **Docker daemon (`dockerd`):** listens for API requests and manages images, containers, networks and volumes. Builds go through **BuildKit**.
- **containerd:** an industry-standard runtime that manages the container lifecycle and image storage. Kubernetes also uses it directly.
- **runc:** a small tool following the OCI spec that actually creates the container process, then exits.
- **Registry:** stores images. `docker pull` downloads from it, `docker push` uploads to it.
- **Docker Desktop:** on macOS and Windows bundles all of the above inside a lightweight Linux VM, plus a GUI.

### What makes a container isolated: Linux kernel features

| Feature | What it isolates or controls |
| --- | --- |
| PID namespace | Process IDs: the container sees its own PID 1 |
| NET namespace | Network interfaces, IPs, ports, routing |
| MNT namespace | Filesystem mount points |
| UTS namespace | Hostname |
| IPC namespace | Shared memory and message queues |
| USER namespace | User and group ID mapping (rootless mode) |
| cgroups | Limits on CPU, memory, I/O, number of processes |
| Union filesystem (overlay2) | Stacks read-only image layers plus a writable layer |

A container is therefore just a normal Linux process with these restrictions applied, which is why it starts so fast.

### What happens on `docker run nginx`

1. The CLI sends a create request to `dockerd`.
2. `dockerd` checks for the `nginx:latest` image locally; if missing, it pulls it from Docker Hub.
3. A writable container layer is added on top of the image layers.
4. A network interface is created and attached to the default bridge network, with an IP address.
5. `containerd` and `runc` start the process with namespaces and cgroups applied.
6. Output is streamed back to the CLI (or kept as logs when detached with `-d`).