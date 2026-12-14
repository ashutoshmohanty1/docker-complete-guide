# Chapter 12: Docker Project Implementation

## 1. Introduction

In the previous chapters, we learned about:

- What Docker is.
- Docker architecture.
- Docker images and containers.
- Docker commands.
- Dockerfiles.
- Docker networking.
- Docker volumes.
- Docker Compose.
- Docker image management and registries.
- Dockerfile advanced concepts and best practices.
- Docker security.

Now it is time to use these concepts in a practical project.

In this chapter, we will learn how to Dockerize a complete application.

### What does Dockerize mean?

Dockerize means preparing an application so that it can run inside Docker containers.

For example, imagine we have a web application with three parts:

1. Frontend — The user interface.
2. Backend — Handles application logic and API requests.
3. Database — Stores application information.

Without Docker, we may need to install different tools and dependencies manually on our computer.

With Docker, we can package each part into its own container and run them together.

---

## 2. Understanding Our Project

We will create a simple application with three services.

### Service 1: Frontend

The frontend is the part users can see and interact with.

Examples:
- Login page.
- Registration page.
- Dashboard.
- Buttons and forms.

We will use a simple HTML, CSS, and JavaScript frontend.

### Service 2: Backend

The backend handles requests coming from the frontend.

For example:
- Receive login requests.
- Process user information.
- Communicate with the database.
- Return responses to the frontend.

We will use Node.js and Express.js.

### Service 3: Database

The database stores application data.

For this project, we will use MongoDB.

### Our application architecture

```text
             USER
               |
               v
        +--------------+
        |   FRONTEND   |
        | HTML/CSS/JS  |
        +--------------+
               |
               | API Request
               v
        +--------------+
        |   BACKEND    |
        | Node + Express|
        +--------------+
               |
               | Database Query
               v
        +--------------+
        |   DATABASE   |
        |    MongoDB   |
        +--------------+
```

Each service will run inside its own Docker container.

---

## 3. Understanding the Project Structure

Before writing Dockerfiles, we need to organize our application.

Our project structure will look like this:

```text
docker-project/
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   ├── script.js
│   └── Dockerfile
│
├── backend/
│   ├── package.json
│   ├── server.js
│   └── Dockerfile
│
├── .env
├── .gitignore
└── compose.yaml
```

Let's understand these files.

| File / Folder | Purpose |
|---|---|
| frontend/ | Contains frontend code |
| backend/ | Contains backend code |
| Dockerfile | Instructions to build an image |
| package.json | Stores Node.js dependencies and scripts |
| server.js | Backend application entry point |
| .env | Stores environment variables |
| .gitignore | Specifies files Git should ignore |
| compose.yaml | Defines and connects our services |

**Important:** This is an example project structure. We will create each important file step by step.

---

## 4. Creating the Frontend

First, we will create a simple frontend.

Create a file named `index.html` inside the frontend folder.

### frontend/index.html

```html
<!DOCTYPE html>
<html>
<head>
    <title>Docker Project</title>
</head>
<body>

    <h1>Welcome to Docker Project!</h1>

    <p>Our frontend is running inside Docker.</p>

</body>
</html>
```

This is a basic HTML page.

Our frontend does not need a Node.js server. We can use Nginx to serve the HTML page.

### What is Nginx?

Nginx is a web server.

It can serve static files such as:

- HTML
- CSS
- JavaScript
- Images

We will use the official Nginx Docker image.

### Create frontend/Dockerfile

```dockerfile
FROM nginx:alpine

COPY . /usr/share/nginx/html

EXPOSE 80
```

Let's understand every instruction.

**FROM nginx:alpine**

- FROM selects the base image.
- nginx is the web server image.
- alpine is a lightweight Linux-based image variant.

**COPY . /usr/share/nginx/html**

- COPY copies files from our project into the image.
- `.` means the current build context.
- `/usr/share/nginx/html` is Nginx's default directory for website files.

**EXPOSE 80**

- EXPOSE documents that the container's web server listens on port 80.
- It does not publish the port to your computer by itself.

---

## 5. Creating the Backend

Now we will create our backend using Node.js and Express.js.

Create a file named `package.json` inside the backend folder.

### backend/package.json

```json
{
    "name": "docker-backend",
    "version": "1.0.0",
    "main": "server.js",
    "scripts": {
        "start": "node server.js"
    },
    "dependencies": {
        "express": "^5.0.0"
    }
}
```

### What is package.json?

It stores information about our Node.js application.

It contains:

- Project name.
- Project version.
- Application entry point.
- Scripts.
- Dependencies.

Here, Express is our backend framework.

### Create backend/server.js

```javascript
const express = require("express");

const app = express();

const PORT = process.env.PORT || 5000;

app.get("/", (req, res) => {
    res.send("Backend is running inside Docker!");
});

app.get("/api", (req, res) => {
    res.json({
        message: "Hello from Docker Backend"
    });
});

app.listen(PORT, "0.0.0.0", () => {
    console.log(`Server running on port ${PORT}`);
});
```

### Understanding the important code

**1. Import Express**

```javascript
const express = require("express");
```

This loads the Express framework.

**2. Create the application**

```javascript
const app = express();
```

This creates our Express application.

**3. Set the port**

```javascript
const PORT = process.env.PORT || 5000;
```

This means:

- If the PORT environment variable exists, use it.
- Otherwise, use port 5000.

**4. Create an API route**

```javascript
app.get("/api", (req, res) => {
    res.json({
        message: "Hello from Docker Backend"
    });
});
```

When someone visits `/api`, the backend sends a JSON response.

**5. Listen on 0.0.0.0**

```javascript
app.listen(PORT, "0.0.0.0", () => {
    console.log(`Server running on port ${PORT}`);
});
```

This is important in Docker.

`0.0.0.0` allows the application to listen on all network interfaces inside the container.

If an application listens only on `localhost` or `127.0.0.1`, it may not be reachable from outside that container.

---

## 6. Creating the Backend Dockerfile

Create a file named `Dockerfile` inside the backend folder.

### backend/Dockerfile

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 5000

CMD ["npm", "start"]
```

Let's understand every instruction.

### FROM node:22-alpine

Uses the Node.js 22 Alpine image as the base image.

### WORKDIR /app

Creates and selects `/app` as the working directory inside the container.

All following relative commands will work from this directory.

### COPY package*.json ./

Copies package.json and, if present, package-lock.json into the container.

Why do we copy these files first?

Because Docker can reuse cached dependency installation layers when our application source code changes but our dependency files remain the same.

### RUN npm install

Installs the dependencies listed in package.json.

In our example, it installs Express.

### COPY . .

Copies the remaining backend application files into the container.

### EXPOSE 5000

Documents that the backend listens on port 5000.

### CMD ["npm", "start"]

Defines the default command that runs when the container starts.

It executes the start script from package.json.

---

## 7. Building Our Docker Images

Now we have two services:

- Frontend.
- Backend.

We need to build Docker images for both.

Open the terminal in the root `docker-project` directory.

### Build frontend image

```bash
docker build -t my-frontend ./frontend
```

Explanation:

- `docker build` builds an image.
- `-t` gives the image a name.
- `my-frontend` is our image name.
- `./frontend` is the build context.

### Build backend image

```bash
docker build -t my-backend ./backend
```

Now check the images:

```bash
docker images
```

You should see images named:

```text
my-frontend
my-backend
```

The image IDs and sizes will be different on different computers.

---

## 8. Running Containers Individually

Before connecting our services, let's run them separately.

### Run the frontend

```bash
docker run -d -p 8080:80 --name frontend-container my-frontend
```

Explanation:

- `-d` runs the container in the background.
- `-p 8080:80` maps host port 8080 to container port 80.
- `--name` gives the container a name.
- `my-frontend` is the image.

Open this address in your browser:

```text
http://localhost:8080
```

You should see our frontend page.

### Run the backend

```bash
docker run -d -p 5000:5000 --name backend-container my-backend
```

Now open:

```text
http://localhost:5000
```

You should see:

```text
Backend is running inside Docker!
```

Open the API route:

```text
http://localhost:5000/api
```

You should receive:

```json
{
    "message": "Hello from Docker Backend"
}
```

### Check running containers

```bash
docker ps
```

This displays currently running containers.

### Stop the containers

```bash
docker stop frontend-container backend-container
```

### Remove the containers

```bash
docker rm frontend-container backend-container
```

Remember:

- `docker stop` stops a container.
- `docker rm` removes a stopped container.
- `docker rmi` removes an image.

---

## 9. Why Do We Need Docker Compose?

Until now, we have built and run containers individually.

Imagine our application has:

- Frontend.
- Backend.
- Database.
- Redis.
- Another background service.

Running every container separately can become difficult.

We need to write many commands and manually manage connections.

Docker Compose solves this problem.

### What is Docker Compose?

Docker Compose is a tool that allows us to define and manage multiple containers using one YAML configuration file.

For example:

```text
             compose.yaml
                  |
        +---------+---------+
        |         |         |
        v         v         v
     Frontend  Backend   Database
     Container Container Container
```

Instead of running each service manually, we can define all of them in `compose.yaml`.

---

## 10. Creating the Environment File

Create a `.env` file in the project root.

### .env

```env
PORT=5000
MONGO_URL=mongodb://database:27017/dockerapp
```

Let's understand this.

**PORT=5000**

The backend application will use port 5000.

**MONGO_URL**

This is an example MongoDB connection string.

Notice the hostname:

```text
database
```

Why not `localhost`?

Because Docker Compose creates a network for the application.

Containers can communicate with one another using their Compose service names.

Therefore, our backend can reach MongoDB using the hostname `database`.

We will use this connection string when we add the database connection in the next steps.

---

## 11. Adding MongoDB to Our Project

We will use the official MongoDB image instead of installing MongoDB manually.

MongoDB will run inside its own container.

Our project will now have three services:

1. Frontend.
2. Backend.
3. Database.

### Updated architecture

```text
             USER
               |
               v
        +--------------+
        |   FRONTEND   |
        |    NGINX     |
        +--------------+
               |
               v
        +--------------+
        |   BACKEND    |
        | Node + Express|
        +--------------+
               |
               v
        +--------------+
        |   DATABASE   |
        |   MongoDB    |
        +--------------+
```

### Important database concepts

**Database container**

Runs the MongoDB database server.

**Database volume**

Stores database files so that data can survive container replacement.

**Database environment variables**

Can configure the database when it starts, such as the initial database name or authentication settings.

For a local learning example, we will use a basic MongoDB setup. A production deployment should also configure authentication, secrets, backups, and appropriate network access.

---

## 12. Creating compose.yaml

Now we will connect all three services.

Create `compose.yaml` in the root directory.

```yaml
services:

  frontend:
    build: ./frontend
    container_name: frontend-container
    ports:
      - "8080:80"
    depends_on:
      - backend

  backend:
    build: ./backend
    container_name: backend-container
    ports:
      - "5000:5000"
    environment:
      PORT: 5000
      MONGO_URL: mongodb://database:27017/dockerapp
    depends_on:
      - database

  database:
    image: mongo:8
    container_name: database-container
    volumes:
      - mongo-data:/data/db

volumes:
  mongo-data:
```

Let's understand this file carefully.

### services

```yaml
services:
```

This section defines all containers that belong to our application.

### frontend

```yaml
frontend:
  build: ./frontend
```

Docker Compose builds the frontend image using the Dockerfile inside the frontend directory.

```yaml
ports:
  - "8080:80"
```

This maps:

- Host port: 8080.
- Container port: 80.

You can access the frontend through `http://localhost:8080`.

### depends_on

```yaml
depends_on:
  - backend
```

This tells Compose to start the backend before starting the frontend.

Important: `depends_on` controls startup order, but it does not guarantee that the backend is ready to accept requests.

Health checks and application-level retry logic can help handle readiness.

### backend

```yaml
backend:
  build: ./backend
```

Builds the backend image.

```yaml
environment:
  PORT: 5000
  MONGO_URL: mongodb://database:27017/dockerapp
```

Passes environment variables into the backend container.

### database

```yaml
database:
  image: mongo:8
```

Uses the official MongoDB image.

```yaml
volumes:
  - mongo-data:/data/db
```

Stores MongoDB data in a named Docker volume.

### volumes

```yaml
volumes:
  mongo-data:
```

Declares a named volume.

This allows database data to persist even if the database container is removed and recreated.

---

## 13. Understanding Docker Compose Networking

Docker Compose automatically creates a network for the services in our application.

For example:

```text
             Docker Network
          (default Compose network)
                    |
          +---------+---------+
          |         |         |
          v         v         v
       frontend  backend   database
          |         |         |
          |         +---------+
          |             |
          +-------------+
```

Services can communicate using their service names.

For example:

```text
mongodb://database:27017/dockerapp
```

Here:

- `database` is the Compose service name.
- `27017` is MongoDB's default port.
- `dockerapp` is the database name.

### Important rule

Inside a container:

- `localhost` means that same container.
- A service name such as `database` refers to another Compose service.

This is one of the most important Docker networking concepts.

---

## 14. Starting the Complete Application

Before starting, make sure the individual containers from our earlier test have been stopped and removed. Otherwise, their names or host ports may conflict.

Open the terminal in the project root.

### Step 1: Validate the Compose file

```bash
docker compose config
```

This checks and displays the resolved Compose configuration.

### Step 2: Build and start all services

```bash
docker compose up -d --build
```

Explanation:

- `docker compose` runs Docker Compose.
- `up` creates and starts services.
- `-d` runs containers in the background.
- `--build` builds images before starting the services.

### Step 3: Check running containers

```bash
docker compose ps
```

You should see:

- Frontend.
- Backend.
- Database.

### Step 4: View application logs

```bash
docker compose logs
```

To view logs of a particular service:

```bash
docker compose logs backend
```

To follow logs continuously:

```bash
docker compose logs -f
```

### Step 5: Open the application

Frontend:

```text
http://localhost:8080
```

Backend:

```text
http://localhost:5000
```

Backend API:

```text
http://localhost:5000/api
```

---

## 15. Understanding Database Persistence

One important advantage of Docker volumes is that they help protect database data from being lost when containers are removed.

Imagine this situation:

1. A user creates an account.
2. The information is saved in MongoDB.
3. We stop and remove the database container.
4. We create a new database container.

Without persistent storage, the database data could be lost when the container is replaced.

With our named volume:

```yaml
volumes:
  - mongo-data:/data/db
```

The database files are stored outside the container's writable layer.

The new database container can reuse the same volume.

### Important commands

Stop the application:

```bash
docker compose down
```

Start it again:

```bash
docker compose up -d
```

The named volume remains.

To remove the application and its named volumes:

```bash
docker compose down -v
```

**Warning:** The `-v` option removes the Compose-managed named volumes. This can permanently delete the database data stored in them.

---

## 16. Updating Our Application

Suppose we change our backend code.

For example, we update the API response.

After making changes, run:

```bash
docker compose up -d --build
```

Compose rebuilds the image when needed and recreates services whose configuration or image has changed.

We can also rebuild a specific service:

```bash
docker compose build backend
```

Then start or recreate it:

```bash
docker compose up -d backend
```

This is useful when working on large applications.

---

## 17. Common Docker Project Problems

Let's understand some common problems beginners face.

### Problem 1: Port is already allocated

Example:

```text
Error: Bind for 0.0.0.0:8080 failed: port is already allocated
```

Meaning:

Another application or container is already using port 8080 on your computer.

Solution:

Check running containers:

```bash
docker ps
```

Stop the container using that port, or change the host port in Compose:

```yaml
ports:
  - "8081:80"
```

Now open:

```text
http://localhost:8081
```

### Problem 2: Backend cannot connect to MongoDB

Possible cause:

Using `localhost` instead of the database service name.

Incorrect:

```env
MONGO_URL=mongodb://localhost:27017/dockerapp
```

Correct for our Compose example:

```env
MONGO_URL=mongodb://database:27017/dockerapp
```

### Problem 3: Container exits immediately

Check the container status:

```bash
docker compose ps -a
```

Read its logs:

```bash
docker compose logs backend
```

Common reasons:

- Application error.
- Missing dependencies.
- Incorrect startup command.
- Missing environment variables.

### Problem 4: Changes are not visible

Sometimes you modify source code but still see the old version.

Try rebuilding:

```bash
docker compose up -d --build
```

### Problem 5: Database data disappears

Check whether you configured a persistent volume.

Our example uses:

```yaml
volumes:
  - mongo-data:/data/db
```

Avoid running `docker compose down -v` unless you intentionally want to remove the volume.

---

## 18. Important Docker Commands for This Project

| Command | Purpose |
|---|---|
| `docker compose config` | Validate and display configuration |
| `docker compose up -d` | Start services in background |
| `docker compose up -d --build` | Build and start services |
| `docker compose ps` | Check service status |
| `docker compose logs` | View logs |
| `docker compose logs -f` | Follow logs |
| `docker compose stop` | Stop services |
| `docker compose start` | Start stopped services |
| `docker compose restart` | Restart services |
| `docker compose down` | Stop and remove containers and network |
| `docker compose down -v` | Also remove Compose-managed volumes |
| `docker compose build` | Build service images |
| `docker compose exec backend sh` | Open a shell inside the running backend container |

---

## 19. Important Production Considerations

Our example is designed for learning. A real production application needs additional work.

Before deploying a project, remember:

1. Do not store passwords or secret keys directly in source code.
2. Use secure environment-variable and secret-management practices.
3. Use non-root users where practical.
4. Use trusted and maintained base images.
5. Add health checks and application readiness handling.
6. Configure database authentication.
7. Back up important database data.
8. Avoid exposing database ports publicly unless required.
9. Use HTTPS for public applications.
10. Monitor application logs and resource usage.
11. Use appropriate image tags instead of relying blindly on `latest`.
12. Test the application before deployment.

---

## 20. Quick Revision

Let's revise what we learned.

| Concept | Meaning |
|---|---|
| Dockerize | Prepare an application to run in Docker |
| Frontend container | Runs the user interface |
| Backend container | Runs application logic and APIs |
| Database container | Runs the database server |
| Dockerfile | Instructions for building an image |
| Docker image | Package used to create containers |
| Docker container | Running instance of an image |
| Docker Compose | Manages multiple services together |
| Environment variable | Supplies configuration to an application |
| Docker network | Allows containers to communicate |
| Docker volume | Stores persistent data |
| Port mapping | Connects a host port to a container port |

### Remember this complete workflow

```text
1. Create application
       |
       v
2. Write Dockerfiles
       |
       v
3. Build Docker images
       |
       v
4. Create compose.yaml
       |
       v
5. Configure networking and volumes
       |
       v
6. Run docker compose up
       |
       v
7. Test the application
       |
       v
8. Check logs and troubleshoot
```

---

## 21. Practice Questions

Try answering these questions yourself.

### Basic Questions

1. What does it mean to Dockerize an application?
2. Why do we use separate containers for frontend, backend, and database?
3. What is the purpose of a Dockerfile?
4. What is the difference between a Docker image and a container?
5. What is Docker Compose?
6. Why do we use a `.env` file?
7. What is the purpose of `depends_on`?
8. Why should we use `0.0.0.0` in a backend application running inside Docker?
9. What is the purpose of Docker volumes?
10. What is the difference between `docker compose down` and `docker compose down -v`?

### Practical Tasks

**Task 1:** Create the project structure described in this chapter.

**Task 2:** Create the frontend HTML page.

**Task 3:** Create the Node.js backend with two API routes.

**Task 4:** Write Dockerfiles for frontend and backend.

**Task 5:** Build both Docker images.

**Task 6:** Run the frontend and backend containers separately.

**Task 7:** Create a `compose.yaml` file with frontend, backend, and MongoDB services.

**Task 8:** Add a named volume for MongoDB.

**Task 9:** Start all services using Docker Compose.

**Task 10:** Stop and restart the application. Verify that the database volume remains available.

---

## 22. Interview Questions with Answers

**Q1. What is Dockerizing an application?**

**Answer:** Dockerizing an application means packaging its code, dependencies, and required configuration so that it can run inside Docker containers.

**Q2. Why do we use Docker Compose?**

**Answer:** Docker Compose helps us define and manage multiple application services using a single YAML file.

**Q3. Can frontend and backend run in separate containers?**

**Answer:** Yes. Each service can run in its own container and communicate over a Docker network.

**Q4. How do containers communicate in Docker Compose?**

**Answer:** Services can communicate using their service names on the Compose network.

**Q5. Why should we use Docker volumes for databases?**

**Answer:** Volumes allow database files to persist independently of the database container's lifecycle.

**Q6. What is the purpose of environment variables?**

**Answer:** Environment variables allow us to configure applications without hardcoding configuration values into the source code.

**Q7. Does `EXPOSE` publish a container port to the host?**

**Answer:** No. `EXPOSE` documents the container's listening port. Port publishing is done using `ports` in Docker Compose or `-p` with `docker run`.

**Q8. What does `docker compose up -d --build` do?**

**Answer:** It builds the required images and starts the Compose services in the background.

**Q9. What happens when we run `docker compose down`?**

**Answer:** It stops and removes the Compose containers and default network. Named volumes are normally retained.

**Q10. What is the difference between `localhost` and a service name inside Docker Compose?**

**Answer:** `localhost` refers to the current container itself, while a service name can be used to communicate with another service on the Compose network.

---

## Conclusion

In this chapter, we learned how to bring different Docker concepts together to run a complete application.

We covered:

- Creating frontend and backend applications.
- Writing Dockerfiles.
- Building Docker images.
- Running containers.
- Adding MongoDB.
- Connecting services through Docker networking.
- Managing multiple services with Docker Compose.
- Persisting database data with volumes.
- Troubleshooting common problems.

The most important thing to remember is that Docker helps us run different parts of an application in separate, organized, and portable containers.

**Next Chapter: Chapter 13 — Docker Troubleshooting**

Filename: `notes/13-docker-troubleshooting.md`