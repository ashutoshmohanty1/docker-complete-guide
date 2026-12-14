# 08. Docker Compose: Manage Multiple Containers Together

## 1. What Is Docker Compose?

Docker Compose is a Docker tool that helps us create and manage applications containing multiple containers.

Instead of running multiple Docker commands separately, we can define everything inside one configuration file called:

```text
compose.yaml
```

Then we can start the entire application using a single command:

```powershell
docker compose up -d
```

**In simple words:**

Docker Compose allows us to manage multiple containers together using one configuration file and simple commands.

## 2. Why Do We Need Docker Compose?

Let's understand with a real-world example.

Imagine you are developing an online shopping application.

Your application has three main parts:

1. Frontend — Displays the website.
2. Backend — Handles login, registration, orders, and other operations.
3. Database — Stores user and order information.

Each part runs inside its own container.

### Without Docker Compose

You might need to run commands separately:

```powershell
docker run -d --name frontend -p 8080:80 my-frontend

docker run -d --name backend -p 5000:5000 my-backend

docker run -d --name database -v mongo-data:/data/db mongo
```

You also need to manage networks, volumes, environment variables, and other settings.

Doing this repeatedly can become confusing.

### With Docker Compose

You define everything in one file:

```text
compose.yaml
```

Then start everything:

```powershell
docker compose up -d
```

That's it!

Docker Compose reads the configuration and creates the required containers, networks, and volumes.

## 3. How Docker Compose Works

Let's understand the basic workflow.

```text
       compose.yaml
             |
             |
             v
       Docker Compose
             |
       +-----+-----+
       |     |     |
       v     v     v
   Frontend Backend Database
   Container Container Container
       |     |     |
       +-----+-----+
             |
             v
       Running Application
```

Docker Compose reads the YAML file and understands:

- Which images to use.
- Which containers to create.
- Which ports to publish.
- Which networks to create.
- Which volumes to use.
- Which environment variables to provide.

It then manages the application based on those instructions.

## 4. What Is a YAML File?

Before writing a Compose file, let's understand YAML.

YAML is a simple format used to store configuration information.

It is commonly used in Docker Compose, Kubernetes, and other development tools.

Example:

```yaml
name: my-project

services:
  frontend:
    image: nginx

  backend:
    image: node:22-alpine
```

Let's understand the important rules.

### Rule 1: Indentation matters

YAML uses spaces to represent structure.

Correct:

```yaml
services:
  frontend:
    image: nginx
```

Incorrect:

```yaml
services:
frontend:
image: nginx
```

Always maintain proper indentation.

### Rule 2: Use spaces, not tabs

Use spaces for indentation.

A common convention is two spaces for each level.

### Rule 3: Key and value

Example:

```yaml
image: nginx
```

- `image` = Key.
- `nginx` = Value.

### Rule 4: Lists use a hyphen

Example:

```yaml
services:
  frontend:
    ports:
      - "8080:80"
      - "8081:81"
```

The hyphen indicates an item in a list.

**Remember:** YAML is sensitive to indentation. Incorrect indentation can cause configuration errors.

## 5. What Is compose.yaml?

`compose.yaml` is the configuration file used by Docker Compose.

It contains instructions for running your application.

A simple project structure:

```text
my-project/
│
├── compose.yaml
│
├── frontend/
│   └── Dockerfile
│
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── server.js
│
└── database/
```

Docker Compose can use the Dockerfiles in your frontend and backend folders to build images.

**Important:** The modern recommended filename is `compose.yaml`. Docker also supports names such as `docker-compose.yml`.

## 6. Understanding the Basic Compose Structure

Let's create our first Compose file.

Create:

```text
compose.yaml
```

Add:

```yaml
services:
  frontend:
    image: nginx

  backend:
    image: node:22-alpine
```

Let's understand each part.

### 6.1 services

```yaml
services:
```

A service represents an application component that Compose manages.

For example:

- frontend
- backend
- database

Each service generally results in one or more containers.

### 6.2 frontend

```yaml
frontend:
  image: nginx
```

Here, `frontend` is the service name.

`image: nginx` tells Docker Compose to use the Nginx image.

### 6.3 backend

```yaml
backend:
  image: node:22-alpine
```

Here, `backend` is another service.

It uses the Node.js image.

**Important:** A service is the configuration for an application component. A container is the actual running instance created from that configuration.

## 7. Important Docker Compose Properties

Now let's learn the most commonly used properties.

### 7.1 image

Specifies which Docker image to use.

Example:

```yaml
services:
  frontend:
    image: nginx:alpine
```

This tells Compose to use the Nginx Alpine image.

### 7.2 build

Used when you want Docker Compose to build an image using a Dockerfile.

Example:

```yaml
services:
  backend:
    build: ./backend
```

Meaning:

Docker Compose looks inside the `backend` folder for a Dockerfile and uses it to build the image.

You can also specify a Dockerfile explicitly:

```yaml
services:
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
```

Here:

- `context` = Folder whose files are available during the build.
- `dockerfile` = Dockerfile to use.

### 7.3 ports

Used to publish container ports to your computer.

Example:

```yaml
services:
  backend:
    image: my-backend
    ports:
      - "5000:5000"
```

Meaning:

- First `5000` = Host port.
- Second `5000` = Container port.

You can access the backend through:

```text
http://localhost:5000
```

### 7.4 container_name

Used to give a custom name to a container.

Example:

```yaml
services:
  backend:
    image: my-backend
    container_name: my-backend-container
```

Now the container will use the specified name.

Note: Fixed container names can prevent you from scaling the service to multiple containers.

### 7.5 environment

Used to provide environment variables to a container.

Example:

```yaml
services:
  backend:
    image: my-backend
    environment:
      NODE_ENV: production
      PORT: 5000
```

Your Node.js application can access them using:

```javascript
console.log(process.env.NODE_ENV);
console.log(process.env.PORT);
```

### 7.6 env_file

Used to load environment variables from a separate file.

Example:

```yaml
services:
  backend:
    image: my-backend
    env_file:
      - .env
```

Your `.env` file might contain:

```env
PORT=5000
NODE_ENV=production
MONGO_URI=mongodb://database:27017/my_database
```

This keeps configuration outside the Compose file.

**Security:** Do not commit real passwords, API keys, or database credentials to GitHub. Add secret-containing environment files to `.gitignore`.

### 7.7 volumes

Used to attach storage to containers.

Example:

```yaml
services:
  database:
    image: mongo
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
```

Meaning:

- `mongo-data` = Docker volume.
- `/data/db` = Directory inside the MongoDB container.

The volume keeps database files independently of the container.

### 7.8 networks

Used to define networks for containers.

Example:

```yaml
services:
  backend:
    image: my-backend
    networks:
      - app-network

  database:
    image: mongo
    networks:
      - app-network

networks:
  app-network:
```

Now the backend and database services share a network.

The backend can connect to MongoDB using:

```text
mongodb://database:27017/my_database
```

Here, `database` is the service name.

Compose provides service-name discovery on its application network.

### 7.9 depends_on

Used to define service startup dependencies.

Example:

```yaml
services:
  backend:
    image: my-backend
    depends_on:
      - database

  database:
    image: mongo
```

This tells Compose to start the database service before the backend service.

**Important:** `depends_on` alone does not guarantee that the database is ready to accept connections. It controls startup order, not application readiness.

For readiness checks, we can use health checks and dependency conditions.

### 7.10 restart

Defines when Docker should attempt to restart a container.

Example:

```yaml
services:
  backend:
    image: my-backend
    restart: unless-stopped
```

Common options:

| Option | Meaning |
|---|---|
| `no` | Do not automatically restart |
| `always` | Always attempt to restart |
| `on-failure` | Restart after a failure |
| `unless-stopped` | Restart unless manually stopped |

### 7.11 command

Overrides the default command used to start the container.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    command: node server.js
```

### 7.12 working_dir

Sets the working directory inside the container.

Example:

```yaml
services:
  backend:
    image: node:22-alpine
    working_dir: /app
```

This is similar to `WORKDIR` in a Dockerfile.

## 8. Complete Practical Example: Node.js + MongoDB

Now let's build a small application setup using Docker Compose.

Our goal is to run:

- Node.js backend.
- MongoDB database.
- A Docker network.
- A persistent database volume.

### Project structure

```text
docker-compose-practice/
│
├── compose.yaml
│
└── backend/
    ├── Dockerfile
    ├── package.json
    ├── package-lock.json
    └── server.js
```

### Step 1: Create package.json

Inside the backend folder:

```json
{
  "name": "compose-practice",
  "version": "1.0.0",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "express": "^5.0.0",
    "mongoose": "^9.0.0"
  }
}
```

Generate the matching lockfile by running `npm install` inside the backend directory.

### Step 2: Create server.js

```javascript
const express = require("express");
const mongoose = require("mongoose");

const app = express();

const PORT = process.env.PORT || 5000;
const MONGO_URI = process.env.MONGO_URI;

app.get("/", (req, res) => {
    res.send("Backend is running with Docker Compose!");
});

mongoose.connect(MONGO_URI)
    .then(() => {
        console.log("MongoDB connected successfully");

        app.listen(PORT, "0.0.0.0", () => {
            console.log(`Server running on port ${PORT}`);
        });
    })
    .catch((error) => {
        console.error("MongoDB connection failed:", error);
        process.exit(1);
    });
```

Notice that we use `database` as the database hostname later in our Compose file.

### Step 3: Create Dockerfile

Inside the backend folder:

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 5000

CMD ["npm", "start"]
```

### Step 4: Create compose.yaml

In the project root:

```yaml
services:

  backend:
    build: ./backend
    ports:
      - "5000:5000"
    environment:
      PORT: 5000
      MONGO_URI: mongodb://database:27017/my_database
    depends_on:
      database:
        condition: service_healthy
    restart: unless-stopped

  database:
    image: mongo:8
    volumes:
      - mongo-data:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--quiet", "--eval", "db.adminCommand('ping').ok"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s
    restart: unless-stopped

volumes:
  mongo-data:
```

This example assumes the MongoDB image provides `mongosh` and that its health check succeeds.

### Step 5: Understand the configuration

| Configuration | Purpose |
|---|---|
| `backend` | Backend service |
| `build: ./backend` | Builds the backend image |
| `ports` | Publishes backend port |
| `environment` | Provides configuration |
| `MONGO_URI` | Database connection string |
| `depends_on` | Controls startup dependency |
| `condition: service_healthy` | Waits for database health check |
| `database` | MongoDB service |
| `image: mongo:8` | Uses MongoDB image |
| `volumes` | Saves database data |
| `healthcheck` | Checks database health |
| `restart` | Defines restart behavior |

### Step 6: Build and start everything

Open the terminal in the project root:

```powershell
docker compose up -d --build
```

Let's understand:

- `docker compose` = Use Docker Compose.
- `up` = Create and start services.
- `-d` = Run in the background.
- `--build` = Build images before starting.

### Step 7: Check running containers

```powershell
docker compose ps
```

You should see the backend and database services.

### Step 8: Check logs

```powershell
docker compose logs
```

To see only backend logs:

```powershell
docker compose logs backend
```

To follow logs continuously:

```powershell
docker compose logs -f
```

### Step 9: Test the backend

Open your browser:

```text
http://localhost:5000
```

Expected output:

```text
Backend is running with Docker Compose!
```

### Step 10: Stop the application

```powershell
docker compose down
```

This stops and removes the Compose containers and network.

The named MongoDB volume remains.

### Step 11: Start it again

```powershell
docker compose up -d
```

Your MongoDB service will use the existing volume.

This is how Docker Compose and Docker Volumes work together.

## 9. Important Docker Compose Commands

These are the commands you should remember.

### Start services

```powershell
docker compose up
```

Creates and starts services in the foreground.

### Start in background

```powershell
docker compose up -d
```

Runs services in the background.

### Build and start

```powershell
docker compose up -d --build
```

Builds images and starts services.

### Stop services

```powershell
docker compose stop
```

Stops running containers without removing them.

### Start stopped services

```powershell
docker compose start
```

Starts previously stopped containers.

### Stop and remove services

```powershell
docker compose down
```

Removes Compose containers and networks by default.

Named volumes are preserved.

### Remove services and volumes

```powershell
docker compose down -v
```

Removes Compose-managed volumes too.

Be careful: this can delete database data.

### View containers

```powershell
docker compose ps
```

Shows the project's containers.

### View logs

```powershell
docker compose logs
```

Displays service logs.

### View logs for a particular service

```powershell
docker compose logs backend
```

### Follow logs

```powershell
docker compose logs -f
```

Continuously displays new logs.

### Restart services

```powershell
docker compose restart
```

Restarts the services.

### Execute a command inside a running service

```powershell
docker compose exec backend sh
```

Opens a shell inside the running backend container, if the image includes `sh`.

### View service configuration

```powershell
docker compose config
```

Validates and displays the resolved Compose configuration.

### Pull images

```powershell
docker compose pull
```

Downloads service images from their configured registries.

## 10. Docker Compose vs Docker Run

Both are useful, but they serve different purposes.

| Docker Run | Docker Compose |
|---|---|
| Starts individual containers | Manages application services together |
| Configuration is provided through command-line options | Configuration is written in YAML |
| Useful for quick container testing | Useful for multi-container applications |
| Commands can become lengthy | One file can describe the application setup |
| Networking and volumes are configured separately | Networks and volumes can be declared together |

**Simple rule:**

Use `docker run` for quickly testing one container.

Use Docker Compose when managing an application with multiple services.

## 11. What Happens to Networks and Volumes?

Docker Compose automatically creates a default network for the project if you do not define one explicitly.

For example:

```yaml
services:
  backend:
    image: my-backend

  database:
    image: mongo
```

Both services can communicate using their service names on the default network.

The backend can use:

```text
mongodb://database:27017/my_database
```

Compose also creates named volumes declared in the top-level `volumes` section.

For example:

```yaml
volumes:
  mongo-data:
```

**Remember:**

- Containers are created from services.
- Networks connect services.
- Volumes preserve data.

## 12. Common Docker Compose Mistakes

### Mistake 1: Incorrect indentation

YAML depends on indentation.

Always maintain the correct structure.

### Mistake 2: Using localhost for another container

Incorrect:

```text
mongodb://localhost:27017/my_database
```

If the backend and MongoDB run in separate containers, `localhost` points to the backend container itself.

Correct:

```text
mongodb://database:27017/my_database
```

Here, `database` is the MongoDB service name.

### Mistake 3: Forgetting the build context

Incorrect:

```yaml
backend:
  build:
```

Correct:

```yaml
backend:
  build: ./backend
```

### Mistake 4: Database starts before it is ready

Using `depends_on` without a readiness condition does not guarantee that the database is ready.

Use a suitable health check and:

```yaml
depends_on:
  database:
    condition: service_healthy
```

Your application should also handle temporary connection failures.

### Mistake 5: Accidentally deleting volumes

Be careful with:

```powershell
docker compose down -v
```

This removes Compose-managed volumes.

### Mistake 6: Committing secrets to GitHub

Never upload real database passwords, API keys, or other secrets.

Use environment variables and suitable secret-management methods.

## 13. Docker Compose Best Practices

1. Keep your Compose file organized.
2. Use meaningful service names.
3. Use environment variables for configuration.
4. Use named volumes for important persistent data.
5. Use health checks for important services.
6. Avoid hardcoding secrets.
7. Use specific image versions where practical.
8. Use `.dockerignore` for build contexts.
9. Use `docker compose config` to validate configuration.
10. Understand what `docker compose down -v` does before running it.

## 14. Quick Revision

| Concept | Meaning |
|---|---|
| Docker Compose | Manages multiple containers together |
| compose.yaml | Main Compose configuration file |
| YAML | Human-readable configuration format |
| services | Defines application components |
| image | Specifies an existing image |
| build | Builds an image using a Dockerfile |
| ports | Publishes container ports |
| environment | Sets environment variables |
| env_file | Loads variables from a file |
| volumes | Provides persistent storage |
| networks | Connects services |
| depends_on | Defines startup dependencies |
| healthcheck | Checks service health |
| restart | Defines restart behavior |
| `docker compose up` | Starts services |
| `docker compose down` | Stops and removes services |
| `docker compose ps` | Shows service containers |
| `docker compose logs` | Displays logs |
| `docker compose exec` | Runs a command inside a service container |

## 15. Practice Questions

Try answering these questions yourself:

1. What is Docker Compose?
2. Why do we need Docker Compose?
3. What is a YAML file?
4. What is compose.yaml?
5. What is the difference between a service and a container?
6. What is the purpose of the `image` property?
7. What is the difference between `image` and `build`?
8. What is the purpose of `ports`?
9. What is the purpose of `environment`?
10. What is the difference between `environment` and `env_file`?
11. Why do we use volumes in Docker Compose?
12. What is the purpose of `depends_on`?
13. Does `depends_on` guarantee that a database is ready?
14. What is the difference between `docker compose up` and `docker compose down`?
15. What happens when we run `docker compose down -v`?
16. Why should we use service names instead of localhost for container-to-container communication?

## 16. Interview Questions With Answers

**Q1. What is Docker Compose?**

Answer: Docker Compose is a tool that allows us to define and manage multi-container applications using a YAML configuration file.

**Q2. What is compose.yaml?**

Answer: It is the configuration file that defines the services, networks, volumes, and other settings of an application.

**Q3. What is a service in Docker Compose?**

Answer: A service defines an application component, including its image or build instructions and runtime configuration.

**Q4. What is the difference between image and build?**

Answer: `image` specifies an existing image to use, while `build` tells Docker Compose to build an image using a Dockerfile.

**Q5. What does docker compose up do?**

Answer: It creates and starts the application's configured services.

**Q6. What does docker compose down do?**

Answer: It stops and removes the Compose containers and networks by default, while preserving named volumes.

**Q7. What is the purpose of depends_on?**

Answer: It defines service startup dependencies and can be combined with health checks to wait for service readiness.

**Q8. How do containers communicate in Docker Compose?**

Answer: Services on the same Compose network can communicate using their service names.

**Q9. What is the purpose of volumes in Docker Compose?**

Answer: Volumes preserve important data independently of the containers.

**Q10. What is the difference between docker compose stop and docker compose down?**

Answer: `stop` stops containers without removing them. `down` stops and removes the Compose containers and networks.

**Q11. How do you view logs in Docker Compose?**

Answer:

```powershell
docker compose logs
```

**Q12. How do you rebuild images using Docker Compose?**

Answer:

```powershell
docker compose up -d --build
```

## 17. Practical Assignment

Now create your own Docker Compose project.

### Your task

Create a project with:

1. A Node.js backend.
2. A MongoDB database.
3. A Dockerfile for the backend.
4. A Compose file.
5. A named volume for MongoDB.
6. A database health check.
7. An environment variable for the database connection string.

### Expected project structure

```text
compose-practice/
│
├── compose.yaml
│
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
│
└── .gitignore
```

### Your goals

- Build the backend image.
- Start the backend and database together.
- Check the containers using `docker compose ps`.
- Check logs.
- Open the backend in your browser.
- Stop the application.
- Start it again.
- Confirm that the named database volume still exists.

Useful commands:

```powershell
docker compose up -d --build

docker compose ps

docker compose logs

docker compose logs backend

docker compose down

docker compose up -d

docker volume ls
```

**Important:** Do not use `docker compose down -v` during this assignment because we want to preserve the database volume.

---

## Final Understanding

After completing this chapter, you should understand:

- What Docker Compose is.
- Why it is useful.
- What YAML files are.
- How to create a Compose configuration.
- How to manage multiple services.
- How to configure ports, networks, and volumes.
- How to use environment variables.
- How to connect backend and database containers.
- How to start, stop, rebuild, and inspect applications using Compose.

**Next Chapter: 09 — Docker Image Management and Docker Registry**

We will learn how to manage images, tag images, push images to Docker Hub, pull images from a registry, and share Docker images with other developers.