# 04. Essential Docker Commands 🐳

## 1. Introduction

In the previous chapter, we learned about Docker Images and Containers.

Now let's learn how to control Docker using commands.

Docker commands allow us to:

- Check Docker information.
- Download images.
- Build images.
- Create containers.
- Start and stop containers.
- View container logs.
- Remove unused resources.
- Manage networks and volumes.

We use these commands through a terminal such as:

- Windows PowerShell
- Command Prompt
- VS Code Terminal
- Linux Terminal
- macOS Terminal

**Important:** You don't need to memorize every command immediately. Practice them regularly, and you will become comfortable using them.

---

## 2. Understanding Docker Command Structure

Most Docker commands follow this structure:

```bash
docker [COMMAND] [OPTIONS] [ARGUMENTS]
```

Let's understand each part.

| Part | Meaning |
|---|---|
| `docker` | Docker command-line program |
| `COMMAND` | Operation you want to perform |
| `OPTIONS` | Additional settings |
| `ARGUMENTS` | Resource name or other required information |

### Example

```bash
docker run -d --name my-nginx nginx
```

Explanation:

| Part | Meaning |
|---|---|
| `docker` | Docker CLI |
| `run` | Create and start a container |
| `-d` | Run in background |
| `--name` | Specify container name |
| `my-nginx` | Container name |
| `nginx` | Image name |

---

# PART 1: Basic Docker Commands

## 3. Check Docker Version

### Command

```bash
docker --version
```

### What Does It Do?

Displays the installed Docker CLI version.

Example output:

```text
Docker version 29.9.3, build xxxxxxx
```

Your version and build information may be different.

### When Should We Use It?

- To check whether Docker CLI is installed.
- To check which Docker CLI version is installed.

**Remember:** This command shows the CLI version, not all Docker Engine information.

---

## 4. Check Docker Information

### Command

```bash
docker info
```

### What Does It Do?

Displays detailed information about your Docker environment.

It may show:

- Docker Engine details.
- Operating system.
- Storage driver.
- Number of containers.
- Number of images.
- Available resources and configuration.

### When Should We Use It?

When you want to understand your Docker environment or troubleshoot Docker problems.

**Remember:** `docker --version` shows the CLI version, while `docker info` gives information about the Docker environment.

---

## 5. Check Docker Compose Version

### Command

```bash
docker compose version
```

### What Does It Do?

Displays the installed Docker Compose version.

Docker Compose is used to manage applications containing multiple services or containers.

We will study Docker Compose in detail in Chapter 08.

---

## 6. Check Whether Docker Is Working

### Command

```bash
docker run hello-world
```

### What Does It Do?

This command checks whether Docker can successfully download an image and run a container.

What happens?

1. Docker checks whether the `hello-world` image is available locally.
2. If it is not available, Docker downloads it from a registry.
3. Docker creates a container.
4. The container runs a small program.
5. It displays a success message.
6. The program finishes, and the container exits.

Example message:

```text
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

### Why Is This Command Useful?

It is a simple way to test whether Docker can communicate with its Engine and run a container.

---

# PART 2: Docker Image Commands

## 7. Download an Image — docker pull

### Command

```bash
docker pull nginx
```

### What Does It Do?

Downloads the Nginx image from a Docker Registry.

### Another Example

```bash
docker pull node:22-alpine
```

Downloads the Node.js image with the `22-alpine` tag.

### When Should We Use It?

When you want to download an image before creating a container.

**Remember:** `docker pull` downloads an image. It does not start a container.

---

## 8. List All Images — docker images

### Command

```bash
docker images
```

### What Does It Do?

Displays Docker images stored on your computer.

Example output:

```text
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
nginx        latest    abc123         2 days ago    ...
node         22        def456         3 days ago    ...
```

The actual IDs, dates, and sizes will be different.

### Understanding the Columns

| Column | Meaning |
|---|---|
| REPOSITORY | Image name |
| TAG | Image version or variant |
| IMAGE ID | Unique image identifier |
| CREATED | When the image was created |
| SIZE | Image size |

---

## 9. Inspect an Image — docker image inspect

### Command

```bash
docker image inspect nginx
```

### What Does It Do?

Displays detailed information about an image.

It can show:

- Image ID.
- Image configuration.
- Architecture.
- Operating system.
- Environment variables.
- Exposed ports.
- Image layers and other metadata.

### When Should We Use It?

When you need detailed information about an image.

---

## 10. View Image History — docker history

### Command

```bash
docker history nginx
```

### What Does It Do?

Displays the history of an image's layers.

It helps you understand how an image was built.

### When Should We Use It?

- To investigate image layers.
- To understand how an image was created.
- To inspect image build history.

---

## 11. Remove an Image — docker rmi

### Command

```bash
docker rmi nginx
```

### What Does It Do?

Removes the Nginx image from your local Docker storage.

### Important

Docker may refuse to remove an image if an existing container references it.

You may need to remove the associated container first.

### When Should We Use It?

When an image is no longer needed and you want to free local storage.

---

## 12. Remove Unused Images — docker image prune

### Command

```bash
docker image prune
```

### What Does It Do?

Removes dangling images that are not referenced by another image.

To remove all images not used by existing containers:

```bash
docker image prune -a
```

**Be careful:** The `-a` option can remove images you want to keep locally. They may need to be downloaded again.

---

# PART 3: Docker Container Commands

## 13. Create and Run a Container — docker run

### Command

```bash
docker run nginx
```

### What Does It Do?

Creates a new container from the Nginx image and starts it.

By default, this runs in the foreground.

### Run in Background

```bash
docker run -d nginx
```

The `-d` option means detached mode.

The container runs in the background, and your terminal becomes available again.

### Give a Container a Name

```bash
docker run -d --name my-nginx nginx
```

Here, `my-nginx` is the container name.

### Publish a Port

```bash
docker run -d --name my-nginx -p 8080:80 nginx
```

Here:

- `8080` is the host port.
- `80` is the container port.

Open this in your browser:

http://localhost:8080

---

## 14. List Running Containers — docker ps

### Command

```bash
docker ps
```

### What Does It Do?

Displays currently running containers.

Example output:

```text
CONTAINER ID   IMAGE   COMMAND   STATUS       PORTS
abc123         nginx   ...       Up 2 minutes 0.0.0.0:8080->80/tcp
```

### Understanding Important Columns

| Column | Meaning |
|---|---|
| CONTAINER ID | Unique container identifier |
| IMAGE | Image used by the container |
| COMMAND | Main command executed |
| STATUS | Current container status |
| PORTS | Published port information |
| NAMES | Container name |

---

## 15. List All Containers — docker ps -a

### Command

```bash
docker ps -a
```

### What Does It Do?

Displays all containers, including:

- Running containers.
- Stopped containers.
- Exited containers.
- Other containers that are not currently running.

### Difference

| Command | Result |
|---|---|
| `docker ps` | Running containers |
| `docker ps -a` | All containers |

---

## 16. Stop a Container — docker stop

### Command

```bash
docker stop my-nginx
```

### What Does It Do?

Gracefully stops a running container.

Docker normally sends a termination signal to the container's main process and waits for it to stop.

### When Should We Use It?

When you temporarily want to stop an application running inside a container.

**Remember:** Stopping a container does not delete it.

---

## 17. Start a Stopped Container — docker start

### Command

```bash
docker start my-nginx
```

### What Does It Do?

Starts an existing stopped container.

It does not create a new container.

---

## 18. Restart a Container — docker restart

### Command

```bash
docker restart my-nginx
```

### What Does It Do?

Stops and starts an existing container.

### When Should We Use It?

When an application needs to restart or after changing configuration that requires a restart.

---

## 19. Pause a Container — docker pause

### Command

```bash
docker pause my-nginx
```

### What Does It Do?

Temporarily suspends the processes inside a running container.

The container remains present, but its processes are paused.

### Unpause a Container

```bash
docker unpause my-nginx
```

Resumes the paused processes.

**Remember:** Pause is not the same as stop. A paused container's processes are suspended rather than normally terminated.

---

## 20. Remove a Container — docker rm

### Command

```bash
docker rm my-nginx
```

### What Does It Do?

Removes a stopped container.

### Remove a Running Container

You can force-remove a running container using:

```bash
docker rm -f my-nginx
```

This stops and removes the container forcefully.

Use it carefully.

### Important

Removing a container does not automatically remove the image used to create it.

---

## 21. View Container Logs — docker logs

### Command

```bash
docker logs my-nginx
```

### What Does It Do?

Displays the logs produced by the container's main process.

Logs help us understand what is happening inside an application.

### Follow Logs Continuously

```bash
docker logs -f my-nginx
```

The `-f` option means follow.

It continuously displays new log messages.

### Show Only Recent Logs

```bash
docker logs --tail 50 my-nginx
```

Displays the last 50 log lines.

### Show Logs With Timestamps

```bash
docker logs -t my-nginx
```

Displays timestamps alongside log messages.

### When Should We Use It?

When:

- An application is not starting.
- A container exits unexpectedly.
- You want to understand application errors.
- You need to monitor application output.

---

## 22. Execute a Command Inside a Container — docker exec

### Command

```bash
docker exec -it my-nginx sh
```

### What Does It Do?

Runs a command inside an already running container.

In this example, it opens a shell inside the container, if `sh` is available.

### Understanding the Options

| Option | Meaning |
|---|---|
| `exec` | Execute a command inside a running container |
| `-i` | Keep standard input open |
| `-t` | Allocate a terminal |
| `sh` | Start a shell |

### Exit the Container Shell

```bash
exit
```

### Important

`docker exec` works with a running container.

If the container has stopped, you must start it before executing commands inside it.

---

## 23. Inspect a Container — docker inspect

### Command

```bash
docker inspect my-nginx
```

### What Does It Do?

Displays detailed information about a container.

It may include:

- Container ID.
- Network configuration.
- IP address.
- Port mappings.
- Mount information.
- Environment variables.
- Container state.

### When Should We Use It?

When troubleshooting or checking detailed container configuration.

---

## 24. View Container Resource Usage — docker stats

### Command

```bash
docker stats
```

### What Does It Do?

Displays live resource usage statistics for running containers.

It can show:

- CPU usage.
- Memory usage.
- Network activity.
- Disk I/O.
- Process information.

### View a Specific Container

```bash
docker stats my-nginx
```

### When Should We Use It?

When an application is using too much CPU or memory and you want to investigate.

---

## 25. Copy Files Between Host and Container — docker cp

Sometimes you need to copy a file from your computer into a container or from a container to your computer.

Docker provides the `docker cp` command.

### Copy a File From Computer to Container

```bash
docker cp index.html my-nginx:/usr/share/nginx/html/index.html
```

This copies `index.html` into the Nginx container.

### Copy a File From Container to Computer

```bash
docker cp my-nginx:/usr/share/nginx/html/index.html ./index.html
```

This copies the container's file into your current directory.

### Remember

- Host = Your computer.
- Container = The Docker environment.
- `docker cp` = Copy files between them.

---

# PART 4: Docker Build Commands

## 26. What Is docker build?

Before learning this command, remember:

A Dockerfile contains instructions for building a Docker image.

`docker build` reads the Dockerfile and builds an image.

### Command

```bash
docker build -t my-app .
```

### Understanding the Command

| Part | Meaning |
|---|---|
| `docker build` | Build an image |
| `-t` | Assign a name or tag |
| `my-app` | Image name |
| `.` | Current directory as the build context |

The build context is the set of files Docker can access for the build.

### Another Example

```bash
docker build -t my-app:v1 .
```

Here:

- `my-app` = Image name.
- `v1` = Image tag.

### Build Using a Different Dockerfile

```bash
docker build -f Dockerfile.dev -t my-app:dev .
```

Here, `-f` specifies the Dockerfile to use.

We will learn Dockerfile and image building step by step in Chapter 05.

---

# PART 5: Docker Network Commands

## 27. List Docker Networks

### Command

```bash
docker network ls
```

### What Does It Do?

Displays available Docker networks.

Docker creates some default networks, including:

- bridge
- host
- none

### Why Are Networks Needed?

Networks allow containers to communicate with each other.

For example, a backend container may need to communicate with a database container.

---

## 28. Create a Docker Network

### Command

```bash
docker network create my-network
```

### What Does It Do?

Creates a new Docker network called `my-network`.

### When Should We Use It?

When you want containers to communicate through a user-defined network.

---

## 29. Inspect a Docker Network

### Command

```bash
docker network inspect my-network
```

Displays information about the network, including connected containers and network configuration.

---

## 30. Connect a Container to a Network

### Command

```bash
docker network connect my-network my-nginx
```

Connects an existing container to a network.

---

## 31. Disconnect a Container From a Network

### Command

```bash
docker network disconnect my-network my-nginx
```

Disconnects a container from a network.

---

## 32. Remove a Docker Network

### Command

```bash
docker network rm my-network
```

Removes a network if no containers are connected to it.

---

# PART 6: Docker Volume Commands

## 33. What Is a Docker Volume?

A Docker Volume is a storage mechanism that allows data to exist separately from a container's writable layer.

Imagine you run a database inside a container.

You store customer records inside it.

If you remove the container, data stored only in the container's writable layer can be lost.

Volumes help preserve important data.

We will learn volumes in detail in Chapter 07.

---

## 34. Create a Volume

### Command

```bash
docker volume create my-volume
```

Creates a named volume called `my-volume`.

---

## 35. List Volumes

### Command

```bash
docker volume ls
```

Displays available Docker volumes.

---

## 36. Inspect a Volume

### Command

```bash
docker volume inspect my-volume
```

Displays detailed information about the volume.

---

## 37. Remove a Volume

### Command

```bash
docker volume rm my-volume
```

Removes the specified volume if it is not in use.

**Warning:** Removing a volume can permanently delete the data stored in it.

---

## 38. Remove Unused Volumes

### Command

```bash
docker volume prune
```

Removes unused anonymous local volumes by default.

To include named volumes:

```bash
docker volume prune -a
```

Be very careful with this command because it can delete important persistent data.

---

# PART 7: Docker Cleanup Commands

## 39. What Is Docker Cleanup?

When working with Docker, your computer may accumulate:

- Unused containers.
- Unused networks.
- Unused images.
- Build cache.
- Unused volumes.

These resources can use disk space.

Docker provides cleanup commands.

---

## 40. Remove Stopped Containers

### Command

```bash
docker container prune
```

Removes all stopped containers.

---

## 41. Remove Unused Networks

### Command

```bash
docker network prune
```

Removes unused networks.

---

## 42. Remove Unused Images

### Command

```bash
docker image prune
```

Removes dangling images.

For all images not referenced by existing containers:

```bash
docker image prune -a
```

---

## 43. Remove Unused Docker Resources

### Command

```bash
docker system prune
```

Removes unused Docker resources, including:

- Stopped containers.
- Unused networks.
- Dangling images.
- Unused build cache.

### Remove More Unused Resources

```bash
docker system prune -a
```

Also removes unused images that are not referenced by existing containers.

### Include Unused Volumes

```bash
docker system prune --volumes
```

Includes eligible unused anonymous volumes in cleanup.

**Important Warning:** Cleanup commands can remove resources you may want to keep. Before running them, check what is stored locally and make sure important data is backed up.

---

# PART 8: Docker Compose Commands

## 44. What Is Docker Compose?

Imagine your application needs:

- Frontend
- Backend
- Database

Starting each container manually can become difficult.

Docker Compose allows us to define these services in a YAML file and manage them together.

We will study Docker Compose in Chapter 08.

For now, let's understand its important commands.

### Start Services

```bash
docker compose up
```

Builds or pulls required images and starts the configured services.

### Start in Background

```bash
docker compose up -d
```

Runs services in detached mode.

### Build and Start Services

```bash
docker compose up -d --build
```

Builds images where required and starts the services.

### Stop and Remove Services

```bash
docker compose down
```

Stops and removes the Compose containers and networks created for the project.

Named volumes are preserved by default.

### View Running Services

```bash
docker compose ps
```

Displays the services and containers managed by the Compose project.

### View Logs

```bash
docker compose logs
```

Displays logs from the Compose services.

### Follow Logs

```bash
docker compose logs -f
```

Continuously displays new log messages.

### View Configuration

```bash
docker compose config
```

Validates and displays the resolved Compose configuration.

### Important Warning

```bash
docker compose down -v
```

This also removes the Compose project's named volumes and attached anonymous volumes.

It can delete persistent application data.

Do not use it casually.

---

# PART 9: Useful Troubleshooting Commands

## 45. Check Why a Container Is Not Running

First, check all containers:

```bash
docker ps -a
```

Look at the STATUS column.

If a container has exited, inspect its logs:

```bash
docker logs container_name
```

You can also inspect its details:

```bash
docker inspect container_name
```

---

## 46. Check Which Process Is Running Inside a Container

### Command

```bash
docker top container_name
```

Displays processes running inside the container.

Useful when you want to understand what the container is doing.

---

## 47. Check Docker Disk Usage

### Command

```bash
docker system df
```

Displays Docker disk usage.

It shows storage used by images, containers, local volumes, and build cache.

### When Should We Use It?

When your computer is running low on disk space and you want to understand how much storage Docker uses.

---

## 48. Get Help for Docker Commands

You don't need to remember every command.

Docker provides built-in help.

### General Help

```bash
docker --help
```

### Help for a Specific Command

```bash
docker run --help
```

```bash
docker image --help
```

```bash
docker volume --help
```

### Why Is This Useful?

You can check:

- Available options.
- Command syntax.
- Usage examples.
- Additional functionality.

**Remember:** When you forget a command option, use `--help`.

---

# PART 10: Important Command Differences

## 49. docker run vs docker start

| docker run | docker start |
|---|---|
| Creates a new container | Starts an existing container |
| Uses an image | Uses a container |
| Creates and starts | Only starts |

## 50. docker pull vs docker build

| docker pull | docker build |
|---|---|
| Downloads an image | Creates an image |
| Uses an image from a registry | Uses a Dockerfile and build context |
| Example: `docker pull nginx` | Example: `docker build -t my-app .` |

## 51. docker stop vs docker rm

| docker stop | docker rm |
|---|---|
| Stops a container | Removes a container |
| Container still exists | Container is deleted |
| Can start it again | Cannot start that removed container |

## 52. docker images vs docker ps

| docker images | docker ps |
|---|---|
| Lists images | Lists running containers |
| Shows image information | Shows container information |

## 53. docker exec vs docker logs

| docker exec | docker logs |
|---|---|
| Executes a command inside a running container | Displays the container's logs |
| Useful for entering a shell | Useful for debugging application output |

---

# PART 11: Practical Example

## 54. Run a Complete Nginx Container Workflow

Let's practice multiple commands together.

### Step 1: Download Nginx

```bash
docker pull nginx
```

### Step 2: Check the Image

```bash
docker images
```

### Step 3: Create and Start a Container

```bash
docker run -d --name practice-nginx -p 8080:80 nginx
```

### Step 4: Check the Container

```bash
docker ps
```

### Step 5: Open the Application

Visit:

http://localhost:8080

You should see the Nginx welcome page.

### Step 6: View Logs

```bash
docker logs practice-nginx
```

### Step 7: Check Container Details

```bash
docker inspect practice-nginx
```

### Step 8: Check Resource Usage

```bash
docker stats practice-nginx
```

Press `Ctrl + C` to stop the live stats display.

### Step 9: Stop the Container

```bash
docker stop practice-nginx
```

### Step 10: Check All Containers

```bash
docker ps -a
```

### Step 11: Start It Again

```bash
docker start practice-nginx
```

### Step 12: Stop and Remove It

```bash
docker stop practice-nginx
docker rm practice-nginx
```

### Step 13: Verify Removal

```bash
docker ps -a
```

The container should no longer appear.

The Nginx image will still be available locally.

---

# PART 12: Docker Command Cheat Sheet

## 55. Basic Commands

| Command | Purpose |
|---|---|
| `docker --version` | Check CLI version |
| `docker info` | View Docker environment information |
| `docker compose version` | Check Compose version |
| `docker run hello-world` | Test Docker |
| `docker --help` | View Docker help |

## 56. Image Commands

| Command | Purpose |
|---|---|
| `docker pull nginx` | Download image |
| `docker images` | List images |
| `docker image inspect nginx` | Inspect image |
| `docker history nginx` | View image history |
| `docker rmi nginx` | Remove image |
| `docker image prune` | Remove dangling images |

## 57. Container Commands

| Command | Purpose |
|---|---|
| `docker run nginx` | Create and start container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker stop name` | Stop container |
| `docker start name` | Start stopped container |
| `docker restart name` | Restart container |
| `docker pause name` | Pause container |
| `docker unpause name` | Resume container |
| `docker rm name` | Remove container |
| `docker logs name` | View logs |
| `docker exec -it name sh` | Open shell |
| `docker inspect name` | Inspect container |
| `docker stats` | View resource usage |
| `docker cp` | Copy files |

## 58. Build Commands

| Command | Purpose |
|---|---|
| `docker build -t app .` | Build image |
| `docker build -t app:v1 .` | Build tagged image |
| `docker build -f Dockerfile.dev -t app:dev .` | Use a specific Dockerfile |

## 59. Network Commands

| Command | Purpose |
|---|---|
| `docker network ls` | List networks |
| `docker network create my-network` | Create network |
| `docker network inspect my-network` | Inspect network |
| `docker network connect my-network container` | Connect container |
| `docker network disconnect my-network container` | Disconnect container |
| `docker network rm my-network` | Remove network |

## 60. Volume Commands

| Command | Purpose |
|---|---|
| `docker volume create my-volume` | Create volume |
| `docker volume ls` | List volumes |
| `docker volume inspect my-volume` | Inspect volume |
| `docker volume rm my-volume` | Remove volume |
| `docker volume prune` | Remove unused anonymous volumes |

## 61. Cleanup Commands

| Command | Purpose |
|---|---|
| `docker container prune` | Remove stopped containers |
| `docker image prune` | Remove dangling images |
| `docker network prune` | Remove unused networks |
| `docker system prune` | Clean unused resources |
| `docker system df` | Check Docker disk usage |

## 62. Compose Commands

| Command | Purpose |
|---|---|
| `docker compose up` | Start services |
| `docker compose up -d` | Start in background |
| `docker compose up -d --build` | Build and start |
| `docker compose down` | Stop and remove services |
| `docker compose ps` | List Compose services |
| `docker compose logs` | View service logs |
| `docker compose config` | Validate configuration |

---

# PART 13: Practice Questions

Try answering these questions in your own words.

1. What is the purpose of `docker --version`?
2. What is the difference between `docker pull` and `docker build`?
3. What does `docker images` display?
4. What is the difference between `docker ps` and `docker ps -a`?
5. What does the `-d` option do in `docker run`?
6. What is the purpose of `--name`?
7. What is the difference between `docker stop` and `docker rm`?
8. What does `docker logs` do?
9. What is the purpose of `docker exec`?
10. What does `docker inspect` display?
11. What does `docker stats` show?
12. What is the purpose of `docker cp`?
13. What does `docker network create` do?
14. Why do we use `docker volume create`?
15. What does `docker system prune` do?
16. What is the difference between `docker compose up` and `docker compose down`?
17. Which command can you use to check Docker disk usage?
18. How can you get help for a Docker command?

---

# PART 14: Interview Questions With Answers

**Q1. How do you check the Docker version?**

Answer: Use `docker --version` to display the installed Docker CLI version.

**Q2. What is the difference between docker pull and docker build?**

Answer: `docker pull` downloads an existing image from a registry, while `docker build` creates a new image using a Dockerfile and build context.

**Q3. How do you list all Docker containers?**

Answer: Use `docker ps -a` to list running and stopped containers.

**Q4. How do you stop a Docker container?**

Answer: Use `docker stop container_name`.

**Q5. How do you remove a Docker container?**

Answer: Use `docker rm container_name` after stopping it.

**Q6. How do you view Docker container logs?**

Answer: Use `docker logs container_name`.

**Q7. What is the purpose of docker exec?**

Answer: It executes a command inside an already running container. For example, `docker exec -it my-container sh` opens a shell if available.

**Q8. How do you check Docker disk usage?**

Answer: Use `docker system df`.

**Q9. How do you create a Docker network?**

Answer: Use `docker network create network_name`.

**Q10. What is the purpose of docker volume prune?**

Answer: It removes unused local volumes. By default, it targets unused anonymous volumes. Use it carefully because volumes may contain important data.

**Q11. What does docker system prune do?**

Answer: It removes unused Docker resources, including stopped containers, unused networks, dangling images, and unused build cache.

**Q12. How do you start multiple services using Docker Compose?**

Answer: Use `docker compose up` or `docker compose up -d` to start the services defined in a Compose configuration file.

---

# 15. Final Summary

In this chapter, we learned how to manage Docker using commands.

We covered:

- Basic Docker commands.
- Image management.
- Container management.
- Building images.
- Network management.
- Volume management.
- Docker cleanup.
- Docker Compose commands.
- Troubleshooting commands.

You do not need to memorize every command today.

Focus on understanding the purpose of each command and practicing the commonly used ones.

### Most Important Commands to Remember

```bash
docker pull nginx
docker images
docker build -t my-app .
docker run -d --name my-nginx -p 8080:80 nginx
docker ps
docker ps -a
docker logs my-nginx
docker exec -it my-nginx sh
docker stop my-nginx
docker start my-nginx
docker rm my-nginx
docker rmi nginx
docker compose up -d
docker compose down
```

**Next Chapter: 05 — Dockerfile: How to Create Your Own Docker Image** 🚀

---