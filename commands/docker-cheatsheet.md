# Docker Cheat Sheet 🐳

A simple and beginner-friendly reference for commonly used Docker commands.

Use this file whenever you need to remember a Docker command.

---

## 1. Check Docker Installation

| Command | Purpose |
|---|---|
| `docker --version` | Check installed Docker version |
| `docker version` | Show Docker client and server versions |
| `docker info` | Show Docker system information |
| `docker compose version` | Check Docker Compose version |

**Example:**

```bash
docker --version
```

If Docker is installed correctly, it displays the installed version.

---

## 2. Docker Image Commands

An image is a template used to create containers.

| Command | Purpose |
|---|---|
| `docker images` | Show all downloaded images |
| `docker image ls` | List available images |
| `docker pull nginx` | Download an Nginx image |
| `docker pull node:20` | Download Node.js version 20 image |
| `docker build -t my-app .` | Build an image from a Dockerfile |
| `docker rmi nginx` | Delete an image |
| `docker image inspect nginx` | Show image details |
| `docker image history nginx` | Show image build history |

**Example: Download an image**

```bash
docker pull nginx
```

**Example: Build your own image**

```bash
docker build -t my-node-app:1.0 .
```

Explanation:

- `docker build` – Build an image.
- `-t` – Give the image a name and tag.
- `my-node-app` – Image name.
- `1.0` – Image version.
- `.` – Use the current directory as the build context.

---

## 3. Docker Container Commands

A container is a running or stopped instance of an image.

| Command | Purpose |
|---|---|
| `docker ps` | Show running containers |
| `docker ps -a` | Show all containers, including stopped ones |
| `docker run nginx` | Create and start a container |
| `docker run -d nginx` | Run a container in the background |
| `docker run -it ubuntu bash` | Start an interactive Ubuntu container |
| `docker start my-container` | Start an existing stopped container |
| `docker stop my-container` | Stop a running container |
| `docker restart my-container` | Restart a container |
| `docker kill my-container` | Forcefully stop a container |
| `docker rm my-container` | Remove a stopped container |
| `docker rm -f my-container` | Forcefully remove a container |
| `docker inspect my-container` | Show detailed container information |
| `docker rename old-name new-name` | Rename a container |

**Example: Run Nginx in the background**

```bash
docker run -d --name my-nginx nginx
```

Explanation:

- `-d` – Run in the background.
- `--name` – Give the container a name.
- `my-nginx` – Container name.
- `nginx` – Image name.

**Important difference:**

- `docker run` creates a new container and starts it.
- `docker start` starts an existing stopped container.
- `docker stop` stops a container gracefully.
- `docker kill` stops a container forcefully.
- `docker rm` removes a container.
- `docker rmi` removes an image.

---

## 4. Port Mapping Commands

Port mapping connects a container's port to a port on your computer.

**Syntax:**

```bash
docker run -p HOST_PORT:CONTAINER_PORT image-name
```

**Example:**

```bash
docker run -d -p 8080:80 nginx
```

Explanation:

- `8080` – Port on your computer.
- `80` – Port inside the container.
- `nginx` – Image name.

Now open this address in your browser:

```text
http://localhost:8080
```

**Remember:**

`-p` means publish a container port to your computer.

`EXPOSE` in a Dockerfile documents the port an application uses. It does not publish that port by itself.

---

## 5. Container Logs and Information

Logs help you understand what is happening inside a container.

| Command | Purpose |
|---|---|
| `docker logs my-container` | Show container logs |
| `docker logs -f my-container` | Follow logs in real time |
| `docker logs --tail 100 my-container` | Show the latest 100 log lines |
| `docker logs --tail 100 -f my-container` | Follow the latest 100 lines |
| `docker inspect my-container` | Show detailed container information |
| `docker stats` | Show live resource usage |
| `docker top my-container` | Show processes running inside a container |

**Example:**

```bash
docker logs -f my-nginx
```

This continuously displays new log messages.

Press `Ctrl + C` to stop following the logs. The container keeps running.

---

## 6. Enter a Running Container

Sometimes we need to access a container's terminal.

**Command:**

```bash
docker exec -it my-container sh
```

Explanation:

- `docker exec` – Run a command inside an existing running container.
- `-i` – Keep input open.
- `-t` – Create a terminal.
- `sh` – Open the shell.

**Example:**

```bash
docker exec -it my-nginx sh
```

To exit:

```bash
exit
```

If the container has Bash installed, you can also use:

```bash
docker exec -it my-container bash
```

Note: Not every image includes Bash. `sh` is commonly available in smaller images.

---

## 7. Dockerfile Commands

A Dockerfile contains instructions for building a Docker image.

| Instruction | Purpose |
|---|---|
| `FROM` | Select the base image |
| `WORKDIR` | Set the working directory |
| `COPY` | Copy files into the image |
| `ADD` | Copy files and support additional features such as URL and archive handling |
| `RUN` | Execute commands while building the image |
| `CMD` | Set the default command when a container starts |
| `ENTRYPOINT` | Set the main executable for a container |
| `EXPOSE` | Document the application's port |
| `ENV` | Set environment variables |
| `ARG` | Define build-time variables |
| `USER` | Select the user used to run commands |
| `VOLUME` | Declare a mount point for persistent data |

**Example Dockerfile for Node.js:**

```dockerfile
FROM node:20

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

**Build the image:**

```bash
docker build -t my-node-app:1.0 .
```

**Run the container:**

```bash
docker run -d --name node-app -p 3000:3000 my-node-app:1.0
```

Important: Your Node.js application must listen on `0.0.0.0` inside the container so that traffic forwarded from outside the container can reach it.

---

## 8. Docker Networking Commands

Docker networking allows containers to communicate with each other.

| Command | Purpose |
|---|---|
| `docker network ls` | List all networks |
| `docker network create my-network` | Create a network |
| `docker network inspect my-network` | Show network details |
| `docker network connect my-network my-container` | Connect a container to a network |
| `docker network disconnect my-network my-container` | Disconnect a container |
| `docker network rm my-network` | Remove a network |

**Example:**

Create a network:

```bash
docker network create my-network
```

Run a container inside that network:

```bash
docker run -d --name web --network my-network nginx
```

Run another container inside the same network:

```bash
docker run -d --name app --network my-network node:20
```

Containers on the same user-created bridge network can communicate using their container names.

For example, the `app` container can reach the Nginx container using:

```text
http://web:80
```

**Important:** Inside a container, `localhost` refers to that same container, not another container. Use the other container's name or service name to communicate.

---

## 9. Docker Volume Commands

Volumes help store data outside a container's writable layer so it can survive container removal.

| Command | Purpose |
|---|---|
| `docker volume ls` | List all volumes |
| `docker volume create my-volume` | Create a volume |
| `docker volume inspect my-volume` | Show volume details |
| `docker volume rm my-volume` | Remove a volume |
| `docker volume prune` | Remove unused anonymous volumes |

**Example: Create a volume**

```bash
docker volume create my-volume
```

**Use the volume in a container:**

```bash
docker run -d --name my-nginx -v my-volume:/data nginx
```

Explanation:

- `my-volume` – Volume name.
- `/data` – Location inside the container.

**Volume vs Bind Mount**

| Volume | Bind Mount |
|---|---|
| Managed by Docker | Uses a specific host path |
| Good for persistent application data | Good for sharing project files |
| Example: `my-volume:/data` | Example: `./app:/app` |

Bind mount example:

```bash
docker run -d -v ./app:/app node:20
```

---

## 10. Docker Compose Commands

Docker Compose helps run multiple containers using one YAML configuration file.

The modern command is `docker compose` (with a space).

| Command | Purpose |
|---|---|
| `docker compose up` | Create and start services |
| `docker compose up -d` | Start services in the background |
| `docker compose up --build` | Build images and start services |
| `docker compose up -d --build` | Build and start services in the background |
| `docker compose down` | Stop and remove Compose containers and networks |
| `docker compose ps` | Show Compose containers |
| `docker compose logs` | Show service logs |
| `docker compose logs -f` | Follow service logs |
| `docker compose build` | Build service images |
| `docker compose pull` | Download service images |
| `docker compose restart` | Restart services |
| `docker compose stop` | Stop services without removing containers |
| `docker compose start` | Start existing stopped services |
| `docker compose exec backend sh` | Open a shell in the backend service |

**Example: Start your project**

```bash
docker compose up -d --build
```

**See logs:**

```bash
docker compose logs -f
```

**Stop and remove the Compose containers and networks:**

```bash
docker compose down
```

**Important warning:**

```bash
docker compose down -v
```

This also removes Compose-managed named and anonymous volumes. It can permanently delete database data. Use it only when you are sure you no longer need that data.

---

## 11. Docker Registry Commands

A registry stores Docker images so that other people or servers can download them.

Docker Hub is a popular public registry.

| Command | Purpose |
|---|---|
| `docker login` | Log in to a registry |
| `docker logout` | Log out |
| `docker push image-name` | Upload an image |
| `docker pull image-name` | Download an image |
| `docker tag old-image new-image` | Give an image another tag |

**Example: Upload an image to Docker Hub**

First, log in:

```bash
docker login
```

Tag your image:

```bash
docker tag my-node-app:1.0 YOUR_USERNAME/my-node-app:1.0
```

Push your image:

```bash
docker push YOUR_USERNAME/my-node-app:1.0
```

Download it later:

```bash
docker pull YOUR_USERNAME/my-node-app:1.0
```

Replace `YOUR_USERNAME` with your Docker Hub username.

---

## 12. Docker Cleanup Commands

Docker can use disk space for old containers, images, networks, and build cache.

| Command | Purpose |
|---|---|
| `docker container prune` | Remove stopped containers |
| `docker image prune` | Remove dangling images |
| `docker image prune -a` | Remove unused images |
| `docker volume prune` | Remove unused anonymous volumes |
| `docker network prune` | Remove unused networks |
| `docker builder prune` | Remove unused build cache |
| `docker system df` | Show Docker disk usage |
| `docker system prune` | Remove unused containers, networks, dangling images, and build cache |

**Important: Be careful with cleanup commands.**

This command is especially destructive:

```bash
docker system prune -a --volumes
```

It can remove all unused images and unused volumes, including volumes containing data you may want to keep.

Always check what you are deleting before running cleanup commands.

---

## 13. Common Troubleshooting Commands

| Problem | Command to try |
|---|---|
| Container is not running | `docker ps -a` |
| Container is exiting | `docker logs my-container` |
| Application is not responding | `docker port my-container` |
| Need detailed container information | `docker inspect my-container` |
| Need to check resource usage | `docker stats` |
| Need to check image availability | `docker images` |
| Need to check network configuration | `docker network ls` |
| Need to check volume configuration | `docker volume ls` |
| Need to check Docker disk usage | `docker system df` |

**Useful troubleshooting sequence:**

```bash
docker ps -a
docker logs my-container
docker inspect my-container
docker stats
```

These commands help you understand the container's status, errors, configuration, and resource usage.

---

## 14. Real-World Example: Run a Node.js Project

Suppose you have a Node.js project and want to run it using Docker.

**Step 1: Build the image**

```bash
docker build -t my-node-app:1.0 .
```

**Step 2: Run the container**

```bash
docker run -d --name node-app -p 3000:3000 my-node-app:1.0
```

**Step 3: Check the running container**

```bash
docker ps
```

**Step 4: Check application logs**

```bash
docker logs -f node-app
```

**Step 5: Open your application**

```text
http://localhost:3000
```

**Step 6: Stop the container**

```bash
docker stop node-app
```

**Step 7: Remove the container**

```bash
docker rm node-app
```

Your image is still available after removing the container.

---

## 15. Important Docker Concepts to Remember

| Concept | Simple Explanation |
|---|---|
| Image | A template used to create containers |
| Container | An instance created from an image |
| Dockerfile | Instructions used to build an image |
| Docker Hub | A place to store and share images |
| Volume | Persistent storage managed by Docker |
| Bind Mount | Connect a host folder or file to a container |
| Network | Allows containers to communicate |
| Docker Compose | Runs multiple services using a YAML file |
| Registry | A system for storing and distributing images |
| Port Mapping | Connects a host port to a container port |

---

## 16. Most Important Commands to Memorize

If you are a beginner, start by remembering these commands:

```bash
# Check Docker version
docker --version

# Show running containers
docker ps

# Show all containers
docker ps -a

# Show images
docker images

# Download an image
docker pull nginx

# Run a container
docker run -d --name my-nginx -p 8080:80 nginx

# Stop a container
docker stop my-nginx

# Start an existing container
docker start my-nginx

# View logs
docker logs my-nginx

# Enter a container
docker exec -it my-nginx sh

# Remove a container
docker rm my-nginx

# Build an image
docker build -t my-app .

# List networks
docker network ls

# List volumes
docker volume ls

# Start Docker Compose
docker compose up -d --build

# Stop Docker Compose
docker compose down
```

---

## Final Tip

You do not need to memorize every Docker command.

Understand what each command does and practise the important ones. With regular practice, you will naturally remember them.

**Happy Learning! 🐳**