## 1. What Docker is and why it exists

Docker packages an application with everything it needs (runtime, libraries, config) into a portable unit called a container. The same container runs identically on a laptop, a CI server and production, which ends the "works on my machine" problem.

### The problem it solves

- **Dependency conflicts:** two apps needing different Python or Node versions can run side by side, each in its own container.
- **Environment drift:** dev, test and prod use the same image, so behaviour matches.
- **Slow onboarding:** a new developer runs one command instead of following a long setup document.
- **Density and speed:** containers start in seconds and share the host kernel, so many fit on one machine.

### Containers vs virtual machines

| Aspect | Container | Virtual machine |
| --- | --- | --- |
| Isolation level | Process-level, shares host kernel | Full OS with its own kernel |
| Typical size | Tens to hundreds of MB | Several GB |
| Startup time | Milliseconds to seconds | Tens of seconds to minutes |
| Overhead | Very low | Hypervisor plus guest OS |
| Security boundary | Weaker (shared kernel) | Stronger |
| Best for | Microservices, CI, dev environments | Running different OSes, strong isolation |

Rule of thumb: a VM virtualises hardware; a container virtualises the operating system.

### Core vocabulary

- **Image:** a read-only template (filesystem plus metadata) used to create containers. Think of it as a class.
- **Container:** a running (or stopped) instance of an image with a thin writable layer on top. Think of it as an object.
- **Dockerfile:** a text recipe of instructions that builds an image.
- **Registry:** a server that stores and distributes images (Docker Hub, GitHub Container Registry, AWS ECR).
- **Repository and tag:** `nginx:1.27-alpine` means repository `nginx`, tag `1.27-alpine`. No tag means `latest`.
- **Volume:** storage managed by Docker that outlives any single container.
- **Network:** a virtual network that lets containers talk to each other.
- **Docker Compose:** a tool to define and run multi-container apps from one YAML file.
- **Docker Engine:** the background service (daemon) that builds and runs containers.
