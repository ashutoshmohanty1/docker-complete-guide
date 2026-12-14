# 02. Docker Architecture 🏗️

## 1. What Is Docker Architecture?

In the previous chapter, we learned what Docker is and why developers use it.

Now let's understand an important question:

**When we run a Docker command, what actually happens behind the scenes?**

For example, suppose we run:

```bash
docker run hello-world
```

How does Docker understand this command?

Who downloads the image?

Who creates the container?

Who starts the application?

To understand these things, we need to learn Docker Architecture.

### Simple Definition

Docker Architecture explains how different Docker components communicate with each other to build images, create containers, and run applications.

Docker mainly follows a **client-server architecture**.

Don't worry about the word "architecture". It simply means how different parts of a system work together.

---

## 2. Main Components of Docker Architecture

Docker has several important components.

The main components are:

1. Docker Client
2. Docker Daemon
3. Docker Engine
4. Docker Images
5. Docker Containers
6. Docker Registry

Let's understand each one.

---

## 3. Docker Client

### What Is Docker Client?

Docker Client is the tool through which we communicate with Docker.

When we type Docker commands in the terminal, we are using the Docker Client.

For example:

```bash
docker run nginx
```

```bash
docker ps
```

```bash
docker images
```

The Docker Client sends our requests to the Docker Daemon.

### Simple Example

Imagine you visit a restaurant.

- You are the customer.
- You tell the waiter what you want.
- The waiter communicates your order to the kitchen.

Similarly:

- You are the developer.
- Docker Client receives your command.
- Docker Client sends the request to Docker Daemon.

**Remember:** Docker Client is the interface we use to communicate with Docker.

---

## 4. Docker Daemon (dockerd)

### What Is Docker Daemon?

Docker Daemon is a background service responsible for performing Docker operations.

It is commonly known as `dockerd`.

It manages tasks such as:

- Building Docker images.
- Creating containers.
- Starting containers.
- Stopping containers.
- Managing Docker networks.
- Managing Docker volumes.

When the Docker Client sends a request, Docker Daemon receives and processes it.

### Simple Example

Imagine you are a restaurant customer.

You give your order to the waiter.

The waiter sends your order to the kitchen.

The kitchen prepares your food.

Here:

| Restaurant | Docker |
|---|---|
| Customer | Developer |
| Waiter | Docker Client |
| Kitchen | Docker Daemon |
| Preparing food | Performing Docker operations |

**Remember:** Docker Client sends requests, and Docker Daemon performs the required operations.

---

## 5. Docker Engine

### What Is Docker Engine?

Docker Engine is the core technology responsible for building and running containers.

It includes important components such as:

- Docker Daemon (`dockerd`)
- Docker API
- Container runtime components

The Docker Engine provides the functionality that allows us to build images and manage containers.

### Main Parts of Docker Engine

**1. Docker Daemon**

The background service that manages Docker objects and operations.

**2. Docker API**

Provides an interface through which Docker clients and other tools communicate with the daemon.

**3. Container Runtime**

Responsible for running containers using lower-level container runtime components.

For example, `containerd` and `runc` are commonly used components in the Docker container execution process.

You don't need to memorize all the internal details right now.

Just remember:

**Docker Engine is the core system that makes Docker operations possible.**

---

## 6. Docker Images

### What Is a Docker Image?

A Docker Image is a packaged template used to create containers.

It contains the application files, required dependencies, and configuration needed to create a container.

For example, if you want to run a Node.js application, you can use a Node.js image as the starting point for your application image.

### Real-World Example

Think about a cake recipe.

A recipe contains:
- Ingredients
- Measurements
- Instructions

You use that recipe to prepare a cake.

Similarly:

- Docker Image = Recipe
- Docker Container = Prepared cake

You can create multiple containers from the same image.

### Important Points

- Images are used to create containers.
- Images are made up of layers.
- Images can be downloaded from registries.
- You can build your own images using a Dockerfile.

We will study images in detail in Chapter 03.

---

## 7. Docker Containers

### What Is a Docker Container?

A container is an isolated environment created from a Docker image.

It is where your application runs.

For example:

You have a Node.js application image.

When you create and start a container from that image, your application can run inside that container.

### Important Points

- Containers are created from images.
- Multiple containers can be created from the same image.
- Containers can be started, stopped, and removed.
- Containers can communicate through Docker networks.
- Container data is not automatically permanent; use volumes or other persistent storage when necessary.

### Image vs Container

| Docker Image | Docker Container |
|---|---|
| Template | Created instance |
| Used to create containers | Runs the application |
| Usually immutable | Has a writable container layer |
| Can create multiple containers | Each container has its own lifecycle |

**Remember:** Image is the template; container is the instance created from it.

---

## 8. Docker Registry

### What Is a Docker Registry?

A Docker Registry is a service that stores and distributes Docker images.

Imagine you have created a Docker image on your computer.

Now you want to share that image with another developer.

You can upload the image to a Docker Registry.

Another developer can download it and create a container from it.

### Popular Docker Registries

**1. Docker Hub**

Docker Hub is a popular public registry where developers can find and share Docker images.

Website: https://hub.docker.com/

**2. GitHub Container Registry (GHCR)**

GitHub provides a container registry that allows developers to store and share container images.

Website: https://ghcr.io/

**3. Amazon Elastic Container Registry (Amazon ECR)**

A container image registry provided by Amazon Web Services.

Website: https://aws.amazon.com/ecr/

### Important Commands

Download an image:

```bash
docker pull nginx
```

Upload an image:

```bash
docker push username/my-image:latest
```

The upload command requires you to authenticate and have permission to push to the target repository.

---

## 9. How Docker Architecture Works

Now let's connect everything.

Suppose you want to run an Nginx web server.

You execute:

```bash
docker run nginx
```

What happens?

### Step-by-Step Process

**Step 1: Developer runs a command**

You type:

```bash
docker run nginx
```

**Step 2: Docker Client receives the command**

The Docker Client understands that you want to run an Nginx container.

**Step 3: Docker Client communicates with Docker Daemon**

The Docker Client sends the request to the Docker Daemon through the Docker API.

**Step 4: Docker Daemon checks for the image**

The daemon checks whether the required Nginx image is available locally.

**Step 5: Docker downloads the image if necessary**

If the image is not available locally, Docker attempts to pull it from a configured registry, such as Docker Hub.

**Step 6: Docker creates a container**

The daemon creates a container using the downloaded or locally available image.

**Step 7: Docker starts the container**

The container starts, and the Nginx process runs inside it.

### Architecture Diagram

```mermaid
flowchart TD
    A["Developer"] --> B["Docker Client"]
    B -->|"Docker API Request"| C["Docker Daemon"]
    C --> D{"Image available locally?"}
    D -->|"No"| E["Docker Registry"]
    E -->|"Download Image"| C
    D -->|"Yes"| F["Create Container"]
    C --> F
    F --> G["Start Container"]
    G --> H["Application Runs"]
```

This is the basic Docker workflow.

---

## 10. What Happens When We Run docker pull?

Let's understand another important command.

```bash
docker pull nginx
```

This command downloads the Nginx image from a registry.

The process is:

1. You execute `docker pull nginx`.
2. Docker Client sends the request to Docker Daemon.
3. Docker Daemon contacts the configured registry.
4. Docker downloads the image layers that are missing locally.
5. Docker stores the image locally.

After downloading, you can check the image using:

```bash
docker images
```

**Important:** `docker pull` downloads an image. It does not start a container.

---

## 11. What Is the Difference Between Docker Client and Docker Daemon?

This is a common interview question.

| Docker Client | Docker Daemon |
|---|---|
| Used to send Docker commands | Performs Docker operations |
| Communicates with the daemon | Receives and processes requests |
| Can run in a terminal | Runs as a background service |
| Example: `docker run nginx` | Creates and starts the requested container |

Simple explanation:

**Docker Client = Request Sender**

**Docker Daemon = Request Handler**

---

## 12. What Is containerd and runc?

You may see these names when learning advanced Docker concepts.

Let's understand them simply.

### containerd

`containerd` is a container runtime that manages the container lifecycle.

It handles tasks such as:

- Managing container lifecycle.
- Managing container images.
- Coordinating container execution.

### runc

`runc` is a low-level container runtime.

It is responsible for creating and running containers according to the OCI (Open Container Initiative) specifications.

### Simple Relationship

```text
Docker CLI
    |
    v
Docker Daemon
    |
    v
containerd
    |
    v
runc
    |
    v
Running Container
```

This is a simplified view of the common Docker container execution path.

You do not need to understand every internal detail yet. The important point is that Docker uses these components to manage and run containers.

---

## 13. Docker Architecture in Docker Desktop

If you use Docker Desktop on Windows or macOS, there is an additional detail.

Docker Desktop provides the Docker development environment and manages the components required to run Docker containers.

On Windows, Docker Desktop commonly uses the WSL 2 backend or Hyper-V, depending on configuration.

When using Linux containers with WSL 2, the Docker Engine runs in a Linux environment rather than directly as a normal Windows application.

### Simple Understanding

```text
Windows Computer
       |
       v
Docker Desktop
       |
       v
Linux Environment (WSL 2)
       |
       v
Docker Engine
       |
       v
Containers
```

This diagram represents a common Windows Docker Desktop setup using WSL 2. Other configurations are possible.

---

## 14. Practical Commands

Let's try some commands on your computer.

### Check Docker Version

```bash
docker --version
```

Displays the installed Docker CLI version.

### Check Docker Information

```bash
docker info
```

Displays information about your Docker environment, including the server and storage details.

### Check Running Containers

```bash
docker ps
```

Displays currently running containers.

### Check All Containers

```bash
docker ps -a
```

Displays running and stopped containers.

### Check Downloaded Images

```bash
docker images
```

Displays images stored locally.

### Download Nginx Image

```bash
docker pull nginx
```

Downloads the Nginx image.

### Run Nginx Container

```bash
docker run -d --name my-nginx -p 8080:80 nginx
```

Explanation:

- `docker run`: Creates and starts a container.
- `-d`: Runs it in the background.
- `--name my-nginx`: Gives the container a name.
- `-p 8080:80`: Maps host port 8080 to container port 80.
- `nginx`: Specifies the image.

Now open this URL in your browser:

http://localhost:8080

You should see the Nginx welcome page.

### Stop the Container

```bash
docker stop my-nginx
```

### Remove the Container

```bash
docker rm my-nginx
```

Removing the container does not automatically remove its image.

---

## 15. Quick Revision

| Component | Purpose |
|---|---|
| Docker Client | Sends commands and requests |
| Docker Daemon | Performs Docker operations |
| Docker Engine | Core container-building and management technology |
| Docker API | Communication interface |
| Docker Image | Template for creating containers |
| Docker Container | Isolated environment where an application runs |
| Docker Registry | Stores and distributes images |
| containerd | Manages container lifecycle |
| runc | Creates and runs containers at a low level |

### Remember This Flow

```text
Developer
   |
   v
Docker Client
   |
   v
Docker Daemon
   |
   v
Docker Engine Components
   |
   v
Docker Image
   |
   v
Docker Container
   |
   v
Application Runs
```

---

## 16. Practice Questions

Try answering these questions in your own words.

1. What is Docker Architecture?
2. What is Docker Client?
3. What is Docker Daemon?
4. What is Docker Engine?
5. What is Docker API?
6. What is a Docker Image?
7. What is a Docker Container?
8. What is a Docker Registry?
9. What happens when we execute `docker run nginx`?
10. What is the difference between `docker pull` and `docker run`?
11. What is containerd?
12. What is runc?
13. What is the purpose of Docker Hub?
14. What is the difference between Docker Client and Docker Daemon?

---

## 17. Interview Questions with Answers

**Q1. Explain Docker Architecture.**

Answer: Docker follows a client-server architecture. The Docker Client sends requests to the Docker Daemon through the Docker API. The daemon manages Docker objects such as images, containers, networks, and volumes.

**Q2. What is Docker Daemon?**

Answer: Docker Daemon (`dockerd`) is a background service responsible for managing Docker operations, including building images and creating, starting, and stopping containers.

**Q3. What is Docker Client?**

Answer: Docker Client is the command-line interface used to communicate with Docker Daemon.

**Q4. What is Docker Registry?**

Answer: A Docker Registry is a service used to store and distribute Docker images. Docker Hub is a popular example.

**Q5. What happens when you execute `docker run nginx`?**

Answer: Docker checks whether the Nginx image is available locally. If it is missing, Docker pulls it from a registry. Docker then creates and starts a container from that image.

**Q6. What is the difference between `docker pull` and `docker run`?**

Answer: `docker pull` downloads an image. `docker run` creates and starts a container from an image. If the required image is missing locally, `docker run` normally attempts to pull it.

**Q7. What is containerd?**

Answer: containerd is a container runtime responsible for managing container lifecycle operations and coordinating container execution.

**Q8. What is runc?**

Answer: runc is a low-level container runtime that creates and runs containers according to OCI specifications.

**Q9. Can Docker Client and Docker Daemon run on different machines?**

Answer: Yes. A Docker Client can communicate with a remote Docker Daemon when the connection is configured securely.

**Q10. What is Docker Engine?**

Answer: Docker Engine is the core technology that provides functionality for building images and managing containers.

---

## 18. Final Summary

In this chapter, we learned how Docker works internally.

The Docker Client sends commands, and the Docker Daemon performs the requested operations.

Docker Engine provides the core functionality for managing images and containers. Docker Registry stores and distributes images.

We also learned about containerd and runc, which help manage and run containers.

Now you understand the basic internal working of Docker.

**Next Chapter: 03 — Docker Images and Containers** 🐳

---