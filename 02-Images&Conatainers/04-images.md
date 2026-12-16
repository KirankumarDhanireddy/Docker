## 4. Images

An image is a stack of read-only layers plus metadata (default command, env vars, exposed ports). Each Dockerfile instruction that changes the filesystem adds one layer.

### How layers work

- Layers are identified by a content hash, so identical layers are stored and downloaded only once and shared between images.
- When a container starts, Docker adds a thin **writable layer** on top. Changes go there (copy-on-write); the image itself never changes.
- Deleting a file in a later layer hides it but does not shrink the image. Clean up in the same `RUN` step that created the files.

### Naming and tags

Full form: `registry/namespace/repository:tag@digest`

- `nginx` → `docker.io/library/nginx:latest`
- `ghcr.io/acme/api:2.3.1` → GitHub registry, org `acme`, repo `api`, tag `2.3.1`
- `python:3.12-slim` → Debian-based slim variant; `-alpine` variants are smaller still but use musl libc
- A **tag** is a movable label; a **digest** (`@sha256:…`) is immutable. Pin digests in production for reproducibility.
- `latest` is just a default tag name, not "the newest". Avoid relying on it.

### Essential image commands

```bash
docker pull nginx:1.27-alpine            # download an image
docker images                            # list local images (same as: docker image ls)
docker image inspect nginx:1.27-alpine   # full JSON metadata
docker history nginx:1.27-alpine         # layers and the instruction that made each
docker tag nginx:1.27-alpine myweb:v1    # add another name to the same image
docker rmi myweb:v1                      # remove a tag/image (same as: docker image rm)
docker image prune                       # remove dangling (untagged) images
docker image prune -a                    # remove all images not used by a container
docker save -o web.tar nginx:1.27-alpine # export to a tar file
docker load -i web.tar                   # import from a tar file
```

### Choosing a base image

| Base | Approx. size | When to use |
| --- | --- | --- |
| `ubuntu` / `debian` | 30–80 MB | Need common tools and glibc compatibility |
| `*-slim` (e.g. `python:3.12-slim`) | 40–150 MB | Good default for most apps |
| `alpine` | ~5 MB | Smallest; watch for musl compatibility issues |
| `gcr.io/distroless/*` | 2–50 MB | Production runtime only; no shell |
| `scratch` | 0 MB | Static binaries (Go, Rust) |

Sizes are approximate and vary by version.