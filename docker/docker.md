# Docker

Docker packages an app and its dependencies for a consistent, isolated runtime.

**Memory cue:** Dockerfile = recipe, image = prepared package, container = running instance. Like a shipping container, the package has a standard format even when its contents differ.

## Why use it?

- Reduce "works on my machine" dependency problems.
- Run apps with different dependencies on one host.
- Build and test an image in CI/CD, then deploy it.
- Start related services with `docker compose up` instead of installing each manually.

Containers share a host kernel; a VM has its own guest OS on virtualized hardware. Containers are usually lighter and quicker to start. Architecture, networking, configuration, and data still affect portability.

## Main concepts

| Term | Meaning |
| --- | --- |
| Dockerfile | Instructions for building an image. |
| Image | Read-only layers containing app and runtime files. |
| Container | Running or stopped image instance with a writable layer. |
| `RUN` | Executes during image build, such as installing packages. |
| `CMD` | Default command when the container starts. |
| Volume | Data storage separate from the container's writable layer. A bind mount maps a host path. |
| Compose | Defines related services, networking, and storage. Services can connect using their names. |

## Commands

| Command | Purpose |
| --- | --- |
| `docker build -t my-app .` | Build and name an image. |
| `docker run -p 8080:80 my-app` | Map host `8080` to container `80`. |
| `docker ps` / `docker ps -a` | Running containers / all containers. |
| `docker logs -f <id>` | Follow app output. |
| `docker exec -it <id> sh` | Shell inside a running container. |
| `docker images` | List local images. |
| `docker stop <id>` | Stop a container. |
| `docker rm <id>` / `docker rmi <image>` | Remove container / image. |
| `docker system prune` | Remove stopped containers, unused networks, dangling images, and build cache. Review its prompt. |

## Debugging and interview reminders

**Connection refused on AWS:** check app binding to `0.0.0.0`, the `-p` mapping, and EC2 security-group rules.

**Database data disappeared:** use a named volume or suitable bind mount for the data directory. Persistence is separate from backups.

**Image too large:** use a compatible minimal base, multi-stage builds, and `.dockerignore`; copy only runtime files into the final image. Alpine is an option, but check library compatibility.

**Image security:** use maintained images, a non-root runtime user where suitable, and vulnerability scanning. The old `docker scan` command was retired; Docker Scout offers `docker scout quickview`. [Retired features](https://docs.docker.com/retired), [Scout quickstart](https://docs.docker.com/scout/quickstart/)

## Practice exercises

1. Dockerize a Python or Node "Hello World"; explain `RUN` versus `CMD`.
2. Run a web app and MySQL with Compose. Use the database service name and a persistent volume.
3. Compare image sizes before/after using a smaller compatible base or multi-stage build.
4. Use `nginx:alpine`; copy `index.html` to `/usr/share/nginx/html`. To change its internal port, edit Nginx configuration as well as mapping.
5. Make a script read `APP_COLOR`; run with `-e APP_COLOR=blue`. Change runtime behavior without rebuilding.
6. Create `frontend` and `backend` Compose services; test service-name connectivity. Use an HTTP tool if the image has no `ping`.
