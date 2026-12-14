# 10. Dockerfile Advanced Concepts and Best Practices

## 1. What Is an Advanced Dockerfile?

A Dockerfile contains instructions that Docker uses to build an image.

We already know some basic instructions:

- `FROM`
- `WORKDIR`
- `COPY`
- `RUN`
- `EXPOSE`
- `CMD`

Now we will learn additional instructions and techniques that help us create better Docker images.

**In simple words:**

An advanced Dockerfile is a well-organized Dockerfile that helps us build images that are smaller, faster, safer, and easier to maintain.

## 2. Understanding Docker Image Layers

Before learning advanced Dockerfile instructions, we need to understand image layers.

Every time Docker executes certain Dockerfile instructions, it creates an image layer or build result that can be reused through caching.

For example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

CMD ["npm", "start"]
```

Let's understand what happens.

1. Docker gets the Node.js base image.
2. Docker sets the working directory.
3. Docker copies package files.
4. Docker installs dependencies.
5. Docker copies the remaining application files.
6. Docker defines the startup command.

Each instruction contributes to the image's build process.

### Why are layers useful?

Imagine you change only `server.js`.

Your `package.json` has not changed.

Docker can reuse the previously built dependency-installation layer instead of installing all dependencies again.

This saves time.

### Important concept: Build Cache

Docker uses previously generated build results when the relevant instructions and their dependencies have not changed.

This is called build caching.

**Remember:**

Layers help organize images, and build caching helps make repeated builds faster.

## 3. Understanding .dockerignore

This is one of the most important concepts.

Imagine your Node.js project contains:

```text
my-project/
│
├── node_modules/
├── .git/
├── .env
├── logs/
├── src/
├── package.json
├── package-lock.json
└── Dockerfile
```

When you run:

```powershell
docker build -t my-app .
```

The current directory is used as the build context.

Docker makes the build-context files available to the builder.

But do we really need to send `node_modules`, `.git`, logs, and local environment files?

Usually, no.

We can use `.dockerignore`.

### What is .dockerignore?

`.dockerignore` is a file that tells Docker which files and folders to exclude from the build context.

Create:

```text
.dockerignore
```

Example:

```dockerignore
node_modules
.git
.env
.env.*
logs
*.log
coverage
dist
```

Now Docker excludes these matching files from the build context.

### Why do we need it?

1. Reduces unnecessary build-context data.
2. Helps prevent local files from accidentally entering the build.
3. Improves build efficiency.
4. Helps avoid copying unnecessary files into images.

**Important:** `.dockerignore` is not a complete security system. Build secrets must be handled separately, and sensitive files must never be copied into images.

## 4. Understanding ARG and ENV

Both `ARG` and `ENV` are used to work with variables in Docker.

However, they have different purposes.

### 4.1 What is ARG?

`ARG` defines a build-time variable.

It is mainly used while building a Docker image.

Example:

```dockerfile
FROM node:22-alpine

ARG APP_VERSION=1.0

WORKDIR /app

COPY . .

RUN echo "Building version $APP_VERSION"
```

Build the image:

```powershell
docker build --build-arg APP_VERSION=2.0 -t my-app .
```

Here, Docker uses `2.0` instead of the default `1.0`.

### 4.2 What is ENV?

`ENV` defines an environment variable that is available in the resulting image and container.

Example:

```dockerfile
FROM node:22-alpine

ENV NODE_ENV=production

WORKDIR /app

COPY . .

CMD ["node", "server.js"]
```

Your Node.js application can access it:

```javascript
console.log(process.env.NODE_ENV);
```

Output:

```text
production
```

### 4.3 Difference between ARG and ENV

| ARG | ENV |
|---|---|
| Used mainly during image building | Available in the resulting container |
| Defined using `ARG` | Defined using `ENV` |
| Can be overridden using `--build-arg` | Can be overridden when creating a container |
| Not automatically available at runtime | Available at runtime |

Example:

```dockerfile
FROM node:22-alpine

ARG APP_VERSION=1.0

ENV NODE_ENV=production

WORKDIR /app

COPY . .

CMD ["node", "server.js"]
```

**Important:** Neither ARG nor ENV should be used to store secrets. Build arguments and image environment variables can be exposed through image metadata or inspection.

## 5. Understanding Multi-Stage Builds

This is one of the most important advanced Docker concepts.

Let's understand with a simple example.

Imagine you are building a React application.

To build your React application, you need:
- Node.js.
- npm.
- Development dependencies.
- Source code.
- Build tools.

But after building the application, you only need the generated static files to serve the website.

Do you need Node.js and all development dependencies in the final image?

No!

This is where multi-stage builds help.

### What is a Multi-Stage Build?

A multi-stage build allows us to use multiple `FROM` instructions in one Dockerfile.

Each stage can perform a different task.

For example:

- Stage 1: Build the application.
- Stage 2: Copy the generated files into a smaller production image.

### Without Multi-Stage Build

```text
Node.js Image
     |
     v
Install Dependencies
     |
     v
Build Application
     |
     v
Run Application
```

The final image may contain unnecessary build tools and dependencies.

### With Multi-Stage Build

```text
        Stage 1
      Node.js Image
           |
           v
    Install Dependencies
           |
           v
     Build Application
           |
           |
      Generated Files
           |
           v
        Stage 2
       Nginx Image
           |
           v
      Copy Build Files
           |
           v
      Final Image
```

The final image only contains what is needed to serve the application.

### Practical Example: React Application

Create a Dockerfile:

```dockerfile
# Stage 1: Build React application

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

CMD ["nginx", "-g", "daemon off;"]
```

Let's understand:

**Stage 1**

```dockerfile
FROM node:22-alpine AS builder
```

Creates a build stage named `builder`.

```dockerfile
RUN npm ci
```

Installs dependencies using the lockfile.

```dockerfile
RUN npm run build
```

Builds the React application.

**Stage 2**

```dockerfile
FROM nginx:alpine
```

Starts a new stage using Nginx.

```dockerfile
COPY --from=builder /app/dist /usr/share/nginx/html
```

Copies the generated build files from the first stage into the final image.

**Important:** The example assumes your build output folder is `dist`. Some React projects use another output directory, such as `build`.

### Benefits of Multi-Stage Builds

1. Smaller final images.
2. Fewer unnecessary dependencies.
3. Better separation between building and running.
4. Reduced attack surface.
5. Cleaner production images.

## 6. Understanding COPY and ADD

Both instructions are used to bring files into a Docker image.

### COPY

Copies files or directories from the build context into the image.

Example:

```dockerfile
COPY package.json /app/
```

Copies `package.json` into `/app/`.

### ADD

Can copy local files and also supports additional features such as extracting local tar archives.

Example:

```dockerfile
ADD archive.tar.gz /app/
```

If the archive is a supported local tar archive, Docker extracts it into `/app/`.

### Difference

| COPY | ADD |
|---|---|
| Copies files and directories | Copies files and directories |
| Simple and predictable | Has additional archive-extraction behavior |
| Recommended for normal file copying | Useful when its extra features are needed |

**Best practice:** Prefer `COPY` unless you specifically need an `ADD` feature.

## 7. Understanding HEALTHCHECK

Imagine your backend container is running.

Docker shows the container as running.

But what if your application has stopped responding?

A running container does not always mean a healthy application.

This is why Docker provides `HEALTHCHECK`.

### What is HEALTHCHECK?

`HEALTHCHECK` defines a command that Docker periodically runs to check whether the application is healthy.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY . .

RUN npm install

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:5000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "server.js"]
```

Here:

- `--interval=30s` = Run the check every 30 seconds.
- `--timeout=5s` = Allow up to 5 seconds for the check.
- `--retries=3` = Mark unhealthy after three consecutive failures.

Your application should provide a health endpoint:

```javascript
app.get("/health", (req, res) => {
    res.status(200).send("OK");
});
```

Check the container:

```powershell
docker ps
```

You may see statuses such as:

```text
Up 2 minutes (healthy)
```

Or:

```text
Up 2 minutes (unhealthy)
```

**Important:** A health check reports health status. It does not automatically repair your application.

## 8. Understanding USER

By default, many containers run processes as the root user.

Root has powerful permissions inside the container.

Running applications as root unnecessarily can increase security risks.

We can use the `USER` instruction to run an application as a non-root user.

Example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

USER node

EXPOSE 5000

CMD ["node", "server.js"]
```

Here:

```dockerfile
USER node
```

Tells Docker to run subsequent instructions and the container's main process using the `node` user, subject to permissions.

### Why is this important?

1. Reduces unnecessary privileges.
2. Improves container security.
3. Follows production security practices.

**Important:** Make sure the application files and required directories are accessible to the selected user.

## 9. Understanding EXPOSE

We learned about `EXPOSE` in earlier chapters.

Let's revise it.

```dockerfile
EXPOSE 5000
```

This documents that the application uses port 5000 inside the container.

But remember:

`EXPOSE` does not publish the port to your computer automatically.

To publish it, use:

```powershell
docker run -p 5000:5000 my-app
```

Difference:

| EXPOSE | -p |
|---|---|
| Documents the container port | Publishes a port |
| Written in Dockerfile | Used when running a container |
| Does not publish the port by itself | Makes the port accessible through the host mapping |

## 10. Understanding ENTRYPOINT and CMD

Both are used to define what happens when a container starts.

### CMD

Defines the default command or arguments for the container.

Example:

```dockerfile
CMD ["node", "server.js"]
```

### ENTRYPOINT

Defines the main executable that the container runs.

Example:

```dockerfile
ENTRYPOINT ["node"]
```

Now you can run:

```powershell
docker run my-app server.js
```

Docker effectively executes:

```text
node server.js
```

### Difference between CMD and ENTRYPOINT

| CMD | ENTRYPOINT |
|---|---|
| Provides a default command or arguments | Defines the main executable |
| Can be replaced by a command supplied to `docker run` | Normally remains the executable |
| Useful for default behavior | Useful for fixed container behavior |

### Using Both Together

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY . .

ENTRYPOINT ["node"]

CMD ["server.js"]
```

Default execution:

```text
node server.js
```

You can override the default arguments:

```powershell
docker run my-app another-file.js
```

This runs:

```text
node another-file.js
```

**Remember:** When both are written in exec form, CMD provides the default arguments to ENTRYPOINT.

## 11. Understanding Docker Image Size Optimization

Smaller images are often easier and faster to transfer and deploy.

Let's understand how to reduce image size.

### Technique 1: Use lightweight base images

Instead of:

```dockerfile
FROM node:22
```

You can often use:

```dockerfile
FROM node:22-alpine
```

Alpine-based images are generally smaller, although compatibility should always be tested.

### Technique 2: Use Multi-Stage Builds

Remove unnecessary build tools and development dependencies from the final image.

### Technique 3: Use .dockerignore

Exclude unnecessary files from the build context.

### Technique 4: Install only production dependencies

For a Node.js application:

```dockerfile
RUN npm ci --omit=dev
```

This installs production dependencies without development dependencies.

Use this when your application does not require development packages at runtime.

### Technique 5: Combine related RUN commands

Instead of:

```dockerfile
RUN apk update

RUN apk add --no-cache curl
```

Prefer:

```dockerfile
RUN apk add --no-cache curl
```

Avoid unnecessary layers and unnecessary package-management operations.

## 12. Understanding Dockerfile Best Practices

Now let's summarize the important practices used by experienced developers.

### Best Practice 1: Use a trusted base image

Example:

```dockerfile
FROM node:22-alpine
```

### Best Practice 2: Use a specific version

Avoid relying on an unpredictable base image version.

Example:

```dockerfile
FROM node:22-alpine
```

For stronger reproducibility, consider pinning an exact image digest.

### Best Practice 3: Use .dockerignore

Exclude unnecessary files.

### Best Practice 4: Copy package files first

Example:

```dockerfile
COPY package*.json ./

RUN npm ci

COPY . .
```

This allows Docker to reuse the dependency installation layer when only application source files change.

### Best Practice 5: Use Multi-Stage Builds

Keep build tools out of the final image when they are not needed at runtime.

### Best Practice 6: Avoid running as root

Use a non-root user when possible.

### Best Practice 7: Never hardcode secrets

Do not write passwords, API keys, or private tokens inside Dockerfiles.

Use appropriate secret-management methods.

### Best Practice 8: Use exec form for CMD

Prefer:

```dockerfile
CMD ["node", "server.js"]
```

Instead of:

```dockerfile
CMD node server.js
```

Exec form provides more predictable signal handling.

## 13. Complete Practical Example: Production-Style Node.js Dockerfile

Now let's combine what we learned.

### Project structure

```text
node-docker-practice/
│
├── Dockerfile
├── .dockerignore
├── package.json
├── package-lock.json
└── server.js
```

### Step 1: Create server.js

```javascript
const express = require("express");

const app = express();

const PORT = process.env.PORT || 5000;

app.get("/", (req, res) => {
    res.send("Docker Advanced Practice!");
});

app.get("/health", (req, res) => {
    res.status(200).send("OK");
});

app.listen(PORT, "0.0.0.0", () => {
    console.log(`Server running on port ${PORT}`);
});
```

### Step 2: Create package.json

```json
{
  "name": "docker-advanced-practice",
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

Generate the matching lockfile by running:

```powershell
npm install
```

### Step 3: Create .dockerignore

```dockerignore
node_modules
.git
.env
.env.*
*.log
coverage
```

### Step 4: Create Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./

RUN npm ci --omit=dev

COPY --chown=node:node . .

USER node

EXPOSE 5000

HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:5000/health').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

CMD ["node", "server.js"]
```

### Step 5: Build the image

```powershell
docker build -t node-advanced-app .
```

### Step 6: Run the container

```powershell
docker run -d --name advanced-container -p 5000:5000 node-advanced-app
```

### Step 7: Test the application

Open:

```text
http://localhost:5000
```

Expected response:

```text
Docker Advanced Practice!
```

Test the health endpoint:

```text
http://localhost:5000/health
```

Expected response:

```text
OK
```

### Step 8: Check container health

```powershell
docker ps
```

The container may initially show `health: starting` while the first health check runs.

Wait for the health check to complete.

### Step 9: Inspect the image

```powershell
docker image inspect node-advanced-app
```

### Step 10: Check image size

```powershell
docker images
```

### Step 11: Check logs

```powershell
docker logs advanced-container
```

### Step 12: Clean up

```powershell
docker rm -f advanced-container

docker rmi node-advanced-app
```

## 14. Common Dockerfile Mistakes

| Mistake | Better approach |
|---|---|
| Copying unnecessary files | Use `.dockerignore` |
| Using huge base images unnecessarily | Consider lightweight images |
| Installing all dependencies in production | Use production-only dependencies |
| Running everything as root | Use a non-root user |
| Hardcoding passwords | Use secret-management methods |
| Copying all files before installing dependencies | Copy package files first |
| Using ADD for every file | Prefer COPY for normal file copying |
| Assuming EXPOSE publishes ports | Use `-p` or Compose `ports` |
| Assuming a running container is healthy | Use HEALTHCHECK |
| Using latest everywhere | Prefer controlled image versions |

## 15. Quick Revision

| Concept | Meaning |
|---|---|
| Image Layers | Build results that make up an image |
| Build Cache | Reuses previous build results |
| .dockerignore | Excludes files from the build context |
| ARG | Build-time variable |
| ENV | Environment variable available at runtime |
| Multi-Stage Build | Uses multiple build stages |
| COPY | Copies files into an image |
| ADD | Copies files and supports additional features |
| HEALTHCHECK | Checks container health |
| USER | Sets the user for subsequent instructions and the main process |
| EXPOSE | Documents a container port |
| ENTRYPOINT | Defines the main executable |
| CMD | Defines default command or arguments |
| Image Optimization | Reduces unnecessary image size |

## 16. Important Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Selects a base image |
| `WORKDIR` | Sets the working directory |
| `COPY` | Copies files |
| `ADD` | Copies files with additional features |
| `RUN` | Executes commands during build |
| `CMD` | Defines the default command or arguments |
| `ENTRYPOINT` | Defines the main executable |
| `ENV` | Sets environment variables |
| `ARG` | Defines build-time variables |
| `EXPOSE` | Documents container ports |
| `USER` | Sets the user |
| `VOLUME` | Declares a mount point |
| `HEALTHCHECK` | Checks application health |
| `LABEL` | Adds image metadata |

## 17. Practice Questions

Try answering these questions yourself.

1. What is a Docker image layer?
2. What is Docker build cache?
3. What is the purpose of `.dockerignore`?
4. What is the difference between ARG and ENV?
5. What is a multi-stage build?
6. Why do we use multi-stage builds?
7. What is the difference between COPY and ADD?
8. What is HEALTHCHECK?
9. Does HEALTHCHECK automatically restart an unhealthy application?
10. Why should we avoid running containers as root?
11. What is the difference between CMD and ENTRYPOINT?
12. What is the purpose of EXPOSE?
13. Does EXPOSE publish a port automatically?
14. How can we reduce Docker image size?
15. Why should we copy package.json before copying the entire application?
16. Why should we avoid storing passwords inside Dockerfiles?

## 18. Interview Questions With Answers

**Q1. What is Docker build cache?**

Answer: Docker build cache allows Docker to reuse previously generated build results when the relevant instructions and inputs have not changed.

**Q2. What is .dockerignore?**

Answer: It is a file that specifies which files and directories should be excluded from the Docker build context.

**Q3. What is the difference between ARG and ENV?**

Answer: ARG is mainly used during image building, while ENV sets environment variables available in the resulting container.

**Q4. What is a multi-stage build?**

Answer: It is a Dockerfile technique that uses multiple FROM instructions to separate build operations from the final runtime image.

**Q5. Why do we use multi-stage builds?**

Answer: They help reduce final image size by keeping unnecessary build tools and dependencies out of the final image.

**Q6. What is HEALTHCHECK?**

Answer: HEALTHCHECK is a Dockerfile instruction used to periodically check whether a container's application is healthy.

**Q7. What is the difference between COPY and ADD?**

Answer: COPY copies files and directories. ADD supports additional features, including extracting supported local tar archives.

**Q8. Why should we use a non-root user?**

Answer: Running applications without unnecessary root privileges reduces security risks.

**Q9. What is the difference between CMD and ENTRYPOINT?**

Answer: ENTRYPOINT defines the main executable, while CMD provides a default command or arguments.

**Q10. How can we reduce Docker image size?**

Answer: Use lightweight base images, multi-stage builds, production-only dependencies, and `.dockerignore`.

**Q11. Does EXPOSE publish a container port?**

Answer: No. EXPOSE documents the port. Port publishing requires options such as `-p` or Compose `ports`.

**Q12. Why do we copy package.json before copying source code?**

Answer: This helps Docker reuse the dependency installation build cache when application source files change but dependency files remain unchanged.

---

## 19. Practical Assignment

Create a Node.js application and write an optimized Dockerfile.

### Your requirements

- Use a lightweight Node.js base image.
- Create a `.dockerignore` file.
- Use `WORKDIR`.
- Use `ENV`.
- Copy package files before source files.
- Install production dependencies.
- Run the application as a non-root user.
- Add a health check.
- Use CMD in exec form.

### Expected structure

```text
advanced-docker-practice/
│
├── Dockerfile
├── .dockerignore
├── package.json
├── package-lock.json
└── server.js
```

### Your goals

1. Build the image.
2. Run the container.
3. Open the application in your browser.
4. Test the health endpoint.
5. Check container health.
6. Inspect image details.
7. Check image size.
8. View container logs.
9. Remove the container and image.

Useful commands:

```powershell
docker build -t advanced-app .

docker run -d --name advanced-app-container -p 5000:5000 advanced-app

docker ps

docker logs advanced-app-container

docker image inspect advanced-app

docker images

docker rm -f advanced-app-container

docker rmi advanced-app
```

---

## Final Understanding

After completing this chapter, you should understand:

- Docker image layers and build cache.
- `.dockerignore`.
- ARG and ENV.
- Multi-stage builds.
- COPY and ADD.
- HEALTHCHECK.
- USER.
- ENTRYPOINT and CMD.
- Docker image optimization.
- Dockerfile security and best practices.

**Next Chapter: 11 — Docker Security**

We will learn how to secure Docker containers, protect sensitive information, understand container permissions, scan images for vulnerabilities, and follow Docker security best practices.