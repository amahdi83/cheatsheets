
# 🐳 Docker Commands Cheatsheet

A colorful reference for all essential Docker commands — neatly organized for developers, ML engineers, and DevOps.

---

## 🎯 **Basics**
```bash
docker version                # Show Docker version info
docker info                   # Display system-wide info
docker --help                 # Show all Docker commands
docker <command> --help       # Help for a specific command
```

---

## 📦 **Images**
```bash
docker pull <image>                       # Download image
docker images                             # List all local images
docker rmi <image>                        # Remove image
docker tag <source> <target>              # Tag image
docker build -t <name> .                  # Build image from Dockerfile
docker history <image>                    # Show image layers
docker inspect <image>                    # Detailed info about image
```

---

## 🧱 **Containers**
```bash
docker ps                                 # List running containers
docker ps -a                              # List all containers (incl. stopped)
docker run <image>                        # Run a container
docker run -it <image>                    # Run interactively
docker run -d <image>                     # Detached mode
docker run -p <host>:<container> <image>  # Map ports
docker run -v <host_dir>:<container_dir> <image>  # Mount volume
docker exec -it <container> bash          # Run command inside container
docker start <container>                  # Start container
docker stop <container>                   # Stop container
docker restart <container>                # Restart container
docker rm <container>                     # Remove container
docker rename <old> <new>                 # Rename container
docker inspect <container>                # Inspect container details
docker logs <container>                   # View logs
docker attach <container>                 # Attach to running container
docker cp <container>:/path /host/path    # Copy from container to host
docker top <container>                    # Show running processes
```

---

## ⚙️ **Dockerfile / Build**
```bash
docker build -t <name>:<tag> .             # Build image with tag
docker buildx build --platform linux/amd64 .  # Build for specific platform
docker commit <container> <new_image>      # Commit container to new image
docker export <container> > file.tar       # Export container filesystem
docker import file.tar <image>             # Import image from file
```

---

## 🧩 **Volumes**
```bash
docker volume create <name>                # Create volume
docker volume ls                           # List volumes
docker volume inspect <name>               # Inspect volume
docker volume rm <name>                    # Remove volume
docker run -v <vol_name>:/path <image>     # Mount named volume
```

---

## 🌐 **Networks**
```bash
docker network ls                          # List networks
docker network inspect <name>              # Inspect network
docker network create <name>               # Create network
docker network connect <net> <container>   # Connect container
docker network disconnect <net> <container> # Disconnect container
docker network rm <name>                   # Remove network
```

---

## 🧰 **Docker Compose**
```bash
docker compose up                          # Start services
docker compose up -d                       # Detached mode
docker compose down                        # Stop & remove services
docker compose ps                          # List services
docker compose logs                        # Show logs
docker compose build                       # Build/rebuild services
docker compose stop                        # Stop services
docker compose start                       # Start stopped services
docker compose exec <service> bash         # Exec command in service
docker compose rm                          # Remove stopped services
```

---

## 🔒 **Registry / Login**
```bash
docker login                               # Login to registry
docker logout                              # Logout
docker push <image>                        # Push image
docker pull <image>                        # Pull image
docker search <term>                       # Search images on Docker Hub
```

---

## 🧾 **Export / Import**
```bash
docker export <container> > container.tar  # Export container
docker import container.tar                # Import container as image
docker save -o image.tar <image>           # Save image to tar
docker load -i image.tar                   # Load image from tar
```

---

## 📊 **System & Cleanup**
```bash
docker system df                           # Show disk usage
docker system prune                         # Remove unused data
docker image prune                          # Remove unused images
docker container prune                      # Remove stopped containers
docker volume prune                         # Remove unused volumes
docker network prune                        # Remove unused networks
docker stats                                # Live container stats
docker events                               # Real-time Docker events

# Cleanup Shortcuts
docker system prune -a                      # Full cleanup
docker stop $(docker ps -aq)                # Stop all containers
docker rm $(docker ps -aq)                  # Remove all containers
docker rmi $(docker images -q)              # Remove all images
docker volume rm $(docker volume ls -q)     # Remove all volumes
```

---

> 💡 **Tip:** Use `--format` with many commands (like `docker ps --format`) to customize output!

---

**Created by:** Ali Mahdi  
**Format:** Markdown (`docker_cheatsheet.md`)  
**Enjoy fast lookups while working with containers 🚀**
