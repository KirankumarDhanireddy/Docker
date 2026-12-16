# Docker Learning Notes

Detailed, structured notes for learning Docker from the basics to production-ready practices.

## Table of Contents

1. [What Docker is and why it exists](./01-Fundamentals&Setup/01-intro.md)
2. [Docker architecture](./01-Fundamentals&Setup/02-architecture.md)
3. [Installing Docker](./01-Fundamentals&Setup/03-installing.md)
4. [Images](./02-Images&Conatainers/04-images.md)
5. [Containers](./02-Images&Conatainers/05-containers.md)
6. [Dockerfile: building your own images](./02-Images&Conatainers/06-dockerfile.md)
7. [Data and storage](./03-Storage,Networking&Orchestration/07-storage.md)
8. [Networking](./03-Storage,Networking&Orchestration/08-networking.md)
9. [Docker Compose](./03-Storage,Networking&Orchestration/09-compose.md)
10. [Registries: sharing images](./04-ImageDistribution,Security&BestPractices/10-registries.md)
11. [Best practices and security](./04-ImageDistribution,Security&BestPractices/11-security.md)
12. [Debugging and troubleshooting](./05-Troubleshooting&PracticalLearning/12-debugging.md)
13. [Learning path](#learning-path)
14. [Command cheat sheet](#command-cheat-sheet)
15. [Practice projects & resources](#practice-projects--resources)

## Learning path
    
Work through the stages in order; at roughly an hour a day, stages 1–4 take about two weeks.

### Stages

1. **Basics (days 1–2):** install Docker; run `hello-world`, `nginx`, an interactive `ubuntu`. Practise `ps`, `logs`, `exec`, `stop`, `rm`.
2. **Images and Dockerfiles (days 3–5):** containerise a small app you wrote. Experiment with layer order and watch the cache. Add `.dockerignore`.
3. **Data and networks (days 6–7):** run PostgreSQL with a named volume; delete and recreate the container and confirm data survives. Connect an app to it over a user-defined network.
4. **Compose (days 8–10):** rewrite stage 3 as a `compose.yaml` with healthchecks and a `.env` file.
5. **Optimisation and security (days 11–14):** convert to a multi-stage build, run as non-root, scan with Docker Scout or Trivy, compare image sizes.
6. **CI/CD:** build and push images automatically with GitHub Actions (`docker/build-push-action`), tagging with the commit SHA.
7. **Beyond one host:** learn Kubernetes basics (Pods, Deployments, Services); try it locally with kind, minikube or Docker Desktop's built-in cluster.
---

## Command cheat sheet

These commands cover nearly all everyday work.

| Task | Command |
| --- | --- |
| Run a container in the background | `docker run -d --name web -p 8080:80 nginx` |
| Run a throwaway interactive shell | `docker run --rm -it ubuntu bash` |
| List running / all containers | `docker ps` / `docker ps -a` |
| View logs (follow) | `docker logs -f web` |
| Shell into a running container | `docker exec -it web sh` |
| Stop / start / restart | `docker stop web` / `docker start web` / `docker restart web` |
| Remove a container | `docker rm -f web` |
| Inspect details | `docker inspect web` |
| Resource usage | `docker stats` |
| Copy files to/from a container | `docker cp web:/path ./local` |
| Pull an image | `docker pull postgres:17` |
| List images | `docker images` |
| Remove an image | `docker rmi myapp:1.0` |
| Image layers | `docker history myapp:1.0` |
| Build an image | `docker build -t myapp:1.0 .` |
| Tag an image | `docker tag myapp:1.0 user/myapp:1.0` |
| Push / log in | `docker push user/myapp:1.0` / `docker login` |
| Create / list volumes | `docker volume create data` / `docker volume ls` |
| Create / list networks | `docker network create appnet` / `docker network ls` |
| Compose: start / rebuild | `docker compose up -d` / `docker compose up -d --build` |
| Compose: logs / shell | `docker compose logs -f` / `docker compose exec api sh` |
| Compose: stop and remove | `docker compose down` (add `-v` to delete volumes) |
| Disk usage | `docker system df` |
| Clean up unused objects | `docker system prune` |
| Scan for vulnerabilities | `docker scout cves myapp:1.0` |

### Mental model in one line

**Dockerfile** → `docker build` → **Image** → `docker push`/`pull` ↔ **Registry**; **Image** → `docker run` → **Container** (+ volumes for data, networks for communication); many containers → **Compose**.

## Practice projects & resources
### Practice projects

- [ ] Serve a static website with `nginx:alpine` and a bind-mounted `html` folder.
- [ ] Containerise a Python Flask or Node Express API.
- [ ] Build a three-tier app with Compose: frontend, API, database.
- [ ] Add Redis caching and a background worker scaled to 3 replicas.
- [ ] Shrink an image below 50 MB with a multi-stage build.
- [ ] Write a volume backup and restore script.
- [ ] Set up a CI pipeline that builds, scans and pushes an image.

### Self-check questions

- What is the difference between an image and a container?
- Why does a container lose its data when removed, and how do you prevent that?
- Why can't one container reach another at `localhost`?
- What is the difference between `CMD` and `ENTRYPOINT`?
- Why does changing one line of source code sometimes force `npm install` to run again during a build?
- What does `EXPOSE` do, and what does it not do?
- What happens on `docker stop`, and why should your app handle SIGTERM?

### Resources

- Official docs and getting-started guide: [docs.docker.com](https://docs.docker.com)
- Dockerfile reference: [docs.docker.com/reference/dockerfile](https://docs.docker.com/reference/dockerfile/)
- Compose file reference: [docs.docker.com/reference/compose-file](https://docs.docker.com/reference/compose-file/)
- Free browser sandbox: [labs.play-with-docker.com](https://labs.play-with-docker.com)
