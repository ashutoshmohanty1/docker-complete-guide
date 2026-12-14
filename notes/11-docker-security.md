# Chapter 11: Docker Security

## 1. What Is Docker Security?

Docker security means protecting our Docker containers, images, applications, and data from unauthorized access or attacks.

Imagine you have a house:

- The front door needs a lock.
- Only authorized people should enter.
- Important documents should be stored safely.
- You should not give everyone the master key.

Docker security works in a similar way.

We need to make sure that:
- Only trusted images are used.
- Containers do not get unnecessary permissions.
- Passwords and API keys stay private.
- Only required ports are accessible.
- Containers and Docker itself are kept updated.

**Remember:** A Docker container is not automatically secure just because it runs inside Docker.

---

## 2. Run Containers as a Non-Root User

### What is root?

In Linux, `root` is the administrator account.

It has very high permissions and can perform almost any operation on the system.

By default, some Docker images run applications as the root user.

This can be dangerous.

For example, if an attacker finds a weakness in your application, running it as root may give the attacker more permissions than necessary.

### Better approach: Create a normal user

Instead of running your application as root, create a normal user.

Example Dockerfile:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN addgroup -S appgroup && adduser -S appuser -G appgroup

USER appuser

EXPOSE 3000

CMD ["node", "server.js"]
```

Let's understand:

```dockerfile
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
```

- Creates a group named `appgroup`.
- Creates a user named `appuser`.
- Adds the user to the group.

```dockerfile
USER appuser
```

This tells Docker to run subsequent commands and the application using `appuser` instead of root.

**Important:** Make sure your application files and folders are accessible to this user. Some applications need write permission for particular directories.

### Check which user is running

After starting the container:

```powershell
docker exec -it my-container whoami
```

If the container is configured correctly, you should see:

```text
appuser
```

**Remember:** Running applications as a non-root user reduces the damage that can happen if an application is compromised.

---

## 3. Never Store Passwords and Secrets in Dockerfiles

### What are secrets?

Secrets are private values that should not be shared publicly.

Examples:

- Database passwords
- API keys
- JWT secret keys
- Access tokens
- Private certificates

Consider this Dockerfile:

```dockerfile
FROM node:22-alpine

ENV DB_PASSWORD=mysecretpassword
ENV JWT_SECRET=mysecretkey
```

This is a bad practice.

Why?

Because secret values can become visible through image configuration, build metadata, or other inspection methods.

Anyone who gets access to the image may be able to discover sensitive information.

### Better approach: Use environment variables at runtime

For local development, you can use a `.env` file.

Example `.env`:

```env
DB_PASSWORD=mysecretpassword
JWT_SECRET=mysecretkey
```

Add `.env` to `.gitignore`:

```gitignore
.env
```

You can pass the file when starting a container:

```powershell
docker run --env-file .env my-app
```

Your application can read these values through environment variables.

For example, in Node.js:

```javascript
const password = process.env.DB_PASSWORD;
const jwtSecret = process.env.JWT_SECRET;
```

### Important security warning

An environment variable is better than hardcoding a secret in a Dockerfile, but it is not a complete secret-management solution.

Environment variables may be visible to users who have permission to inspect the container.

For sensitive production applications, use a proper secret-management system or your deployment platform's secret feature.

### What are Docker build secrets?

Sometimes a secret is needed only while building an image.

For example, you may need a private package registry token.

Docker BuildKit supports build secrets.

Example:

```dockerfile
# syntax=docker/dockerfile:1

FROM node:22-alpine

WORKDIR /app

RUN --mount=type=secret,id=npm_token \
    TOKEN=$(cat /run/secrets/npm_token) && \
    echo "Private package installation happens here"
```

Build command:

```powershell
docker build --secret id=npm_token,src=./npm_token.txt -t my-app .
```

The secret is mounted temporarily for that build instruction instead of being copied into the image.

The example only demonstrates how to access the secret. A real package installation command must actually use the token.

**Remember:** Never upload `.env` files, passwords, or secret keys to GitHub.

---

## 4. Use Trusted Docker Images

A Docker image is the template used to create a container.

For example:

```dockerfile
FROM node:22-alpine
```

This uses an official Node.js image based on Alpine Linux.

But not every image available online is trustworthy.

An attacker could publish an image containing malicious software.

### Good practices

1. Prefer official images or images from trusted publishers.
2. Check the publisher and repository before downloading.
3. Read the image documentation.
4. Avoid unknown images with very few details.
5. Keep images updated.
6. Use specific image tags instead of relying blindly on `latest`.

Example:

```dockerfile
FROM node:22-alpine
```

This is clearer than:

```dockerfile
FROM node:latest
```

For stronger reproducibility, production systems can pin an image by its digest.

Example:

```dockerfile
FROM node:22-alpine@sha256:YOUR_VERIFIED_DIGEST
```

Replace the placeholder with the real digest of the image you have verified.

**Remember:** Downloading an image is like installing software. Always consider where it comes from.

---

## 5. Keep Docker Images Updated

Old images may contain known security weaknesses.

For example, an old operating system package inside an image may have a vulnerability that has already been fixed in a newer release.

### Pull an updated image

```powershell
docker pull node:22-alpine
```

### Rebuild your application image

```powershell
docker build --pull -t my-app .
```

The `--pull` option tells Docker to check for a newer version of the base image.

### Why rebuild?

Updating an image on your computer does not automatically update containers that were created from an older image.

You must rebuild the application image and recreate the container.

For Docker Compose:

```powershell
docker compose build --pull
docker compose up -d
```

**Remember:** Keep your base images, application dependencies, and Docker installation updated.

---

## 6. Do Not Expose Unnecessary Ports

A port is a communication endpoint that allows applications to send and receive data.

For example:

```dockerfile
EXPOSE 3000
```

This documents that the application uses port 3000.

But remember:

**EXPOSE does not publish a port to your computer or the internet.**

To publish a port, we use `-p`:

```powershell
docker run -d -p 3000:3000 my-app
```

This makes the container's port 3000 accessible through port 3000 on the host.

### Security problem

Suppose your database is running inside a container.

You probably do not want everyone on the network to access it.

Avoid publishing database ports unless access is genuinely required.

For example, instead of:

```powershell
docker run -d -p 27017:27017 mongo
```

You could run:

```powershell
docker run -d --name database mongo
```

Other containers on the same Docker network can communicate with it without publishing its database port to the host.

### Bind a port to localhost

If you need access only from your own computer, you can bind the port to localhost:

```powershell
docker run -d -p 127.0.0.1:3000:3000 my-app
```

This makes the published port accessible through the host's loopback interface rather than all host network interfaces.

**Remember:** Publish only the ports your application actually needs.

---

## 7. Use Docker Networks Properly

Docker networks allow containers to communicate with each other.

For example, imagine an application with:

- Frontend
- Backend
- Database

A good design is to allow only the communication that is required.

Example:

```text
Frontend
   |
   v
Backend
   |
   v
Database
```

The frontend communicates with the backend.

The backend communicates with the database.

The database does not need to be directly accessible from the internet.

### Create a network

```powershell
docker network create app-network
```

### Run a database container

```powershell
docker run -d `
  --name database `
  --network app-network `
  mongo
```

### Run a backend container

```powershell
docker run -d `
  --name backend `
  --network app-network `
  my-backend
```

The backend can connect to the database using its container name:

```text
mongodb://database:27017/my_database
```

Here, `database` is the container's name.

### Why is this useful?

It helps separate services and avoid publishing internal services unnecessarily.

For more complex applications, Docker Compose can create and manage separate networks for different services.

**Remember:** Keep internal services internal whenever possible.

---

## 8. Avoid Using Privileged Containers

Docker supports a special option:

```powershell
docker run --privileged my-app
```

What does `--privileged` do?

It gives a container greatly expanded access to host system capabilities and devices.

This can weaken the isolation between the container and the host.

### Why is this dangerous?

A container should normally have only the permissions it needs.

Giving it excessive privileges increases the possible damage if the container is compromised.

### Better approach

Avoid:

```powershell
docker run --privileged my-app
```

Use normal container permissions:

```powershell
docker run my-app
```

If your application needs a particular permission, grant only that permission where possible.

For example, Docker supports adding specific Linux capabilities:

```powershell
docker run --cap-drop=ALL --cap-add=NET_BIND_SERVICE my-app
```

This drops all optional Linux capabilities and adds back the capability to bind to privileged network ports.

The exact permissions required depend on your application.

**Remember:** Never use `--privileged` just to make an application work without understanding why it needs extra permissions.

---

## 9. Understand Docker Security Options

Docker provides several options that can help improve container security.

### A. Read-only filesystem

By default, a container may be able to modify its own filesystem.

You can make the container's root filesystem read-only:

```powershell
docker run --read-only my-app
```

This prevents the application from modifying files in the container's root filesystem.

Some applications still need temporary storage.

You can provide a writable temporary directory:

```powershell
docker run --read-only --tmpfs /tmp my-app
```

Here:

- `--read-only` makes the root filesystem read-only.
- `--tmpfs /tmp` provides temporary writable storage at `/tmp`.

### B. Drop unnecessary capabilities

Linux capabilities divide powerful system permissions into smaller permissions.

You can remove unnecessary capabilities:

```powershell
docker run --cap-drop=ALL my-app
```

This removes optional capabilities from the container.

Only add back the capabilities that your application genuinely needs.

### C. Set memory limits

A container that uses too much memory can affect other applications.

You can limit its memory:

```powershell
docker run -d --memory=512m my-app
```

This sets a memory limit of 512 MB.

### D. Set CPU limits

You can also limit CPU usage:

```powershell
docker run -d --cpus=1.5 my-app
```

This limits the container to approximately 1.5 CPUs worth of processing time.

These resource limits are mainly for resource control and availability. They do not replace proper security permissions.

---

## 10. Understand Rootless Docker

Normally, the Docker daemon runs with root-level privileges on Linux.

The Docker daemon is the background service responsible for building and running containers.

Rootless Docker allows the daemon and containers to run without requiring root privileges for the Docker daemon itself.

### Why is rootless mode useful?

It reduces the risk associated with running the Docker daemon with full root privileges.

However, rootless mode has some limitations, and not every application or networking configuration works in exactly the same way.

**Remember:** Rootless Docker is an additional security option, not a replacement for secure application configuration.

---

## 11. Scan Docker Images for Vulnerabilities

### What is a vulnerability?

A vulnerability is a weakness in software that an attacker may be able to exploit.

For example:

- An outdated Node.js package.
- An old operating system library.
- A vulnerable dependency.
- A security bug in an application.

We can scan images to find known vulnerabilities.

### Example: Docker Scout

Docker Scout is a tool for analyzing Docker images and identifying known security vulnerabilities.

Example:

```powershell
docker scout quickview my-app
```

To see vulnerability details:

```powershell
docker scout cves my-app
```

These commands require Docker Scout to be available and configured for your environment.

### Why scan images?

Scanning helps you:

1. Find vulnerable packages.
2. Understand which components may be affected.
3. Decide which packages need updating.
4. Check whether an updated image has fewer known vulnerabilities.

Important: A clean scan does not guarantee that an image is completely secure. Scanners can only identify issues they know about and are able to detect.

---

## 12. Protect the Docker Socket

On many Linux systems, Docker uses a Unix socket:

```text
/var/run/docker.sock
```

This socket allows applications and tools to communicate with the Docker daemon.

Access to the Docker socket is extremely powerful.

For example, someone who can control the Docker daemon may be able to create containers with extensive access to the host.

### Dangerous example

```powershell
docker run -v /var/run/docker.sock:/var/run/docker.sock my-app
```

This mounts the Docker socket inside the container.

If the application inside the container is compromised, an attacker may be able to use that socket to control Docker.

### Better approach

- Do not mount the Docker socket unless absolutely necessary.
- Give socket access only to trusted tools.
- Do not expose the Docker daemon's remote API publicly without proper security.
- Restrict access to users who genuinely need Docker administration.

**Remember:** Access to the Docker socket can mean access to powerful Docker operations. Treat it like an administrator credential.

---

## 13. Use Health Checks and Restart Policies Correctly

A health check helps Docker determine whether an application is responding as expected.

Example Dockerfile:

```dockerfile
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD node -e "fetch('http://localhost:3000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
```

This example assumes your Node.js application has a `/health` endpoint.

A health check can report whether the application is healthy or unhealthy.

You can inspect the status using:

```powershell
docker ps
```

For more details:

```powershell
docker inspect my-container
```

### Important difference

A health check does not automatically repair a broken application.

A restart policy is a separate feature.

Example:

```powershell
docker run -d --restart unless-stopped my-app
```

This tells Docker to restart the container after it exits, except when it has been explicitly stopped by the user.

**Remember:**

- Health check = Checks application health.
- Restart policy = Controls whether Docker restarts a stopped container.

Neither replaces proper monitoring and error handling.

---

## 14. Docker Compose Security Example

Let's understand how to apply some security practices using Docker Compose.

Example `compose.yaml`:

```yaml
services:
  backend:
    build: ./backend
    ports:
      - "127.0.0.1:3000:3000"
    env_file:
      - .env
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
    networks:
      - app-network

  database:
    image: mongo:8
    volumes:
      - database-data:/data/db
    networks:
      - app-network

volumes:
  database-data:

networks:
  app-network:
```

Let's understand the important settings:

| Setting | Meaning |
|---|---|
| `env_file` | Loads environment variables from a file |
| `read_only` | Makes the container's root filesystem read-only |
| `tmpfs` | Provides temporary writable storage |
| `cap_drop` | Removes optional Linux capabilities |
| `security_opt` | Applies additional security options |
| `restart` | Defines the restart policy |
| `networks` | Controls which Docker network the service joins |
| `volumes` | Keeps database data persistent |

### What does `no-new-privileges:true` mean?

It prevents processes inside the container from gaining additional privileges through mechanisms such as setuid or setgid executables.

### Important notes

This is an educational example, not a configuration that works for every application without changes.

- The backend must not require additional Linux capabilities.
- If the backend needs to write files, provide specific writable locations.
- The database image may require additional configuration for authentication and production use.
- The database port is not published to the host, so only services on its Docker network can reach it.
- The `.env` file must be kept out of Git.
- For production, use proper secret management and configure authentication, backups, and network access.

---

## 15. Common Docker Security Mistakes

| Mistake | Better approach |
|---|---|
| Running everything as root | Use a non-root user |
| Putting passwords in Dockerfiles | Use secure secret management |
| Publishing every port | Publish only required ports |
| Using unknown images | Prefer trusted publishers |
| Using outdated images | Update and rebuild images |
| Using `--privileged` unnecessarily | Grant only required permissions |
| Mounting the Docker socket everywhere | Restrict socket access |
| Uploading `.env` to GitHub | Add `.env` to `.gitignore` |
| Ignoring vulnerability scans | Scan and update dependencies |
| Giving containers unlimited resources | Set appropriate resource limits |

---

## 16. Docker Security Best Practices

Before deploying an application, follow this checklist:

- [ ] Use trusted base images.
- [ ] Use specific image versions.
- [ ] Run applications as non-root users.
- [ ] Never hardcode passwords or API keys in Dockerfiles.
- [ ] Keep `.env` files out of GitHub.
- [ ] Use proper secret management for production.
- [ ] Publish only required ports.
- [ ] Use Docker networks to separate services.
- [ ] Avoid `--privileged` unless absolutely necessary.
- [ ] Drop unnecessary Linux capabilities.
- [ ] Use read-only filesystems where practical.
- [ ] Keep Docker images and dependencies updated.
- [ ] Scan images for known vulnerabilities.
- [ ] Protect access to the Docker socket.
- [ ] Set appropriate memory and CPU limits.
- [ ] Configure health checks and monitoring.

---

## 17. Quick Revision

| Concept | Simple meaning |
|---|---|
| Root user | Administrator account with high permissions |
| Non-root user | Normal user with fewer permissions |
| Secret | Private information such as a password or API key |
| Vulnerability | A weakness that may be exploited |
| Docker Scout | Tool for analyzing images and vulnerabilities |
| Docker network | Allows containers to communicate |
| Read-only filesystem | Prevents changes to the container's root filesystem |
| Linux capabilities | Individual pieces of system permissions |
| Rootless Docker | Runs Docker without requiring a root-level daemon |
| Docker socket | Interface for communicating with the Docker daemon |
| Health check | Checks whether an application is healthy |

---

## 18. Important Commands

| Command | Purpose |
|---|---|
| `docker pull node:22-alpine` | Download an updated image |
| `docker build --pull -t my-app .` | Build using an updated base image |
| `docker exec -it my-container whoami` | Check the current container user |
| `docker network create app-network` | Create a Docker network |
| `docker network ls` | List Docker networks |
| `docker ps` | List running containers |
| `docker inspect my-container` | Inspect container configuration |
| `docker scout quickview my-app` | Get an image security overview |
| `docker scout cves my-app` | View known vulnerabilities |
| `docker run --read-only my-app` | Run with a read-only root filesystem |
| `docker run --cap-drop=ALL my-app` | Drop optional Linux capabilities |

---

## 19. Practice Questions

Try answering these questions yourself.

### Beginner Level

1. What is Docker security?
2. What is the root user in Linux?
3. Why should we avoid running applications as root?
4. What are secrets?
5. Why should we never store passwords directly inside a Dockerfile?
6. What is the purpose of `.gitignore`?
7. What is a Docker network?
8. What is a vulnerability?

### Intermediate Level

9. What is the difference between `EXPOSE` and `-p`?
10. Why should we avoid using `--privileged`?
11. What is a read-only filesystem?
12. What does `--cap-drop=ALL` do?
13. What is Rootless Docker?
14. What is Docker Scout?
15. Why is mounting the Docker socket inside a container risky?
16. What is the difference between a health check and a restart policy?

### Practical Tasks

1. Create a Dockerfile that runs a Node.js application as a non-root user.
2. Create a `.env` file containing a sample environment variable.
3. Add `.env` to `.gitignore`.
4. Run a container using `--read-only`.
5. Create a Docker network and connect two containers to it.
6. Run a container with `--memory=512m`.
7. Inspect a container using `docker inspect`.
8. Scan an image using Docker Scout if it is available in your environment.

---

## 20. Interview Questions with Answers

**Q1. Why should Docker containers not run as root?**

**Answer:** Running containers as root gives the application unnecessary permissions. If the application is compromised, an attacker may have more opportunities to cause damage. Running as a non-root user reduces this risk.

**Q2. What is the purpose of Docker security?**

**Answer:** Docker security protects containers, images, applications, data, and the host system from unauthorized access and attacks.

**Q3. What is a Docker vulnerability scan?**

**Answer:** It checks an image for known security weaknesses in its operating system packages and application dependencies.

**Q4. What is the difference between an image and a container from a security perspective?**

**Answer:** An image is the template used to create containers. A container is the running instance of that image. We should secure both by using trusted images and configuring containers with appropriate permissions.

**Q5. Why should we avoid exposing unnecessary ports?**

**Answer:** Every published port can create another entry point to our application. Publishing only required ports reduces unnecessary access.

**Q6. What is Rootless Docker?**

**Answer:** Rootless Docker allows the Docker daemon and containers to run without requiring root privileges for the daemon itself.

**Q7. Why should we not store secrets in Dockerfiles?**

**Answer:** Secret values may become visible through image configuration, build metadata, or other inspection methods. We should use secure secret-management methods instead.

**Q8. What is the purpose of Docker Scout?**

**Answer:** Docker Scout analyzes Docker images and helps identify known vulnerabilities in their components.

**Q9. What does `--read-only` do?**

**Answer:** It makes the container's root filesystem read-only, preventing the application from modifying files there.

**Q10. Why is the Docker socket sensitive?**

**Answer:** It provides access to the Docker daemon. Someone who controls it may be able to perform powerful Docker operations and potentially access the host system.

---

## 21. Chapter Summary

In this chapter, we learned:

1. What Docker security means.
2. Why running containers as root can be dangerous.
3. How to protect passwords and API keys.
4. Why we should use trusted Docker images.
5. How to keep images updated.
6. How to publish only required ports.
7. How Docker networks help separate services.
8. Why `--privileged` should be avoided.
9. How read-only filesystems and Linux capabilities work.
10. What Rootless Docker is.
11. How to scan images for vulnerabilities.
12. Why the Docker socket needs protection.
13. How to use security settings in Docker Compose.

**Final takeaway:**

A secure Docker setup follows one important principle:

**Give every container only the access and permissions it actually needs.**

This is called the principle of least privilege.

In simple words: Don't give more permission than necessary.

---

## Next Chapter

**Chapter 12 — Docker Networking**

We'll learn how containers communicate with each other, how Docker networks work, and how to connect frontend, backend, and database services.