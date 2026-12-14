# 06. Docker Networking: How Containers Communicate

## 1. What Is Docker Networking?

Docker networking allows containers to communicate with:

- Other containers.
- Your computer (host machine).
- External networks and the internet.

Let's understand with a simple example.

Imagine you have an application with three parts:

1. Frontend — What users see in their browser.
2. Backend — Handles application logic and API requests.
3. Database — Stores application data.

Each part can run inside its own Docker container.

But how will these containers communicate with each other?

For example:
- Frontend needs to send requests to the backend.
- Backend needs to connect to the database.

Docker Networking makes this communication possible.

**In simple words:**

Docker Networking is a system that allows containers to connect and communicate with each other and with external systems.

## 2. Why Do We Need Docker Networking?

Suppose you have three containers:

```text
Frontend Container
       |
       v
Backend Container
       |
       v
Database Container
```

Without networking, these containers would not have the connections they need to communicate.

Docker networking helps us:

1. Connect frontend and backend containers.
2. Connect backend and database containers.
3. Control which containers can communicate.
4. Allow applications to access external services.
5. Publish application ports so users can access them.

## 3. Important Networking Terms

Before learning Docker networks, understand these basic terms.

### 3.1 IP Address

An IP address is a number used to identify a device or network interface on a network.

Example:

```text
192.168.1.10
```

Containers can also receive their own IP addresses on Docker networks.

### 3.2 Port

A port is a communication endpoint used by an application.

For example:

```text
Frontend: 3000
Backend: 5000
Database: 27017
```

An IP address identifies a network destination, while a port helps identify the application or service at that destination.

### 3.3 Host Machine

The host machine is the computer on which Docker is running.

For example, if you run Docker Desktop on Windows, your Windows computer is the host machine.

### 3.4 Container Network

A container network is a virtual network that connects Docker containers.

Containers connected to the same suitable network can communicate with each other.

## 4. Docker Network Types

Docker supports different network drivers.

The most commonly used ones are:

1. Bridge
2. Host
3. None
4. Overlay
5. Macvlan

Let's understand them one by one.

## 5. Bridge Network

<badge color="success">Most important for beginners</badge>

A bridge network is a private network that allows containers to communicate with each other.

It is commonly used when multiple containers run on the same Docker host.

Example:

```text
             Docker Host
                  |
          Bridge Network
             /       \
            /         \
           v           v
    Container A   Container B
```

### How does it work?

Suppose you have two containers:

- Container A runs a frontend.
- Container B runs a backend.

If both containers are connected to the same user-defined bridge network, they can communicate with each other.

### Create a bridge network

```powershell
docker network create my-network
```

This creates a network named `my-network`.

### Check available networks

```powershell
docker network ls
```

### Run the first container

```powershell
docker run -d --name container-a --network my-network nginx
```

### Run the second container

```powershell
docker run -d --name container-b --network my-network nginx
```

Now both containers are connected to `my-network`.

### Inspect the network

```powershell
docker network inspect my-network
```

This command shows information about the network, including its connected containers and network configuration.

### Important: Container name communication

On a user-defined bridge network, containers can generally reach each other using their container names.

For example, if one container runs a backend named `backend`, another container on the same network can connect to:

```text
http://backend:5000
```

This is possible because Docker provides name resolution on user-defined networks.

**Remember:** The default bridge network behaves differently. Automatic container-name DNS resolution is a feature of user-defined bridge networks, so creating your own network is generally recommended.

## 6. Default Bridge vs User-Defined Bridge

Docker provides a default bridge network.

You can see it by running:

```powershell
docker network ls
```

You will usually see a network named:

```text
bridge
```

There are two important bridge-network types to understand.

| Default bridge | User-defined bridge |
|---|---|
| Created automatically by Docker | Created by the user |
| Containers can communicate using IP addresses | Containers can communicate using container names |
| Less flexible | More flexible |
| Basic networking | Recommended for most multi-container applications |

Example of creating your own bridge:

```powershell
docker network create app-network
```

**Best practice:** Use a user-defined bridge network when you want multiple containers on one Docker host to communicate.

## 7. Host Network

The host network driver allows a container to share the host's network namespace.

In simple words, the container uses the host's networking directly rather than receiving its own isolated network namespace.

Example:

```powershell
docker run --network host nginx
```

### How does it work?

Normally, you might publish a container port:

```powershell
docker run -p 8080:80 nginx
```

With host networking on supported Linux environments, the container uses the host network directly.

### Important points

- Port publishing with `-p` is not used with host networking.
- Network isolation is reduced.
- Port conflicts can occur if another application is already using the same port.
- Behavior depends on the operating system and Docker environment.

**Windows and Docker Desktop note:** Host networking support depends on Docker Desktop configuration and version. For beginner projects, use bridge networks and port publishing instead of relying on host networking.

## 8. None Network

The `none` network driver disables normal external network connectivity for the container.

Example:

```powershell
docker run -d --name isolated-container --network none alpine sleep 3600
```

The container does not get normal external network connectivity through Docker.

It still has its own loopback interface, but it is not connected to a normal Docker network.

### When is it useful?

- Isolated testing.
- Applications that do not need network access.
- Situations where network connectivity should be restricted.

## 9. Overlay Network

An overlay network connects containers running across multiple Docker hosts.

For example:

```text
          Docker Host A             Docker Host B
        +-------------+           +-------------+
        | Container A |           | Container B |
        +-------------+           +-------------+
               \                       /
                \                     /
                 +-------------------+
                    Overlay Network
```

### Why do we need it?

Suppose an application is running on multiple servers.

You want containers on one server to communicate with containers on another server.

Overlay networking supports this kind of communication.

### When is it used?

- Multi-host container environments.
- Docker Swarm services.
- Distributed applications.

Overlay networks generally require a Swarm setup when created through Docker's built-in overlay driver.

For now, understand the concept. We will focus on bridge networking in our practical exercises.

## 10. Macvlan Network

Macvlan allows a container to appear as a separate device on a physical network by assigning it its own MAC address.

A MAC address is a hardware-level network identifier.

Example concept:

```text
        Physical Network
               |
        +------+------+
        |             |
      Host        Container
                  (Own MAC)
```

### When is it useful?

- Special network requirements.
- Applications that need to appear directly on a physical network.
- Some legacy applications.

Macvlan requires suitable network configuration and is not usually needed for beginner projects.

## 11. Important Docker Network Commands

Let's learn the commands you will use frequently.

### 11.1 List all networks

```powershell
docker network ls
```

Shows all Docker networks.

### 11.2 Create a network

```powershell
docker network create my-network
```

Creates a user-defined bridge network by default.

### 11.3 Inspect a network

```powershell
docker network inspect my-network
```

Shows detailed network information.

### 11.4 Connect a container to a network

```powershell
docker network connect my-network my-container
```

Connects an existing container to a network.

### 11.5 Disconnect a container

```powershell
docker network disconnect my-network my-container
```

Disconnects a container from a network.

### 11.6 Remove a network

```powershell
docker network rm my-network
```

Removes a network if it is not being used by containers.

### 11.7 Remove unused networks

```powershell
docker network prune
```

Removes unused custom networks.

Be careful: this can remove networks you may want to keep for future use.

## 12. Practical Example: Connect Two Containers

Now let's do a practical exercise.

Our goal:

- Create a Docker network.
- Run two containers on that network.
- Allow one container to communicate with the other using its name.

### Step 1: Create a network

```powershell
docker network create practice-network
```

### Step 2: Run an Nginx container

```powershell
docker run -d --name web-server --network practice-network nginx
```

This starts an Nginx container named `web-server`.

Nginx serves a default web page on port 80 inside the container.

### Step 3: Run another container

```powershell
docker run -it --rm --name test-client --network practice-network busybox sh
```

This starts a temporary BusyBox container and opens its shell.

BusyBox is a small Linux-based image containing useful command-line tools.

### Step 4: Test communication

Inside the BusyBox shell, run:

```sh
wget -qO- http://web-server
```

You should receive HTML from the Nginx default page.

This proves that the second container can reach the first container using its name.

### Step 5: Exit the temporary container

```sh
exit
```

Because we used `--rm`, Docker automatically removes the temporary `test-client` container after it exits.

### Step 6: Stop and remove Nginx

Back in your normal terminal:

```powershell
docker stop web-server
docker rm web-server
```

### Step 7: Remove the network

```powershell
docker network rm practice-network
```

## 13. What Is Port Mapping?

Port mapping allows you to access an application running inside a container through a port on your host computer.

Example:

```powershell
docker run -d --name my-nginx -p 8080:80 nginx
```

Let's understand:

```text
Your Computer                 Container
+-------------+               +-------------+
| Port 8080   | ------------> | Port 80     |
+-------------+               +-------------+
```

- `8080` = Port on your computer.
- `80` = Port inside the container.

Now open:

```text
http://localhost:8080
```

You should see the Nginx welcome page.

### Why do we need port mapping?

Containers normally have their own network environment.

Port mapping creates a way for traffic from a host port to reach a container port.

### Another example

```powershell
docker run -d --name backend -p 5000:5000 my-backend
```

Your application can now be reached through:

```text
http://localhost:5000
```

Assuming the application listens on port 5000 inside the container.

## 14. Very Important: localhost Inside a Container

This is one of the most confusing Docker networking topics for beginners.

Let's understand it carefully.

Suppose you have two containers:

```text
Frontend Container
Backend Container
```

If you write this inside the frontend container:

```text
http://localhost:5000
```

It means:

Connect to port 5000 inside the frontend container itself.

It does not mean connect to the backend container.

Why?

Because every container has its own network environment.

### Correct approach

If both containers are connected to the same user-defined bridge network, use the backend container name:

```text
http://backend:5000
```

Example:

```powershell
docker network create app-network
```

Run backend:

```powershell
docker run -d --name backend --network app-network my-backend
```

Run frontend:

```powershell
docker run -d --name frontend --network app-network my-frontend
```

The frontend container can use:

```text
http://backend:5000
```

### Important difference: Browser vs container

There is another important detail.

Suppose your frontend is a website opened in your computer's browser.

Your browser is not running inside the frontend container.

Therefore, JavaScript running in the browser generally cannot resolve Docker service names such as:

```text
http://backend:5000
```

That name works for containers on the same Docker network.

For browser-side requests, use a host-accessible address, such as:

```text
http://localhost:5000
```

when the backend port is published, or configure a reverse proxy to route requests to the backend.

This distinction is very important when building full-stack applications.

## 15. How Frontend, Backend, and Database Communicate

Consider this application:

```text
                  User Browser
                       |
                       v
                 Frontend Access
                       |
                       v
               Frontend Container
                       |
                       v
                 Backend Container
                       |
                       v
                Database Container
```

In a typical setup:

1. The browser accesses the frontend through a published host port.
2. The browser sends API requests to a host-accessible backend URL or a reverse proxy.
3. The backend connects to the database using the database service name on a shared Docker network.

For example:

```text
Frontend URL:
http://localhost:8080

Backend URL:
http://localhost:5000

Database hostname inside the Docker network:
database
```

The backend might use a database connection string like:

```text
mongodb://database:27017/my_database
```

This assumes the database service is named `database` and listens on port `27017`.

**Remember:** Containers should use Docker network names for container-to-container communication. Applications running in your browser need addresses accessible from the browser.

## 16. Docker Networking Best Practices

1. Use user-defined bridge networks for applications running on one Docker host.
2. Avoid depending on fixed container IP addresses.
3. Use container names or service names for container-to-container communication.
4. Publish only the ports that need to be accessible from outside.
5. Do not assume `localhost` inside one container points to another container.
6. Keep databases on private application networks when possible.
7. Avoid using host networking unless you specifically need it.
8. Remove unused networks when they are no longer required.
9. Use network separation when different application components should not communicate directly.

## 17. Quick Revision

| Concept | Meaning |
|---|---|
| Docker Networking | Allows containers to communicate |
| Bridge | Connects containers on one Docker host |
| User-defined bridge | Custom bridge with container-name DNS resolution |
| Host | Shares the host network namespace |
| None | Disables normal external networking |
| Overlay | Connects containers across Docker hosts |
| Macvlan | Gives containers their own MAC identity on a network |
| Port mapping | Makes a container port accessible through a host port |
| `docker network ls` | Lists networks |
| `docker network create` | Creates a network |
| `docker network inspect` | Displays network details |
| `docker network connect` | Connects a container to a network |
| `docker network disconnect` | Disconnects a container |
| `localhost` | Refers to the current network environment |

## 18. Practice Questions

Try answering these questions yourself:

1. What is Docker Networking?
2. Why do we need Docker networks?
3. What is a bridge network?
4. What is the difference between the default bridge and a user-defined bridge?
5. What is host networking?
6. What is the purpose of the none network?
7. What is an overlay network?
8. What is port mapping?
9. What does `-p 8080:80` mean?
10. Why should we avoid using fixed container IP addresses?
11. What does localhost mean inside a container?
12. How can one container communicate with another container using its name?
13. Can browser JavaScript directly use a Docker container's service name?
14. What is the difference between a container port and a host port?

## 19. Interview Questions With Answers

**Q1. What is Docker Networking?**

Answer: Docker Networking allows containers to communicate with other containers, the host machine, and external networks.

**Q2. What is a bridge network?**

Answer: A bridge network is a private network that connects containers running on the same Docker host.

**Q3. What is the difference between the default bridge and a user-defined bridge?**

Answer: A user-defined bridge supports automatic container-name DNS resolution and provides more flexible network management. The default bridge does not provide the same automatic name-based discovery.

**Q4. What is port mapping in Docker?**

Answer: Port mapping connects a port on the host machine to a port inside a container, allowing external access to the container application.

**Q5. What does `-p 8080:80` mean?**

Answer: It maps host port 8080 to container port 80.

**Q6. How do containers communicate with each other?**

Answer: Containers connected to the same user-defined Docker network can communicate using their container names or network aliases.

**Q7. What is the purpose of the none network?**

Answer: It isolates a container from normal external Docker networking.

**Q8. What is an overlay network?**

Answer: An overlay network enables communication between containers across multiple Docker hosts.

**Q9. Why should we avoid fixed container IP addresses?**

Answer: Container IP addresses can change when containers are recreated. Container names or service names provide more stable ways to identify services.

**Q10. What does localhost mean inside a container?**

Answer: It refers to the container's own network environment, not another container or the host machine.

---

## 20. Practical Assignment

Create a small Docker networking setup yourself.

Your tasks:

1. Create a network named `my-practice-network`.
2. Start an Nginx container named `my-web`.
3. Connect it to your custom network.
4. Start a BusyBox container on the same network.
5. Test communication using `http://my-web`.
6. Inspect the network.
7. Exit BusyBox.
8. Stop and remove Nginx.
9. Remove the network.

Useful commands:

```powershell
docker network create my-practice-network

docker run -d --name my-web --network my-practice-network nginx

docker network inspect my-practice-network

docker run -it --rm --network my-practice-network busybox sh
```

Inside BusyBox:

```sh
wget -qO- http://my-web
exit
```

Back in PowerShell:

```powershell
docker stop my-web

docker rm my-web

docker network rm my-practice-network
```

---

## Final Understanding

After completing this chapter, you should understand:

- What Docker Networking is.
- Why containers need networks.
- The main Docker network types.
- How to create and inspect networks.
- How containers communicate using names.
- How port mapping works.
- Why localhost behaves differently inside containers.
- How frontend, backend, and database containers communicate.

**Next Chapter: 07 — Docker Volumes and Data Persistence**

We will learn how to save data permanently, why container data can disappear, and how to use volumes to protect important application data.