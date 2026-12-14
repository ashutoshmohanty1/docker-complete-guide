# 02. Docker Architecture 🏗️

## 1. What Is Docker Architecture?

In the previous chapter, we learned what Docker is and why developers use it.

Now let's understand how Docker works internally.

**Docker Architecture** describes the components of Docker and how they communicate with each other to build images, run containers, and manage applications.

Docker mainly follows a **client-server architecture**.

This means Docker has two important sides:

1. Docker Client — sends instructions.
2. Docker Daemon — performs Docker operations.

Let's understand everything step by step.

---

## 2. Main Components of Docker Architecture

Docker architecture has four important components:

1. Docker Client
2. Docker Daemon
3. Docker Images
4. Docker Registry

Let's understand each one.

### 2.1 Docker Client

The Docker Client is the interface through which we communicate with Docker.

Whenever we execute a Docker command in the terminal, we are using the Docker Client.

Examples:

```bash
docker run nginx
docker ps
docker images
docker build -t myapp .
docker pull nginx
```

The Docker Client sends requests to the Docker Daemon using the Docker API.

**In simple words:** Docker Client takes our instructions and sends them to Docker Daemon.

### 2.2 Docker Daemon

Docker Daemon is a background service responsible for managing Docker objects.

It performs tasks such as:

- Building Docker images.
- Creating containers.
- Starting and stopping containers.
- Managing networks.
- Managing volumes.
- Communicating with image registries when required.

The Docker Daemon is commonly called `dockerd`.

**In simple words:** The Docker Daemon does the actual work after receiving instructions from the Docker Client.

### 2.3 Docker Images

A Docker Image is a read-only template used to create containers.

An image contains the application files, required dependencies, and configuration needed to start an application.

For example:

```bash
docker pull nginx
```

This command downloads the Nginx image from a registry.

We will study images in detail in Chapter 03.

### 2.4 Docker Registry

A Docker Registry is a place where Docker images are stored and distributed.

For example, Docker Hub is a popular public registry.

Imagine you want to use the Nginx image.

You can download it using:

```bash
docker pull nginx
```

Docker checks whether the image is available locally. If it is not available, Docker can download it from a registry.

You can also upload your own images to a registry.

Examples of registries:

- Docker Hub
- GitHub Container Registry (GHCR)
- Amazon Elastic Container Registry (ECR)
- Azure Container Registry (ACR)
- Google Artifact Registry

**In simple words:** A registry is like an online storage location for Docker images.

---

## 3. Docker Architecture Diagram

Let's connect all the components.

```mermaid
flowchart TD
    A["User"] --> B["Docker Client (CLI)"]
    B <-->|"Docker API"| C["Docker Daemon (dockerd)"]
    C --> D["Images"]
    C --> E["Containers"]
    C --> F["Networks"]
    C --> G["Volumes"]
    C <-->|"Pull / Push Images"| H["Docker Registry"]
```

### How the diagram works

1. The user enters a Docker command.
2. Docker Client receives the command.
3. Docker Client communicates with Docker Daemon through the Docker API.
4. Docker Daemon performs the requested operation.
5. It manages images, containers, networks, or volumes.
6. If an image needs to be downloaded or uploaded, the daemon communicates with a registry.

---

## 4. What Is Docker Engine?

You may frequently hear the term **Docker Engine**.

Docker Engine is the core technology used to build and run containers.

It includes important components such as:

- Docker Daemon (`dockerd`)
- Docker API
- Docker CLI (command-line interface)

The Docker Daemon manages Docker objects, while the API provides a way for clients to communicate with it.

The CLI is a commonly used client for sending commands.

**Remember:** Docker Engine is not just another name for Docker Daemon. The daemon is one of the main components of Docker Engine.

---

## 5. What Happens When We Execute `docker run nginx`?

This is one of the most important examples in Docker architecture.

Suppose you open your terminal and execute:

```bash
docker run nginx
```

What happens behind the scenes?

Let's understand it step by step.

### Step 1: Docker Client Receives the Command

You enter:

```bash
docker run nginx
```

The Docker Client understands that you want to create and start a container using the Nginx image.

### Step 2: Docker Client Sends a Request

The Docker Client sends a request to the Docker Daemon through the Docker API.

### Step 3: Docker Daemon Checks the Image

Docker Daemon checks whether the required Nginx image is available locally.

**If the image exists:**

Docker can use the local image.

**If the image does not exist:**

Docker attempts to download it from a configured registry, such as Docker Hub.

### Step 4: Docker Creates a Container

After obtaining the image, Docker creates a container from it.

The container receives its own isolated runtime environment.

### Step 5: Docker Starts the Container

Docker starts the container and runs the default command configured in the image.

For the official Nginx image, this starts the Nginx web server.

### Complete Workflow

```mermaid
flowchart TD
    A["Execute: docker run nginx"] --> B["Docker Client"]
    B --> C["Docker Daemon"]
    C --> D{"Is Nginx image available locally?"}
    D -->|"Yes"| E["Use Local Image"]
    D -->|"No"| F["Pull Image from Registry"]
    F --> E
    E --> G["Create Container"]
    G --> H["Start Container"]
    H --> I["Nginx Application Runs"]
```

**Important:** The command `docker run nginx` does not automatically publish Nginx's port to your computer. To access it through your browser, you can use:

```bash
docker run -d -p 8080:80 --name my-nginx nginx
```

Now open:

```text
http://localhost:8080
```

Here:

- `-d` runs the container in the background.
- `-p 8080:80` maps host port 8080 to container port 80.
- `--name my-nginx` gives the container a name.
- `nginx` specifies the image.

---

## 6. What Are containerd and runc?

You may see these names when learning more about Docker internals.

They are important components involved in running containers.

### 6.1 containerd

`containerd` is a container runtime that manages the container lifecycle.

It handles tasks such as:

- Managing container images.
- Managing container lifecycle operations.
- Coordinating container execution.
- Managing storage and related container resources.

Docker Daemon commonly uses containerd to manage container execution.

### 6.2 runc

`runc` is a low-level container runtime.

It is responsible for creating and running containers according to the Open Container Initiative (OCI) specifications.

It works with operating-system features such as namespaces and control groups.

**In simple words:**

- Docker Daemon manages Docker operations.
- containerd manages container lifecycle.
- runc creates and starts the container process.

### Simplified Runtime Flow

```mermaid
flowchart TD
    A["Docker CLI"] --> B["Docker Daemon"]
    B --> C["containerd"]
    C --> D["runc"]
    D --> E["Container Process Starts"]
```

This is a simplified view. Docker's internal implementation includes additional components and steps.

---

## 7. What Are Namespaces and Control Groups?

Containers need isolation and resource management.

Linux provides two important technologies that help make this possible.

### 7.1 Namespaces

Namespaces provide isolation between processes.

For example, different containers can have separate views of:

- Processes
- Network interfaces
- Hostnames
- Mount points
- User IDs

Imagine two containers running on the same computer.

One container can have its own process view, while the other container has a different process view.

This helps keep their environments separate.

### 7.2 Control Groups (cgroups)

Control groups help manage and limit resource usage.

For example, you can configure a container to use a limited amount of:

- CPU
- Memory
- Other system resources

This helps prevent one container from consuming all available resources.

### Simple Difference

| Feature | Namespaces | Control Groups |
|---|---|---|
| Main purpose | Isolation | Resource management |
| Example | Separate process views | Memory limits |
| Helps with | Keeping environments separate | Controlling resource usage |

**Remember:**

Namespaces help isolate containers.

Control groups help control their resource consumption.

---

## 8. What Is Docker Desktop?

If you are using Windows or macOS, you may be using Docker Desktop.

Docker Desktop is an application that makes it easier to develop and manage containers on your computer.

It provides:

- Docker Engine integration.
- Docker CLI.
- Docker Compose.
- Graphical user interface.
- Container and image management.
- Integration with development tools.

### How Docker Works on Windows

Docker containers use Linux kernel features when running Linux containers.

Windows does not natively provide the Linux kernel environment required for Linux containers.

Docker Desktop commonly uses the Windows Subsystem for Linux 2 (WSL 2) backend to provide a Linux environment.

A simplified view:

```mermaid
flowchart TD
    A["Windows Computer"] --> B["Docker Desktop"]
    B --> C["WSL 2 Linux Environment"]
    C --> D["Docker Engine"]
    D --> E["Linux Containers"]
```

**Note:** Docker Desktop can also use other supported configurations. The diagram shows a common Windows setup.

---

## 9. Docker Client vs Docker Daemon vs Docker Engine

These terms can be confusing, so let's compare them.

| Component | Responsibility |
|---|---|
| Docker Client | Sends commands and requests |
| Docker Daemon | Manages images, containers, networks, and volumes |
| Docker Engine | Core Docker technology that includes the daemon and API |
| Docker Registry | Stores and distributes images |
| containerd | Manages container lifecycle |
| runc | Creates and runs container processes |

---

## 10. Useful Commands to Understand Docker Architecture

You can run these commands in PowerShell, Command Prompt, or a terminal.

### Check Docker Version

```bash
docker --version
```

Displays the installed Docker CLI version.

### Check Docker Information

```bash
docker info
```

Displays information about the Docker environment, including server details, storage, and container information.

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

### Check Available Images

```bash
docker images
```

Displays Docker images available locally.

### Check Docker System Information

```bash
docker system df
```

Displays Docker disk usage.

### Check Docker Compose Version

```bash
docker compose version
```

Displays the installed Docker Compose version.

---

## 11. Important Points to Remember

1. Docker uses a client-server architecture.
2. Docker Client sends requests to Docker Daemon.
3. Docker Daemon manages Docker objects.
4. Docker Images are used to create containers.
5. Docker Registries store and distribute images.
6. Docker Engine is the core technology for building and running containers.
7. containerd manages container lifecycle operations.
8. runc creates and runs container processes.
9. Namespaces provide isolation.
10. Control groups manage resource usage.
11. Docker Desktop helps run and manage Docker on Windows and macOS.

---

## 12. Quick Revision

Let's understand the complete process in one example.

When you execute:

```bash
docker run nginx
```

The following things happen:

1. Docker Client receives your command.
2. Docker Client sends a request to Docker Daemon.
3. Docker Daemon checks for the Nginx image.
4. If necessary, the image is downloaded from a registry.
5. Docker creates a container.
6. Docker uses its runtime components to start the container process.
7. Nginx starts running inside the container.

This is the basic working process of Docker architecture.

---

## 13. Practice Questions

Try answering these questions in your own words.

1. What is Docker Architecture?
2. What is Docker Client?
3. What is Docker Daemon?
4. What is Docker Engine?
5. What is Docker Registry?
6. What happens when we execute `docker run nginx`?
7. What is containerd?
8. What is runc?
9. What is the difference between namespaces and control groups?
10. What is Docker Desktop?
11. Why does Docker Desktop use WSL 2 for Linux containers on Windows?
12. What is the purpose of Docker API?

### Interview Questions with Answers

**Q1. Explain Docker Architecture.**

Answer: Docker follows a client-server architecture. The Docker Client communicates with the Docker Daemon through the Docker API. The daemon manages images, containers, networks, and volumes. Registries store and distribute images.

**Q2. What is Docker Daemon?**

Answer: Docker Daemon (`dockerd`) is a background service responsible for managing Docker objects, including images, containers, networks, and volumes.

**Q3. What is Docker Client?**

Answer: Docker Client is the interface used to communicate with Docker. It sends commands to the Docker Daemon through the Docker API.

**Q4. What happens when we execute `docker run nginx`?**

Answer: Docker checks whether the Nginx image is available locally. If it is missing, Docker attempts to pull it from a registry. It then creates and starts a container using that image.

**Q5. What is the difference between Docker Engine and Docker Daemon?**

Answer: Docker Engine is the core Docker technology. Docker Daemon is one of its main components and manages Docker objects and operations.

**Q6. What is containerd?**

Answer: containerd is a container runtime responsible for managing container lifecycle operations, including container execution and image management.

**Q7. What is runc?**

Answer: runc is a low-level container runtime that creates and runs containers according to OCI specifications.

**Q8. What are Linux namespaces?**

Answer: Namespaces provide isolation by giving processes separate views of system resources such as processes, networks, and mount points.

**Q9. What are control groups?**

Answer: Control groups (cgroups) help manage and limit resource consumption, such as CPU and memory usage.

**Q10. What is Docker Desktop?**

Answer: Docker Desktop is an application that provides tools and integration for building, running, and managing containers on desktop operating systems.

---

## 14. Final Summary

Docker Architecture explains how Docker works internally.

The Docker Client sends instructions, and the Docker Daemon performs the requested operations. Images are used to create containers, while registries store and distribute images.

Behind the scenes, containerd and runc help manage and execute containers. Linux namespaces and control groups provide isolation and resource management.

Understanding Docker Architecture helps us understand what happens when we execute Docker commands.

**Next Chapter: 03 — Docker Images and Containers** 🐳