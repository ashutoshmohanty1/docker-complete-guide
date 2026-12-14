# Chapter 14: Docker Best Practices

## 1. Introduction

Until now, we have learned how Docker works and how to use it in projects.

But there is one important question:

**Are we using Docker correctly?**

Just because an application runs inside Docker does not mean it is built properly.

For example:

- An image may be unnecessarily large.
- Passwords may be exposed.
- Containers may run with unnecessary permissions.
- Database data may not be backed up.
- Applications may become difficult to maintain.
- Containers may consume too many resources.

Docker best practices are recommended methods that help us build applications that are:

1. Secure.
2. Fast.
3. Lightweight.
4. Easy to maintain.
5. Reliable.
6. Scalable.

Let's understand these practices one by one.

---

## 2. Use Official and Trusted Base Images

When creating a Dockerfile, we usually start with a base image.

Example:

```dockerfile
FROM node:22-alpine
```

Here:

- `node` is the image.
- `22` is the major Node.js version.
- `alpine` is a lightweight Linux-based image variant.

### Why should we use trusted images?

Docker images contain software and dependencies.

If we use an unknown image, it may contain:

- Malicious software.
- Unnecessary applications.
- Outdated dependencies.
- Security vulnerabilities.

### Recommended approach

Use official images when available.

Examples:

```dockerfile
FROM node:22-alpine
```

```dockerfile
FROM python:3.13-slim
```

```dockerfile
FROM nginx:alpine
```

### Important

Official images are not automatically free from vulnerabilities.

Always check image updates, security advisories, and vulnerabilities.

**Remember:** Use trusted and maintained base images.

---

## 3. Use Specific Image Tags

Consider this Dockerfile:

```dockerfile
FROM node:latest
```

What does `latest` mean?

It refers to the image tagged as latest by the image publisher.

It does not guarantee that you will always get the same image.

The latest image may change over time.

For example:

Today:

```dockerfile
FROM node:latest
```

Tomorrow:

```dockerfile
FROM node:latest
```

The actual image version may be different.

### Better approach

Use a specific version:

```dockerfile
FROM node:22-alpine
```

For stricter reproducibility, pin an image digest:

```dockerfile
FROM node:22-alpine@sha256:YOUR_VERIFIED_DIGEST
```

Replace the example digest with a real, verified digest.

### Why is this useful?

1. More predictable builds.
2. Better version control.
3. Easier debugging.
4. More consistent environments.

**Remember:** Avoid depending blindly on the `latest` tag.

---

## 4. Keep Docker Images Small

A Docker image contains the application, dependencies, and required files.

Large images can:

- Take longer to download.
- Consume more storage.
- Take longer to build and deploy.
- Increase the amount of software that needs security maintenance.

### Example of a basic Dockerfile

```dockerfile
FROM node:22

WORKDIR /app

COPY . .

RUN npm install

CMD ["npm", "start"]
```

This may work, but it can include unnecessary files and a larger base image.

### Improved Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

CMD ["npm", "start"]
```

### Why is this better?

**1. Alpine image**

Uses a smaller base image in many cases.

However, Alpine uses musl libc, so some Node.js dependencies may require additional work or may be incompatible. Choose a slim image when compatibility is more important.

**2. COPY package files first**

Allows Docker to cache dependency installation when application source code changes but dependency files remain unchanged.

**3. npm ci**

Installs dependencies from the lockfile and provides more predictable builds.

**4. --omit=dev**

Skips development dependencies in the production installation.

**Remember:** Smaller images can improve build, transfer, and deployment efficiency.

---

## 5. Use .dockerignore

When building an image, Docker sends the build context to the builder.

We do not always need every project file.

For example:

- node_modules
- .git
- .env
- temporary files
- local logs

We can exclude unnecessary files using `.dockerignore`.

### Example project

```text
my-project/
│
├── node_modules/
├── .git/
├── .env
├── package.json
├── package-lock.json
├── server.js
├── Dockerfile
└── .dockerignore
```

### Create .dockerignore

```text
node_modules
.git
.env
npm-debug.log
*.log
```

### Why is this important?

1. Reduces build context size.
2. Speeds up builds.
3. Prevents unnecessary files from entering the build context.
4. Helps avoid accidentally copying sensitive files.

**Important:** `.dockerignore` is not a complete secrets-management solution. Do not pass secrets through build arguments or copy them into images.

**Remember:** Exclude files that are not required for building the application.

---

## 6. Use Multi-Stage Builds

Multi-stage builds allow us to use multiple stages inside a Dockerfile.

This is useful when building applications that need development tools but do not need those tools at runtime.

For example, a frontend application may need Node.js to build its files, but it only needs Nginx to serve the final output.

### Without multi-stage builds

```text
Node.js Image
    |
    v
Build Application
    |
    v
Run Application
```

The final image may contain unnecessary build tools.

### With multi-stage builds

```text
       Build Stage
       Node.js
          |
          v
    Build Application
          |
          v
     Static Files
          |
          v
      Final Stage
        Nginx
          |
          v
    Serve Application
```

### Example Dockerfile

```dockerfile
# Stage 1: Build application

FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build


# Stage 2: Serve application

FROM nginx:alpine

COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80
```

### Explanation

**FROM node:22-alpine AS builder**

Creates the build stage.

**RUN npm ci**

Installs dependencies.

**RUN npm run build**

Builds the frontend application.

**FROM nginx:alpine**

Starts a new final stage using Nginx.

**COPY --from=builder**

Copies only the required build output from the builder stage.

### Benefits

- Smaller final images.
- Fewer unnecessary tools.
- Better separation of build and runtime environments.
- Easier deployment.

**Remember:** Multi-stage builds help keep development tools out of the final production image.

---

## 7. Run Containers as a Non-Root User

By default, many containers run as the root user unless the image or configuration specifies otherwise.

Root has extensive permissions inside its environment.

Running applications as root unnecessarily increases security risk.

### Basic example

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY . .

USER node

CMD ["npm", "start"]
```

The official Node.js image provides a `node` user.

We use:

```dockerfile
USER node
```

This tells Docker to run subsequent instructions and the default container process as that user.

### Why is this useful?

If an application is compromised, running as a non-root user can limit the damage.

### Important

Make sure the non-root user has permission to access the required application files and directories.

**Remember:** Do not run applications as root unless there is a genuine requirement.

---

## 8. Never Store Passwords and Secrets in Dockerfiles

Imagine you write:

```dockerfile
ENV DB_PASSWORD=mysecretpassword
```

This is a bad practice.

Why?

Because secrets stored in image instructions or environment configuration can become visible through image metadata, container inspection, or other access.

### Better approach: Environment variables

For local development, use a `.env` file.

Example:

```env
DB_USER=admin
DB_PASSWORD=change-this-password
```

Compose example:

```yaml
services:
  backend:
    image: my-backend
    env_file:
      - .env
```

Make sure `.env` is included in `.gitignore`.

### Better approach for production

Use a proper secrets-management system or Docker secrets where supported.

For example, in Docker Swarm:

```yaml
services:
  backend:
    image: my-backend
    secrets:
      - db_password

secrets:
  db_password:
    external: true
```

The secret must already exist in the Swarm environment.

### Important

Environment variables are convenient, but they are not a secure secret vault. Processes and users with sufficient permissions may be able to read them.

**Remember:** Never hardcode passwords, API keys, or database credentials in Dockerfiles or source code.

---

## 9. Use Health Checks

Sometimes a container is running, but the application inside it is not working correctly.

For example:

- The database process has started but is not ready.
- The backend is running but cannot respond to requests.
- An application has become unhealthy.

Docker health checks help determine whether a container's application is healthy.

### Example

```dockerfile
FROM nginx:alpine

HEALTHCHECK --interval=30s \
            --timeout=5s \
            --retries=3 \
            CMD wget -q -O /dev/null http://127.0.0.1/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
```

### Understanding the options

| Option | Meaning |
|---|---|
| `--interval=30s` | Run the check every 30 seconds |
| `--timeout=5s` | Allow 5 seconds for the check |
| `--retries=3` | Mark unhealthy after 3 consecutive failures |

The command checks whether Nginx responds successfully.

### Check container health

```bash
docker ps
```

You may see:

```text
STATUS: Up 2 minutes (healthy)
```

Or:

```text
STATUS: Up 2 minutes (unhealthy)
```

**Remember:** A running container is not necessarily a healthy container.

---

## 10. Set Resource Limits

Containers can consume CPU and memory.

Without appropriate resource management, one container may consume too many resources and affect other applications.

### Example

```bash
docker run -d \
  --name my-app \
  --memory=512m \
  --cpus=1.0 \
  nginx:alpine
```

### Explanation

**--memory=512m**

Limits the container's memory to approximately 512 MB.

**--cpus=1.0**

Limits the container to approximately one CPU core's worth of processing time.

### Why are resource limits useful?

1. Prevent excessive resource consumption.
2. Improve resource management.
3. Protect other applications.
4. Help maintain predictable performance.

### Docker Compose example

```yaml
services:
  backend:
    image: my-backend
    mem_limit: 512m
    cpus: 1.0
```

Resource-limit support and enforcement can depend on the Docker runtime and deployment environment.

**Remember:** Monitor application resource usage and configure reasonable limits.

---

## 11. Use Volumes for Persistent Data

Containers are designed to be replaceable.

If we remove a container, files stored only in its writable layer may be lost.

For important data, use Docker volumes.

### Example

```bash
docker volume create app-data
```

Run a container with the volume:

```bash
docker run -d \
  --name my-database \
  -v app-data:/data \
  nginx:alpine
```

This is only a demonstration of mounting a volume; a real database must mount its volume at the database's actual data directory.

### Benefits

- Data can survive container replacement.
- Data can be shared between appropriate containers.
- Storage is managed separately from container lifecycle.

### Important

Back up important volumes. A volume is persistent storage, not automatically a backup.

**Remember:** Use volumes for database files and other important persistent data.

---

## 12. Use Read-Only Filesystems Where Possible

A container normally has a writable filesystem layer.

But some applications do not need to modify their application files at runtime.

We can make the container filesystem read-only.

### Example

```bash
docker run -d \
  --name nginx-app \
  --read-only \
  nginx:alpine
```

Some applications need temporary writable directories.

For Nginx, we may need additional writable temporary paths.

Example:

```bash
docker run -d \
  --name nginx-app \
  --read-only \
  --tmpfs /var/cache/nginx \
  --tmpfs /var/run \
  nginx:alpine
```

### Benefits

- Reduces opportunities for unwanted file changes.
- Improves container security.
- Helps protect application files.

**Remember:** Use read-only filesystems when the application supports them.

---

## 13. Use Docker Compose for Multi-Container Applications

When an application contains multiple services, Docker Compose makes management easier.

Example:

```yaml
services:

  frontend:
    image: nginx:alpine
    ports:
      - "8080:80"

  backend:
    image: my-backend
    environment:
      PORT: 5000

  database:
    image: mongo:8
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
```

### Why is Compose useful?

- Defines services in one file.
- Manages application networks.
- Manages volumes.
- Simplifies startup and shutdown.
- Makes project configuration easier to maintain.

Start the application:

```bash
docker compose up -d
```

Stop the application:

```bash
docker compose down
```

**Remember:** Use Docker Compose when working with applications containing multiple services.

---

## 14. Use .dockerignore and .gitignore Correctly

These two files look similar, but they have different purposes.

### .dockerignore

Controls which files are excluded from the Docker build context.

Example:

```text
node_modules
.git
.env
*.log
```

### .gitignore

Controls which files Git should ignore.

Example:

```text
node_modules/
.env
dist/
*.log
```

### Difference

| .dockerignore | .gitignore |
|---|---|
| Used during Docker builds | Used by Git |
| Excludes files from build context | Excludes untracked files from Git |
| Helps reduce build context | Helps keep unnecessary files out of repositories |

**Remember:** Both files are useful, but they solve different problems.

---

## 15. Keep Containers Small and Focused

A good Docker application usually follows one main responsibility per container.

For example:

```text
Frontend Container
        |
Backend Container
        |
Database Container
```

Each container handles a separate service.

### Why is this useful?

1. Easier maintenance.
2. Easier debugging.
3. Independent scaling.
4. Better resource management.
5. Easier updates.

Avoid putting the frontend, backend, database, and unrelated services into one large container without a specific reason.

**Remember:** Keep containers focused on their main responsibility.

---

## 16. Scan Images for Security Vulnerabilities

Docker images contain operating system packages and application dependencies.

Some of these packages may have known security vulnerabilities.

Therefore, scanning images is important.

### Example using Docker Scout

```bash
docker scout quickview my-backend:latest
```

You can also use:

```bash
docker scout cves my-backend:latest
```

These commands help identify known vulnerabilities in an image.

### Why is scanning important?

- Identifies vulnerable packages.
- Helps prioritize security updates.
- Improves application security.
- Helps maintain safer deployments.

### Important

A scan cannot guarantee that an image is completely secure.

You should also maintain dependencies, update base images, and follow secure coding practices.

**Remember:** Scan images regularly and fix important vulnerabilities.

---

## 17. Use Proper Logging

Logs help us understand what is happening inside an application.

For example, if a backend crashes, logs can help us identify the cause.

### Example Node.js logging

```javascript
console.log("Server started");

console.error("Database connection failed");
```

Docker captures the application's standard output and error streams.

### View logs

```bash
docker logs my-container
```

### Follow logs continuously

```bash
docker logs -f my-container
```

### Docker Compose logs

```bash
docker compose logs backend
```

### Best practices

1. Write useful error messages.
2. Avoid logging passwords or secrets.
3. Include useful timestamps and context.
4. Use structured logging for larger applications.
5. Configure log rotation and retention.

**Remember:** Good logging makes troubleshooting much easier.

---

## 18. Use Proper Naming Conventions

Good naming makes Docker projects easier to understand.

### Example container names

```text
frontend-container
backend-container
database-container
```

### Example image names

```text
my-frontend
my-backend
my-database
```

### Example volume names

```text
frontend-data
backend-data
mongo-data
```

### Example network names

```text
frontend-network
backend-network
```

Good names help developers quickly understand what each resource does.

**Remember:** Use clear, meaningful, and consistent names.

---

## 19. Avoid Unnecessary Ports

Every published port can increase the application's network exposure.

For example, consider a database service:

```yaml
database:
  image: mongo:8
  ports:
    - "27017:27017"
```

Do we always need to publish the database port to the host?

No.

If only the backend needs database access, the database can remain accessible through the internal Docker network without publishing its port.

Better:

```yaml
database:
  image: mongo:8
```

The backend can still communicate with it:

```text
mongodb://database:27017/mydb
```

### Why is this useful?

- Reduces unnecessary external access.
- Keeps internal services private.
- Reduces the attack surface.

**Remember:** Publish only the ports that need to be accessed from outside the Docker network.

---

## 20. Complete Example: Improved Node.js Dockerfile

Let's combine several best practices.

### Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev

COPY --chown=node:node . .

USER node

EXPOSE 5000

CMD ["npm", "start"]
```

### .dockerignore

```text
node_modules
.git
.env
*.log
coverage
```

### What did we improve?

| Practice | Benefit |
|---|---|
| Specific Node.js version | More predictable builds |
| Alpine image | Smaller base image in many cases |
| WORKDIR | Organized application files |
| COPY package files first | Better build caching |
| npm ci | Reproducible dependency installation |
| --omit=dev | Excludes development dependencies |
| Non-root user | Reduces unnecessary privileges |
| .dockerignore | Reduces build context |
| JSON CMD | Uses exec-form startup |

This is a better starting point for a Node.js production image, although real applications may require additional health checks, security controls, and runtime configuration.

---

## 21. Quick Revision

| Best Practice | Simple Meaning |
|---|---|
| Trusted images | Use reliable base images |
| Specific tags | Avoid unpredictable image versions |
| Small images | Reduce image size |
| .dockerignore | Exclude unnecessary build files |
| Multi-stage builds | Separate build and runtime stages |
| Non-root user | Avoid unnecessary root permissions |
| Secret management | Protect passwords and API keys |
| Health checks | Monitor application health |
| Resource limits | Control CPU and memory |
| Volumes | Preserve important data |
| Read-only filesystem | Prevent unnecessary file changes |
| Docker Compose | Manage multiple services |
| Image scanning | Find known vulnerabilities |
| Proper logging | Make debugging easier |
| Network isolation | Restrict unnecessary communication |
| Naming conventions | Keep projects organized |

---

## 22. Practice Questions

Try answering these questions yourself.

### Beginner Level

1. What are Docker best practices?
2. Why should we use official Docker images?
3. Why should we avoid using the latest tag blindly?
4. What is the purpose of .dockerignore?
5. What is a multi-stage build?
6. Why should containers run as non-root users?
7. Why should we not store passwords in Dockerfiles?
8. What is a Docker health check?
9. What is the purpose of Docker volumes?
10. Why should we use Docker Compose?

### Intermediate Level

11. How do smaller images improve application deployment?
12. What is the difference between .dockerignore and .gitignore?
13. Why are resource limits important?
14. What is a read-only container filesystem?
15. Why should we avoid publishing database ports unnecessarily?
16. What is Docker image scanning?
17. Why is proper logging important?
18. Why should containers have a single main responsibility?
19. What is the purpose of npm ci?
20. Why should we use specific image versions?

### Practical Tasks

1. Create a Node.js Dockerfile using a specific base image.
2. Create a .dockerignore file.
3. Build a smaller Docker image.
4. Run a container using a non-root user.
5. Add a health check.
6. Run a container with memory and CPU limits.
7. Create a Docker volume.
8. Make a container filesystem read-only where supported.
9. Scan an image using Docker Scout.
10. Create a Docker Compose file with separate frontend, backend, and database services.

---

## 23. Interview Questions with Answers

**Q1. What are Docker best practices?**

Answer: Docker best practices are recommended methods for creating secure, efficient, reliable, and maintainable containerized applications.

**Q2. Why should we use specific image tags?**

Answer: Specific image tags help make builds more predictable and reduce unexpected changes caused by moving tags.

**Q3. What is a multi-stage Docker build?**

Answer: A multi-stage build uses multiple stages in one Dockerfile to separate build dependencies from the final runtime image.

**Q4. Why should containers run as non-root users?**

Answer: Running as a non-root user reduces unnecessary privileges and can limit the impact of a security compromise.

**Q5. What is the purpose of .dockerignore?**

Answer: It excludes unnecessary files from the Docker build context.

**Q6. Why should we not store secrets in Dockerfiles?**

Answer: Secrets included in Dockerfiles or image layers may be exposed to people who can access the image or its metadata.

**Q7. What is a Docker health check?**

Answer: A health check periodically tests whether an application inside a container is functioning correctly.

**Q8. What is the purpose of Docker image scanning?**

Answer: It identifies known security vulnerabilities in image packages and dependencies.

**Q9. Why should we use resource limits?**

Answer: Resource limits help prevent containers from consuming excessive CPU and memory.

**Q10. What is the difference between a Docker volume and a container writable layer?**

Answer: A container writable layer belongs to the container's lifecycle, while a named volume is managed separately and can persist across container replacement.

**Q11. Why should we avoid exposing database ports publicly?**

Answer: It reduces unnecessary network exposure and limits direct access to internal database services.

**Q12. What is the benefit of using multi-stage builds?**

Answer: They help reduce the final image size by excluding unnecessary build tools and intermediate files.

**Q13. Why is logging important in Docker?**

Answer: Logs help developers monitor applications, identify errors, and troubleshoot problems.

**Q14. What is the purpose of a read-only filesystem?**

Answer: It prevents unnecessary modifications to the container filesystem and can improve security.

**Q15. What is the difference between Docker and Docker Compose?**

Answer: Docker provides the platform and tools for building and running containers. Docker Compose helps define and manage multiple services together.

---

## 24. Chapter Summary

In this chapter, we learned:

- How to choose trusted base images.
- Why specific image tags matter.
- How to reduce image size.
- How to use .dockerignore.
- How multi-stage builds work.
- Why non-root users improve security.
- How to protect application secrets.
- How to use health checks.
- How to control CPU and memory.
- How to use persistent volumes.
- How to use read-only filesystems.
- How to manage multiple services.
- How to scan images for vulnerabilities.
- How to manage logs.
- How to organize Docker resources.

### Final takeaway

A good Docker application should not only work.

It should also be:

- Secure.
- Lightweight.
- Reliable.
- Easy to maintain.
- Properly configured.

**Remember: Writing a Dockerfile is easy. Writing a secure, efficient, and maintainable Dockerfile is the real skill.**

---

## Next Chapter

# Chapter 15: Docker Interview Questions

In the next chapter, we will revise the complete Docker course through interview questions and answers.

We'll cover beginner, intermediate, and advanced questions, along with practical scenario-based questions.