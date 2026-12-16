## 10. Registries: sharing images

To share an image, tag it with the registry and repository name, log in, and push. Anyone with access can then `docker pull` it.

```bash
docker login                                  # Docker Hub (use an access token, not your password)
docker tag myapp:1.0 yourname/myapp:1.0       # Docker Hub format: user/repo:tag
docker push yourname/myapp:1.0

# Other registries: put the host in the name
docker login ghcr.io
docker tag myapp:1.0 ghcr.io/yourorg/myapp:1.0
docker push ghcr.io/yourorg/myapp:1.0
```

### Common registries

| Registry | Host name | Notes |
| --- | --- | --- |
| Docker Hub | `docker.io` (default) | Public images; pull rate limits for anonymous users |
| GitHub Container Registry | `ghcr.io` | Tied to GitHub repos and Actions |
| AWS ECR | `<account>.dkr.ecr.<region>.amazonaws.com` | Log in via `aws ecr get-login-password` |
| Google Artifact Registry | `<region>-docker.pkg.dev` | Log in via `gcloud auth configure-docker` |
| Azure Container Registry | `<name>.azurecr.io` | Log in via `az acr login` |
| Self-hosted | your host | `docker run -d -p 5000:5000 registry:2`, or Harbor for a full UI |

### Tagging strategy

- Use semantic versions (`1.4.2`) plus moving tags (`1.4`, `1`) for convenience.
- Also tag with the git commit SHA (`myapp:3f9c2ab`) so every deploy is traceable.
- Never deploy `latest` to production; deploy a specific version or digest.
- Prefer Docker Official Images and Verified Publisher images as bases.