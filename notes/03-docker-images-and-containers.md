# 03. Docker Images and Containers 🐳

## 1. Introduction

In the previous chapters, we learned:

- What Docker is.
- Why Docker is used.
- How Docker works internally.
- What Docker Client and Docker Daemon do.

Now let's understand two of the most important Docker concepts:

1. Docker Images
2. Docker Containers

These two concepts are used almost every time we work with Docker.

---

## 2. What Is a Docker Image?

### Simple Definition

A Docker Image is a read-only template used to create Docker containers.

It contains the files, software, dependencies, and configuration needed to create a container.

Let's understand this with a real-world example.

### Real-World Example: Cake Recipe

Imagine you have a cake recipe.

The recipe contains:

- Ingredients
- Measurements
- Instructions
- Baking temperature

You can use the same recipe to make multiple cakes.

Similarly:

- Docker Image = Cake Recipe
- Docker Container = Prepared Cake

One Docker image can be used to create multiple containers.

### Simple Diagram

```text
             Docker Image
             (Template)
                  |
          +-------+-------+
          |       |       |
          v       v       v
      Container Container Container
          1       2       3
```

All three containers can be created from the same image.

Each container has its own identity and lifecycle.

### Example

Suppose you download the Nginx image:

```bash
docker pull nginx
```

This downloads the Nginx image to your computer.

You can check it using:

```bash
docker images
```

Example output:

```text
REPOSITORY   TAG       IMAGE ID       SIZE
nginx        latest    abc123         ...
```

The actual image ID and size will be different on your computer.

**Important:** Downloading an image does not automatically start an application. You need to create and start a container.

---

## 3. What Does a Docker Image Contain?

A Docker image contains everything required to create a container for an application.

For example, imagine you have a Node.js application.

Its Docker image may contain:

1. Base operating system files or a minimal filesystem.
2. Node.js runtime.
3. Application dependencies.
4. Application source code.
5. Configuration files.
6. Instructions for starting the application.

### Example Structure

```text
Node.js Docker Image
        |
        +-- Base Image Files
        |
        +-- Node.js Runtime
        |
        +-- npm Dependencies
        |
        +-- Application Code
        |
        +-- Startup Configuration
```

The exact contents depend on how the image is built.

**Remember:** An image packages the environment needed to create a container.

---

## 4. What Are Docker Image Layers?

This is an important concept.

Docker images are built using layers.

A layer is a set of filesystem changes added during the image-building process.

Imagine you are preparing a Node.js application image.

You might have instructions like:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["node", "server.js"]
```

Docker uses these instructions to build the image.

Many of these instructions create filesystem layers.

### Simple Layer Diagram

```text
+-----------------------------+
| Application Source Code     |
+-----------------------------+
| Installed Dependencies      |
+-----------------------------+
| Application Directory       |
+-----------------------------+
| Base Image                  |
+-----------------------------+
```

Think of these layers like building blocks.

One layer is placed on top of another to create the final image.

### Why Are Layers Useful?

Layers provide several benefits:

**1. Faster Builds**

Docker can reuse unchanged layers from previous builds.

**2. Less Downloading**

If an image already has some required layers, Docker may only need to download the missing layers.

**3. Storage Efficiency**

Images can share common layers instead of storing duplicate copies of the same content.

### Example

Suppose you build two Node.js application images using the same base image.

Both images may reuse common Node.js base-image layers.

This can save storage and download time.

**Remember:** Docker layers help make image building and distribution more efficient.

---

## 5. What Is a Docker Container?

### Simple Definition

A Docker Container is an isolated environment created from a Docker image.

It is where an application runs.

Let's use our cake example again.

- Recipe = Image
- Prepared cake = Container

You cannot eat the recipe, but you can eat the cake prepared using it.

Similarly, an image is a template, while a container is the environment created from that image.

### Example

Let's create an Nginx container.

```bash
docker run -d --name my-nginx nginx
```

Explanation:

| Part | Meaning |
|---|---|
| `docker run` | Creates and starts a container |
| `-d` | Runs it in the background |
| `--name my-nginx` | Gives the container a name |
| `nginx` | Image used to create the container |

Now check the running container:

```bash
docker ps
```

You should see a container named `my-nginx`.

Congratulations! You have created and started a Docker container.

---

## 6. Can We Create Multiple Containers From One Image?

Yes!

This is one of the useful features of Docker.

For example, suppose you have downloaded the Nginx image.

You can create multiple containers from that same image.

```bash
docker run -d --name nginx-one -p 8081:80 nginx
```

```bash
docker run -d --name nginx-two -p 8082:80 nginx
```

```bash
docker run -d --name nginx-three -p 8083:80 nginx
```

Now you have three containers using the same image.

Check them:

```bash
docker ps
```

You can access them using:

- http://localhost:8081
- http://localhost:8082
- http://localhost:8083

Each container has a different name and host port mapping.

### Diagram

```text
              Nginx Image
                   |
        +----------+----------+
        |          |          |
        v          v          v
     nginx-one  nginx-two  nginx-three
       :8081      :8082       :8083
```

**Important:** The containers have separate writable layers and configurations, even though they share the same underlying image layers.

---

## 7. Difference Between Docker Image and Docker Container

This is one of the most frequently asked Docker interview questions.

| Docker Image | Docker Container |
|---|---|
| A template | An instance created from an image |
| Used to create containers | Runs an application |
| Read-only image filesystem | Has a writable container layer |
| Can be shared through registries | Has its own lifecycle |
| Can create multiple containers | Created using an image |

### Easy Way to Remember

Think about a class and an object in programming.

- Class = Template
- Object = Instance created from the class
- Docker Image = Template
- Docker Container = Instance created from the image

This is not a perfect technical comparison, but it helps you remember the concept.

---

## 8. Container Lifecycle

A container has different states during its lifetime.

Let's understand the common states.

### 1. Created

The container has been created, but it has not started running.

### 2. Running

The container is running, and its main process is active.

### 3. Paused

The container's processes are temporarily suspended.

### 4. Stopped

The container is no longer running.

It may have stopped normally, failed, or been stopped manually.

### 5. Removed

The container has been deleted.

### Lifecycle Diagram

```mermaid
flowchart TD
    A["Docker Image"] --> B["Create Container"]
    B --> C["Created"]
    C -->|"Start"| D["Running"]
    D -->|"Pause"| E["Paused"]
    E -->|"Unpause"| D
    D -->|"Stop"| F["Stopped"]
    F -->|"Start Again"| D
    C -->|"Remove"| G["Removed"]
    F -->|"Remove"| G
```

A container can be started again after it has stopped, as long as it has not been removed.

---

## 9. Important Commands for Docker Images

Let's learn the most commonly used image commands.

### 1. Download an Image

```bash
docker pull nginx
```

Downloads the Nginx image from a registry.

### 2. List All Images

```bash
docker images
```

Displays locally available images.

### 3. Inspect an Image

```bash
docker image inspect nginx
```

Displays detailed information about an image.

### 4. Remove an Image

```bash
docker rmi nginx
```

Removes an image if it is not being used by a container.

### 5. Remove Unused Images

```bash
docker image prune
```

Removes dangling images that are not referenced by a tag.

To remove all images not used by existing containers, use:

```bash
docker image prune -a
```

Be careful: this may remove images you want to keep locally. Docker may need to download them again later.

### 6. View Image History

```bash
docker history nginx
```

Displays the history of image layers and build instructions.

---

## 10. Important Commands for Docker Containers

### 1. Create and Start a Container

```bash
docker run nginx
```

Creates and starts a container in the foreground.

### 2. Run a Container in the Background

```bash
docker run -d nginx
```

The `-d` option runs the container in detached mode.

### 3. Give a Container a Name

```bash
docker run -d --name my-nginx nginx
```

Creates and starts a container named `my-nginx`.

### 4. List Running Containers

```bash
docker ps
```

Displays running containers.

### 5. List All Containers

```bash
docker ps -a
```

Displays running and stopped containers.

### 6. Stop a Container

```bash
docker stop my-nginx
```

Gracefully stops the container.

### 7. Start a Stopped Container

```bash
docker start my-nginx
```

Starts an existing stopped container.

### 8. Restart a Container

```bash
docker restart my-nginx
```

Restarts an existing container.

### 9. Remove a Container

```bash
docker rm my-nginx
```

Removes a stopped container.

To remove a running container, you must stop it first or explicitly use a force-removal command.

### 10. View Container Logs

```bash
docker logs my-nginx
```

Displays the container's logs.

To follow new log messages:

```bash
docker logs -f my-nginx
```

### 11. Open a Terminal Inside a Running Container

```bash
docker exec -it my-nginx sh
```

This opens a shell inside the container if `sh` is available.

To leave the shell:

```bash
exit
```

### 12. Inspect a Container

```bash
docker inspect my-nginx
```

Displays detailed information about the container.

---

## 11. What Is the Difference Between docker run and docker start?

Beginners often get confused between these two commands.

Let's understand them.

### docker run

Creates a new container from an image and starts it.

Example:

```bash
docker run -d --name my-nginx nginx
```

### docker start

Starts an existing stopped container.

Example:

```bash
docker start my-nginx
```

### Comparison

| docker run | docker start |
|---|---|
| Creates a new container | Uses an existing container |
| Starts the new container | Starts the stopped container |
| Requires an image | Requires an existing container |
| Can configure the new container | Reuses the existing configuration |

**Remember:**

- `docker run` = Create + Start
- `docker start` = Start an existing container

---

## 12. What Happens When a Container Stops?

Suppose you run an Nginx container.

```bash
docker run -d --name my-nginx nginx
```

Now stop it:

```bash
docker stop my-nginx
```

What happens?

- The container stops running.
- The container still exists.
- Its writable container layer is retained.
- You can start it again using `docker start`.

Now remove it:

```bash
docker rm my-nginx
```

The container is deleted.

### Important Concept

**Stopping a container is not the same as removing a container.**

A stopped container still exists on your computer until it is removed.

---

## 13. Do Containers Store Permanent Data?

By default, data written inside a container's writable layer belongs to that container.

If you remove the container, that data is removed with it.

For important data, we should use Docker Volumes or another persistent storage solution.

For example, imagine you are running a database inside a container.

You do not want to lose your database records whenever you remove the container.

Docker Volumes help solve this problem.

We will study this in detail in Chapter 07.

**Remember:** Containers are replaceable, but important application data should be stored separately.

---

## 14. What Is a Container Port?

Applications running inside containers often listen on a port.

For example, Nginx normally listens on port `80`.

However, your computer cannot necessarily access that container port directly.

We can publish the container port to a port on our computer.

Example:

```bash
docker run -d --name my-nginx -p 8080:80 nginx
```

Here:

- `8080` = Port on your computer (host).
- `80` = Port inside the container.

### Diagram

```text
Your Computer
   |
   | localhost:8080
   |
   v
Docker Port Mapping
   |
   | 8080:80
   |
   v
Nginx Container
   |
   | Port 80
   |
   v
Nginx Application
```

Now open:

http://localhost:8080

You should see the Nginx welcome page.

**Important:** `EXPOSE 80` in a Dockerfile documents a container port. It does not publish the port to your computer. The `-p` option publishes it.

---

## 15. What Is a Docker Tag?

A Docker image can have different versions.

We use tags to identify these versions or variants.

For example:

```bash
docker pull nginx:latest
```

```bash
docker pull nginx:alpine
```

```bash
docker pull nginx:1.27
```

In these examples:

- `nginx` = Image name.
- `latest`, `alpine`, `1.27` = Tags.

A tag helps identify which version or variant of an image you want.

### Why Are Tags Important?

Suppose your application depends on a specific Node.js version.

You may use:

```dockerfile
FROM node:22-alpine
```

This makes the base-image choice more explicit than simply using `node:latest`.

For reproducible production deployments, consider pinning a specific image version or digest and updating it deliberately.

**Important:** `latest` does not necessarily mean the newest software version in every situation. It is just a tag.

---

## 16. What Is a Dangling Image?

A dangling image is an image that has no tag and is not referenced by another image.

It may be created during image rebuilding when an older image tag is replaced.

To list dangling images:

```bash
docker images -f dangling=true
```

To remove dangling images:

```bash
docker image prune
```

Do not confuse dangling images with every unused image. An unused image can still have a tag.

---

## 17. Practical Example: Run Multiple Nginx Containers

Let's practice everything we learned.

### Step 1: Download the Nginx Image

```bash
docker pull nginx
```

### Step 2: Check Available Images

```bash
docker images
```

### Step 3: Create the First Container

```bash
docker run -d --name nginx-one -p 8081:80 nginx
```

### Step 4: Create the Second Container

```bash
docker run -d --name nginx-two -p 8082:80 nginx
```

### Step 5: Check Running Containers

```bash
docker ps
```

You should see both containers.

### Step 6: Open Them in Your Browser

First container:

http://localhost:8081

Second container:

http://localhost:8082

Both should show the Nginx welcome page.

### Step 7: Stop Both Containers

```bash
docker stop nginx-one nginx-two
```

### Step 8: Check All Containers

```bash
docker ps -a
```

You should see both containers in the stopped state.

### Step 9: Remove Both Containers

```bash
docker rm nginx-one nginx-two
```

### Step 10: Check Containers Again

```bash
docker ps -a
```

The removed containers should no longer appear.

The Nginx image is still available locally.

Check it:

```bash
docker images
```

You have now practiced the difference between images and containers!

---

## 18. Common Beginner Mistakes

### Mistake 1: Thinking an Image Is a Running Application

An image is a template. You need to create and start a container to run the application.

### Mistake 2: Confusing docker run and docker start

`docker run` creates a new container.

`docker start` starts an existing stopped container.

### Mistake 3: Thinking docker stop Deletes a Container

It does not. The container remains available until you remove it.

### Mistake 4: Removing a Container and Expecting Its Data to Remain

Data stored only in the container's writable layer is removed with the container.

Use volumes for important persistent data.

### Mistake 5: Using the Same Host Port for Multiple Containers

Two containers cannot normally publish the same host IP and port combination at the same time.

For example, use:

```bash
docker run -d --name app-one -p 8081:80 nginx
```

```bash
docker run -d --name app-two -p 8082:80 nginx
```

### Mistake 6: Thinking docker pull Starts a Container

`docker pull` only downloads an image.

Use `docker run` to create and start a container.

---

## 19. Quick Revision

| Concept | Meaning |
|---|---|
| Docker Image | Read-only template used to create containers |
| Docker Container | Isolated environment created from an image |
| Image Layer | Filesystem changes that form part of an image |
| Image Tag | Identifies an image version or variant |
| Container Lifecycle | Created, running, paused, stopped, removed |
| Docker Registry | Stores and distributes images |
| Port Mapping | Connects a host port to a container port |
| Docker Volume | Stores data separately from a container's writable layer |
| Dangling Image | Untagged image not referenced by another image |

### Important Commands Cheat Sheet

| Command | Purpose |
|---|---|
| `docker pull nginx` | Download image |
| `docker images` | List images |
| `docker image inspect nginx` | Inspect image |
| `docker history nginx` | View image history |
| `docker run nginx` | Create and start container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker stop name` | Stop container |
| `docker start name` | Start stopped container |
| `docker restart name` | Restart container |
| `docker rm name` | Remove container |
| `docker rmi nginx` | Remove image |
| `docker logs name` | View container logs |
| `docker exec -it name sh` | Open shell inside container |
| `docker inspect name` | Inspect container |

---

## 20. Practice Questions

Try to answer these questions yourself.

1. What is a Docker Image?
2. What is a Docker Container?
3. What is the difference between an image and a container?
4. Can we create multiple containers from one image?
5. What are Docker image layers?
6. Why are image layers useful?
7. What happens when we run `docker pull nginx`?
8. What is the difference between `docker run` and `docker start`?
9. What is the difference between `docker stop` and `docker rm`?
10. What is a Docker image tag?
11. What is a dangling image?
12. What is the purpose of port mapping?
13. Why do we use Docker Volumes?
14. What is the difference between `docker ps` and `docker ps -a`?
15. Does removing a container automatically remove its image?

---

## 21. Interview Questions with Answers

**Q1. What is a Docker Image?**

Answer: A Docker Image is a read-only template containing the application files, dependencies, and configuration required to create a container.

**Q2. What is a Docker Container?**

Answer: A Docker Container is an isolated environment created from a Docker image in which an application can run.

**Q3. Can multiple containers be created from one image?**

Answer: Yes. Multiple containers can be created from the same image. Each container has its own writable layer and lifecycle.

**Q4. What are Docker Image Layers?**

Answer: Docker image layers are filesystem changes that are combined to form an image. They help Docker reuse common data and make builds and downloads more efficient.

**Q5. What is the difference between docker run and docker start?**

Answer: `docker run` creates a new container and starts it. `docker start` starts an existing stopped container.

**Q6. What is the difference between docker stop and docker rm?**

Answer: `docker stop` stops a running container but keeps it. `docker rm` removes a container.

**Q7. What is a Docker Tag?**

Answer: A Docker Tag is a label used to identify a particular image version or variant, such as `nginx:alpine`.

**Q8. What is port mapping in Docker?**

Answer: Port mapping connects a port on the host machine to a port inside a container, allowing applications to be accessed through the host.

**Q9. What happens to container data when a container is removed?**

Answer: Data stored only in the container's writable layer is removed. Data stored in a separate volume can remain.

**Q10. How can you see all containers, including stopped containers?**

Answer: Use `docker ps -a`.

**Q11. How do you view the logs of a container?**

Answer: Use `docker logs container_name`.

**Q12. How do you remove a Docker image?**

Answer: Use `docker rmi image_name`, provided the image is not being used by an existing container.

---

## 22. Final Summary

In this chapter, we learned:

- Docker Images are templates used to create containers.
- Docker Containers are isolated environments in which applications run.
- Multiple containers can be created from one image.
- Docker images consist of layers.
- Containers have different lifecycle states.
- Docker tags identify image versions and variants.
- Port mapping allows us to access container applications.
- Docker Volumes help preserve important data.

**Most Important Concept:**

```text
Docker Image = Template

Docker Container = Instance created from the Image
```

Now you understand two of the most important parts of Docker.

**Next Chapter: 04 — Essential Docker Commands** 🐳

---