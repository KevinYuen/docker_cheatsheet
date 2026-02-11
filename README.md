# Docker Commands Cheat Sheet

## Image Management

| Command | Description |
|---------|-------------|
| `docker pull <image>` | Pull image from registry |
| `docker images` | List local images |
| `docker rmi <image_id>` | Remove image |
| `docker build -t <tag> .` | Build image (Dockerfile required in current directory) |
| `docker tag <source> <target>` | Tag image with new name |
| `docker push <image>` | Push image to registry |
| `docker save -o <file.tar> <image>` | Export image to tar file |
| `docker load -i <file.tar>` | Import image from tar file |

---

## Container Lifecycle

| Command | Description |
|---------|-------------|
| `docker run <image>` | Create and start container |
| `docker run -d <image>` | Run in detached mode (background) |
| `docker run -it <image> bash` | Run interactively with terminal |
| `docker run -p <host>:<container> <image>` | Port mapping |
| `docker run -v <host>:<container> <image>` | Volume mount |
| `docker start <container_id>` | Start stopped container |
| `docker stop <container_id>` | Stop container |
| `docker restart <container_id>` | Restart container |
| `docker rm <container_id>` | Remove container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers (including stopped) |

---

## Container Operations

| Command | Description |
|---------|-------------|
| `docker exec -it <container_id> bash` | Enter running container |
| `docker logs <container_id>` | View container logs |
| `docker logs -f <container_id>` | Follow log output in real-time |
| `docker inspect <container_id>` | View detailed container info |
| `docker cp <container_id>:<path> <host_path>` | Copy from container to host |
| `docker cp <host_path> <container_id>:<path>` | Copy from host to container |
| `docker top <container_id>` | View processes in container |
| `docker stats` | View resource usage statistics |

---

## Docker Compose (Recommended for Projects)

| Command | Description |
|---------|-------------|
| `docker compose up` | Build and start all services |
| `docker compose up -d` | Run in detached mode |
| `docker compose up --build` | Force rebuild images |
| `docker compose down` | Stop and remove containers/networks |
| `docker compose ps` | View service status |
| `docker compose logs` | View logs |
| `docker compose logs -f <service>` | Follow specific service logs |
| `docker compose exec <service> bash` | Enter service container |
| `docker compose build` | Build images only |
| `docker compose pull` | Pull latest images |
| `docker compose restart` | Restart services |

---

## Cleanup & Maintenance

| Command | Description |
|---------|-------------|
| `docker system df` | Show disk usage |
| `docker system prune` | Remove unused data |
| `docker system prune -a` | Force remove all unused data (including images) |
| `docker volume ls` | List volumes |
| `docker volume rm <volume>` | Remove volume |
| `docker network ls` | List networks |
| `docker network prune` | Remove unused networks |

---

## Useful Combinations

```bash
# One-click cleanup (dangerous: removes all unused resources)
docker system prune -a --volumes

# Quick restart single service
docker compose restart app

# Get container IP address
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' <container_id>

# Run with resource limits
docker run -m 4g --cpus=2 <image>  # Limit to 4GB RAM + 2 CPU cores
