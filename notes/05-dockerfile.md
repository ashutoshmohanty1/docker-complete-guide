# 05. Dockerfile: How to Create Your Own Docker Image

## 1. What Is a Dockerfile?

A Dockerfile is a simple text file that contains instructions for building a Docker image.

Think of it like a recipe.

For example, when cooking food, you follow steps:
1. Take the ingredients.
2. Prepare them.
3. Cook them.
4. Serve the food.

Docker works in a similar way.

A Dockerfile tells Docker:
1. Which base image to use.
2. Where to keep the application files.
3. Which dependencies to install.
4. Which files to copy.
5. Which command to run when the container starts.

**In simple words:**

A Dockerfile is a set of instructions that tells Docker how to create an image for your application.

## 2. Dockerfile vs Image vs Container

These three terms are connected, but they are not the same.

| Term | Meaning |
|---|---|
| Dockerfile | Instructions for creating an image |
| Docker Image | A ready-made package containing the application and its required environment |
| Docker Container | A running instance created from an image |

### Simple example

Imagine you want to create a Node.js application image.

- Dockerfile = Recipe
- Docker Image = Prepared package
- Docker Container = Running application created from that package

### Workflow

```mermaid
flowchart TD
    A["Dockerfile"] -->|"docker build"| B["Docker Image"]
    B -->|"docker run"| C["Docker Container"]
    C --> D["Running Application"]
```

## 3. Why Do We Need a Dockerfile?

Suppose you create a Node.js project.

To run it manually, you might need to:

1. Install Node.js.
2. Copy your project files.
3. Install dependencies using npm.
4. Configure the environment.
5. Start the application.

If another developer wants to run the same project, they may need to repeat these steps.

This can create problems if their environment is different.

A Dockerfile solves this problem by keeping the setup instructions in one file.

Docker can use those instructions to build an image that can run consistently in different environments.

**Benefits:**
- Easy application setup.
- Consistent environments.
- Less manual installation.
- Easy sharing of application images.
- Useful for development, testing, and deployment.

## 4. How Does a Dockerfile Work?

Docker reads the instructions in a Dockerfile from top to bottom.

It performs the required build steps and creates an image.

For example:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 5000

CMD ["node", "server.js"]
```

Don't worry if you don't understand this code yet. We will understand every instruction one by one.

## 5. Important Dockerfile Instructions

### 5.1 FROM

`FROM` defines the base image for your new image.

A base image is the starting point for building your application image.

Example:

```dockerfile
FROM node:22-alpine
```

Meaning:

- `node` = An image that provides Node.js.
- `22` = Node.js major version.
- `alpine` = A lightweight Linux-based image variant.

Why do we need it?

Because our Node.js application needs Node.js installed to run.

Without a suitable base image, we would need to install the required runtime ourselves.

Other examples:

```dockerfile
FROM python:3.12-slim
```

```dockerfile
FROM nginx:alpine
```

### 5.2 WORKDIR

`WORKDIR` sets the working directory inside the image.

Example:

```dockerfile
WORKDIR /app
```

Meaning:

Docker will use `/app` as the working directory for the following instructions.

If the directory does not exist, Docker creates it.

Think of it like opening a project folder before working on your files.

### 5.3 COPY

`COPY` copies files and folders from your computer into the image.

Example:

```dockerfile
COPY . .
```

Meaning:

- First `.` = Current build context directory on your computer.
- Second `.` = Current working directory inside the image.

If your working directory is `/app`, this copies the project files into `/app`.

Another example:

```dockerfile
COPY package.json ./
```

This copies only `package.json` into the working directory.

### 5.4 ADD

`ADD` also copies files into the image.

Example:

```dockerfile
ADD app.zip /app/
```

Unlike `COPY`, `ADD` can automatically extract certain local tar archives and can retrieve files from URLs.

**Which one should you use?**

Usually, use `COPY` because its purpose is simple and clear.

Use `ADD` only when you need its additional features.

### 5.5 RUN

`RUN` executes a command while Docker is building the image.

Example:

```dockerfile
RUN npm install
```

Meaning:

Docker executes `npm install` during the image build process.

Another example:

```dockerfile
RUN apt-get update
```

Important: `RUN` executes during image building, not every time a container starts.

### 5.6 ENV

`ENV` creates an environment variable inside the image.

Example:

```dockerfile
ENV NODE_ENV=production
```

Your application can access this variable when it runs.

For example, in Node.js:

```javascript
console.log(process.env.NODE_ENV);
```

Output:

```text
production
```

Use `ENV` for configuration that should be available when the container runs.

Do not put passwords, API keys, or other secrets directly into a Dockerfile.

### 5.7 ARG

`ARG` defines a variable that can be supplied during the image build.

Example:

```dockerfile
ARG APP_VERSION=1.0
```

You can override it during the build:

```powershell
docker build --build-arg APP_VERSION=2.0 -t my-app .
```

Important difference:

- `ARG` is mainly available during image building.
- `ENV` is available to processes running inside the container.

| ARG | ENV |
|---|---|
| Build-time variable | Runtime environment variable |
| Set or overridden during build | Set in the image or container environment |
| Not automatically available to the running application | Available to the running application |

Neither should be treated as a secure way to store secrets.

### 5.8 EXPOSE

`EXPOSE` documents which port the application expects to use inside the container.

Example:

```dockerfile
EXPOSE 5000
```

Meaning:

Our application is expected to listen on port `5000` inside the container.

**Important:** `EXPOSE` does not make the port accessible from your computer by itself.

To publish the port, use `-p`:

```powershell
docker run -p 5000:5000 my-app
```

Here:

- First `5000` = Port on your computer.
- Second `5000` = Port inside the container.

### 5.9 CMD

`CMD` specifies the default command that runs when a container starts.

Example:

```dockerfile
CMD ["node", "server.js"]
```

Meaning:

When the container starts, Docker runs:

```powershell
node server.js
```

A Dockerfile normally has one effective `CMD` instruction. If multiple `CMD` instructions appear, the last one takes effect.

### 5.10 ENTRYPOINT

`ENTRYPOINT` specifies the main executable for the container.

Example:

```dockerfile
ENTRYPOINT ["node"]
```

If you run:

```powershell
docker run my-app server.js
```

Docker effectively runs:

```powershell
node server.js
```

### CMD vs ENTRYPOINT

| CMD | ENTRYPOINT |
|---|---|
| Provides a default command or arguments | Defines the main executable |
| Can be replaced by command arguments supplied to `docker run` | Command-line arguments are normally passed to it |
| Often used for default application startup | Often used when a container should always run a particular program |

You can also combine them:

```dockerfile
ENTRYPOINT ["node"]
CMD ["server.js"]
```

The default command becomes:

```powershell
node server.js
```

### 5.11 USER

`USER` specifies which user should run subsequent instructions and the application process.

Example:

```dockerfile
USER node
```

Why is it useful?

Running an application as a non-root user is generally safer than running everything with administrator-level permissions.

### 5.12 LABEL

`LABEL` adds metadata to an image.

Example:

```dockerfile
LABEL maintainer="developer@example.com"
```

Labels can help describe an image, such as its owner, version, or purpose.

### 5.13 HEALTHCHECK

`HEALTHCHECK` tells Docker how to check whether a container's application is healthy.

Example:

```dockerfile
HEALTHCHECK --interval=30s CMD curl -f http://localhost:5000/health || exit 1
```

This example assumes the image contains `curl` and the application provides a `/health` endpoint.

If the health check succeeds, Docker reports the container as healthy. If it repeatedly fails, Docker can report it as unhealthy.

A health check does not automatically repair or restart an unhealthy application.

## 6. What Is Build Context?

Build context means the files and folders Docker is allowed to access when building an image.

Example:

```powershell
docker build -t my-app .
```

The final `.` means:

Use the current directory as the build context.

Suppose your project looks like this:

```text
my-app/
│
├── Dockerfile
├── package.json
├── package-lock.json
├── server.js
└── src/
    └── app.js
```

When you run the build command from `my-app`, Docker sends the files in that directory (subject to `.dockerignore`) as the build context.

Docker can then use those files in instructions such as `COPY`.

**Remember:** The build context is not necessarily the same as the directory where the Dockerfile is stored. You can specify the Dockerfile and build context separately.

## 7. What Is .dockerignore?

`.dockerignore` is a file that tells Docker which files and folders should be excluded from the build context.

It works similarly to `.gitignore`, but it is used by Docker during image building.

Why do we need it?

Imagine your Node.js project has a `node_modules` folder containing thousands of files.

You generally don't need to copy your computer's `node_modules` into the image because Docker can install the required dependencies inside the image.

Create a file named:

```text
.dockerignore
```

Example:

```text
node_modules
npm-debug.log
.git
.env
.DS_Store
```

Explanation:

| Entry | Why exclude it? |
|---|---|
| `node_modules` | Dependencies will be installed inside the image |
| `npm-debug.log` | Usually unnecessary for the image |
| `.git` | Git history is not needed to run the application |
| `.env` | Avoid accidentally copying environment secrets |
| `.DS_Store` | Unnecessary operating-system file |

Important: Excluding `.env` from the build context does not automatically provide environment variables to your container.

You can pass configuration at runtime using an environment file or environment variables. Keep sensitive files out of GitHub and out of the image.

## 8. Complete Node.js Dockerfile Example

Now let's create a real Dockerfile for a simple Node.js application.

### Project structure

```text
my-node-app/
│
├── Dockerfile
├── .dockerignore
├── package.json
├── package-lock.json
├── server.js
└── src/
```

### Step 1: Create package.json

Example:

```json
{
  "name": "my-node-app",
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

This is a simple example. Generate and commit a matching `package-lock.json` using npm before using `npm ci`.

### Step 2: Create server.js

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Hello from Docker!");
});

const PORT = process.env.PORT || 5000;

app.listen(PORT, "0.0.0.0", () => {
    console.log(`Server running on port ${PORT}`);
});
```

Notice `0.0.0.0`.

This allows the application to accept connections through the container's network interface. Listening only on `localhost` can prevent access through Docker's published port.

### Step 3: Create Dockerfile

Create a file named exactly:

```text
Dockerfile
```

Add this code:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 5000

CMD ["node", "server.js"]
```

Let's understand the complete Dockerfile:

| Instruction | What it does |
|---|---|
| `FROM node:22-alpine` | Uses an image containing Node.js |
| `WORKDIR /app` | Sets the working directory |
| `COPY package*.json ./` | Copies package files |
| `RUN npm ci` | Installs dependencies |
| `COPY . .` | Copies the remaining project files |
| `EXPOSE 5000` | Documents the application port |
| `CMD ["node", "server.js"]` | Starts the application |

This example assumes:
- `package-lock.json` exists and matches `package.json`.
- `server.js` is the application entry point.
- The application listens on port `5000`.

### Step 4: Create .dockerignore

```text
node_modules
npm-debug.log
.git
.env
.DS_Store
```

### Step 5: Build the Docker image

Open the terminal inside your project directory.

Run:

```powershell
docker build -t my-node-app:1.0 .
```

Explanation:

- `docker build` = Build an image.
- `-t` = Give the image a name and tag.
- `my-node-app` = Image name.
- `1.0` = Image version tag.
- `.` = Current directory is the build context.

### Step 6: Check the image

```powershell
docker images
```

You should see your image named `my-node-app` with tag `1.0`.

### Step 7: Run the container

```powershell
docker run -d --name my-node-container -p 5000:5000 my-node-app:1.0
```

Explanation:

- `-d` = Run in the background.
- `--name` = Give the container a name.
- First `5000` = Your computer's port.
- Second `5000` = Container's port.
- `my-node-app:1.0` = Image to use.

### Step 8: Check the running container

```powershell
docker ps
```

### Step 9: Check application logs

```powershell
docker logs my-node-container
```

### Step 10: Open the application

Open this address in your browser:

```text
http://localhost:5000
```

Expected output:

```text
Hello from Docker!
```

### Step 11: Stop and remove the container

Stop it:

```powershell
docker stop my-node-container
```

Remove it:

```powershell
docker rm my-node-container
```

Your image will still exist. Check it using:

```powershell
docker images
```

## 9. Why Is Dockerfile Instruction Order Important?

Docker builds images in steps, and it can reuse previously built layers when the relevant instructions and their inputs have not changed.

This is called **Docker build cache**.

Consider:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

CMD ["node", "server.js"]
```

Why do we copy package files before copying the entire project?

Imagine you change only `server.js`.

Your dependencies have not changed, so Docker may reuse the cached dependency installation layer instead of running `npm ci` again.

This can make future builds faster.

But if you change `package.json` or `package-lock.json`, Docker needs to rebuild the dependency installation step.

**Simple rule:** Copy files that change less frequently before files that change frequently, where practical.

## 10. Common Dockerfile Mistakes

### Mistake 1: Wrong file name

Correct:

```text
Dockerfile
```

Avoid naming it:

```text
dockerfile.txt
```

### Mistake 2: Forgetting the build context

Incorrect:

```powershell
docker build -t my-app
```

Correct:

```powershell
docker build -t my-app .
```

### Mistake 3: Missing package-lock.json

If you use:

```dockerfile
RUN npm ci
```

You need a valid `package-lock.json`.

Generate it using:

```powershell
npm install
```

Then build your image again.

### Mistake 4: Application listens only on localhost

Inside a container, make sure a network-accessible server listens on `0.0.0.0` when it needs to receive traffic through a published port.

### Mistake 5: Confusing EXPOSE with port publishing

`EXPOSE 5000` does not publish the port.

Use:

```powershell
docker run -p 5000:5000 my-app
```

### Mistake 6: Copying unnecessary files

Use `.dockerignore` to avoid sending unnecessary files into the build context.

### Mistake 7: Storing secrets inside the image

Never hardcode passwords, API keys, or database credentials in your Dockerfile.

Pass sensitive configuration securely at runtime or use appropriate secret-management features.

## 11. Dockerfile Best Practices

1. Use a suitable, maintained base image.
2. Choose an appropriate version tag instead of blindly relying on `latest`.
3. Use `.dockerignore`.
4. Prefer `COPY` over `ADD` for ordinary file copying.
5. Use `npm ci` when a valid lockfile is available.
6. Keep the Dockerfile simple and readable.
7. Arrange instructions to benefit from build caching.
8. Avoid storing secrets in Dockerfiles or images.
9. Use a non-root user when practical.
10. Remove unnecessary packages and files from the final image.

## 12. Quick Revision

| Concept | Meaning |
|---|---|
| Dockerfile | Instructions for building an image |
| FROM | Selects the base image |
| WORKDIR | Sets the working directory |
| COPY | Copies files into the image |
| ADD | Copies files and supports additional features |
| RUN | Executes commands during image building |
| ENV | Defines runtime environment variables |
| ARG | Defines build-time variables |
| EXPOSE | Documents the container port |
| CMD | Defines the default startup command |
| ENTRYPOINT | Defines the main executable |
| USER | Sets the user for subsequent instructions and processes |
| LABEL | Adds image metadata |
| HEALTHCHECK | Checks container health |
| .dockerignore | Excludes files from the build context |
| docker build | Builds an image |
| docker run | Creates and starts a container |

## 13. Practice Questions

Try these questions yourself:

1. What is a Dockerfile?
2. What is the difference between a Dockerfile, an image, and a container?
3. Why do we use the `FROM` instruction?
4. What is the purpose of `WORKDIR`?
5. What is the difference between `COPY` and `ADD`?
6. What is the difference between `RUN` and `CMD`?
7. What is the difference between `ARG` and `ENV`?
8. Does `EXPOSE` publish a port?
9. Why do we need `.dockerignore`?
10. What is build context?
11. Why do we copy `package.json` before copying the entire project?
12. Why should we avoid putting secrets inside a Dockerfile?

## 14. Interview Questions With Answers

**Q1. What is a Dockerfile?**

Answer: A Dockerfile is a text file containing instructions that Docker uses to build an image.

**Q2. What is the purpose of the FROM instruction?**

Answer: `FROM` selects the base image used to build a new image.

**Q3. What is the difference between RUN and CMD?**

Answer: `RUN` executes commands during image building, while `CMD` defines the default command executed when a container starts.

**Q4. What is the difference between CMD and ENTRYPOINT?**

Answer: `CMD` provides a default command or arguments. `ENTRYPOINT` defines the main executable that the container runs.

**Q5. What is .dockerignore?**

Answer: `.dockerignore` excludes unnecessary files and folders from the Docker build context.

**Q6. Does EXPOSE publish a port?**

Answer: No. `EXPOSE` documents the container port. We publish ports using `-p` with `docker run` or `ports` in Docker Compose.

**Q7. What is Docker build cache?**

Answer: Docker can reuse previously built layers when their instructions and inputs have not changed. This helps make repeated builds faster.

**Q8. Why should we use a non-root user?**

Answer: It reduces the permissions available to the application and helps improve container security.

**Q9. What is the difference between ARG and ENV?**

Answer: `ARG` is mainly used during image building, while `ENV` provides environment variables to processes running inside the container.

**Q10. How do you build a Docker image?**

Answer:

```powershell
docker build -t my-app:1.0 .
```

## 15. Practical Assignment

Now create a small Node.js application and Dockerize it yourself.

Your tasks:

1. Create a folder named `docker-node-practice`.
2. Create a simple Node.js application.
3. Create a `Dockerfile`.
4. Create a `.dockerignore`.
5. Build an image named `docker-node-practice:1.0`.
6. Run a container with port mapping.
7. Open your application in the browser.
8. Check the container logs.
9. Stop and remove the container.

Useful commands:

```powershell
docker build -t docker-node-practice:1.0 .

docker images

docker run -d --name docker-node-container -p 5000:5000 docker-node-practice:1.0

docker ps

docker logs docker-node-container

docker stop docker-node-container

docker rm docker-node-container
```

---

## Final Understanding

After completing this chapter, you should understand:

- What a Dockerfile is.
- How Docker builds an image.
- What the important Dockerfile instructions do.
- Why `.dockerignore` is useful.
- What build context means.
- How to create your own Node.js Docker image.
- How to run and test a container created from your image.

**Next Chapter: 06 — Docker Networking**

In the next chapter, we will learn how containers communicate with each other, how networking works, and how a frontend container can communicate with a backend container.