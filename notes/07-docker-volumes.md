# 07. Docker Volumes: How to Save Data Permanently

## 1. What Is Data Persistence?

First, let's understand the meaning of data persistence.

Data persistence means keeping data safe even when an application or container stops, restarts, or is removed.

For example, imagine you have an online shopping application.

Users can:
- Create accounts.
- Place orders.
- Save addresses.
- Make payments.

All this information is important and should not disappear when the application restarts.

This is why we need data persistence.

**In simple words:**

Data persistence means saving data so that it remains available even after a container is removed or recreated.

## 2. Why Do We Need Docker Volumes?

Let's understand with an example.

Suppose you run a database container:

```powershell
docker run -d --name my-database mongo
```

Your database stores information inside the container's writable filesystem.

Now imagine you remove that container:

```powershell
docker rm -f my-database
```

The container is removed, including its writable filesystem.

If your database files were stored only there, you can lose that data.

What if you create a new container?

```powershell
docker run -d --name my-database mongo
```

This is a new container. It does not automatically contain the previous container's data.

**Solution: Docker Volumes.**

Volumes allow important data to be stored outside the container's writable filesystem.

Even if you remove the container, the volume can remain.

## 3. What Is a Docker Volume?

A Docker volume is a storage area managed by Docker.

It allows containers to save and access data separately from their own writable filesystem.

Think of it like this:

- Container = A temporary workspace.
- Volume = A separate storage box.
- Container can be removed.
- Storage box can remain safe.

### Simple diagram

```text
          Docker Host
               |
       +---------------+
       |   Container   |
       |               |
       |   Database    |
       +-------+-------+
               |
               v
       +---------------+
       | Docker Volume |
       |               |
       |  Saved Data   |
       +---------------+
```

The database writes its files to the volume instead of keeping them only in the container's writable layer.

When the container is removed, the volume can still hold the data.

## 4. Types of Docker Storage

Docker commonly uses three storage approaches:

1. Volumes
2. Bind mounts
3. tmpfs mounts

Let's understand each one.

## 5. Docker Volumes

<badge color="success">Recommended for persistent application data</badge>

A Docker volume is managed by Docker.

Docker decides where the volume's data is stored on the host.

You do not need to manually manage its storage directory.

### Step 1: Create a volume

```powershell
docker volume create my-volume
```

This creates a volume named `my-volume`.

### Step 2: List all volumes

```powershell
docker volume ls
```

You should see your new volume in the list.

### Step 3: Inspect the volume

```powershell
docker volume inspect my-volume
```

This shows information about the volume, including its name and mountpoint.

The mountpoint is the storage location used by Docker. On Docker Desktop, this location may be inside Docker's Linux environment rather than a normal Windows folder.

### Step 4: Use the volume in a container

```powershell
docker run -d --name my-container -v my-volume:/app/data nginx
```

Let's understand:

- `my-volume` = Name of the volume.
- `/app/data` = Directory inside the container.
- `nginx` = Image used to create the container.

Docker mounts the volume at `/app/data` inside the container.

Any data written to that directory is stored in the volume.

### Step 5: Remove the container

```powershell
docker rm -f my-container
```

The container is removed, but the named volume remains.

Check:

```powershell
docker volume ls
```

You should still see `my-volume`.

### Step 6: Remove the volume

```powershell
docker volume rm my-volume
```

**Warning:** Removing a volume deletes the data stored in it. Do not remove a volume if you still need its data.

## 6. Bind Mounts

A bind mount connects a specific folder or file on your computer to a location inside a container.

Unlike a Docker volume, you choose the host path.

### Example

Suppose your computer has this folder:

```text
E:\MyProject
```

You want to access it inside a container at:

```text
/app
```

You can run:

```powershell
docker run -d --name my-app -v "E:\MyProject:/app" nginx
```

Now:

- Host folder = `E:\MyProject`
- Container folder = `/app`

Changes made to the mounted files are visible through the mount on both sides.

### Why are bind mounts useful?

They are especially useful during development.

Imagine you are writing code on your computer.

Without a bind mount, you might need to rebuild your Docker image every time you change a source file.

With a bind mount, your container can access the updated files directly.

### Simple diagram

```text
        Your Computer
        +-------------+
        | E:\MyProject|
        |             |
        |  index.html |
        +------+------+
               |
               | Bind Mount
               |
               v
        +-------------+
        |  Container  |
        |             |
        |    /app     |
        |             |
        |  index.html |
        +-------------+
```

### Important points

- You choose the host folder.
- Changes can be shared between host and container.
- The host folder must be available.
- Bind mounts can expose host files to the container, so mount only the folders the application needs.

## 7. Volumes vs Bind Mounts

This is a very important difference.

| Docker Volume | Bind Mount |
|---|---|
| Managed by Docker | Managed using a host path |
| Docker chooses the storage location | You choose the host location |
| Good for databases and persistent application data | Good for development and sharing project files |
| Easier to manage through Docker commands | Depends on the host folder structure |
| Can remain after container removal | Host files remain at their original location |

**Simple rule:**

- Use volumes for persistent data such as database files.
- Use bind mounts when you want a container to access files from a particular folder on your computer.

## 8. tmpfs Mounts

A tmpfs mount stores data in memory instead of normal persistent storage.

It is temporary.

When the container stops or the host shuts down, the data does not remain available.

Example on supported Linux environments:

```powershell
docker run -d --name temporary-container --tmpfs /app/temp nginx
```

Here, `/app/temp` is mounted as temporary memory-backed storage.

### When is tmpfs useful?

- Temporary files.
- Data that does not need to survive container shutdown.
- Some security-sensitive temporary operations.

### Important points

- Data is not stored as a persistent Docker volume.
- It is generally faster for suitable temporary data.
- Available behavior and support depend on the platform.

## 9. Volume vs Bind Mount vs tmpfs

| Feature | Volume | Bind Mount | tmpfs |
|---|---|---|---|
| Storage | Docker-managed storage | Host folder or file | Memory |
| Persistent after container removal | Yes, unless deleted | Host files remain | No |
| Host path chosen by user | No | Yes | No |
| Common use | Database data | Development files | Temporary data |

## 10. Important Docker Volume Commands

Let's understand the commands you will use regularly.

### 10.1 Create a volume

```powershell
docker volume create my-volume
```

Creates a named volume.

### 10.2 List volumes

```powershell
docker volume ls
```

Shows all Docker volumes.

### 10.3 Inspect a volume

```powershell
docker volume inspect my-volume
```

Shows volume details.

### 10.4 Remove a volume

```powershell
docker volume rm my-volume
```

Removes a volume that is not currently in use.

### 10.5 Remove unused volumes

```powershell
docker volume prune
```

Removes unused anonymous local volumes by default.

To include unused named volumes too:

```powershell
docker volume prune -a
```

**Be careful:** These commands can permanently delete data. Inspect your volumes before pruning.

### 10.6 Show disk usage

```powershell
docker system df -v
```

Shows Docker disk usage, including storage information that can help you understand how much space Docker is using.

## 11. Practical Example: Save Data Using a Volume

Now let's perform a simple exercise.

Our goal:

1. Create a volume.
2. Store a file inside a container using that volume.
3. Remove the container.
4. Create another container using the same volume.
5. Confirm that the file is still available.

We will use the lightweight Alpine Linux image.

### Step 1: Create a volume

```powershell
docker volume create practice-volume
```

### Step 2: Create a file inside the mounted volume

```powershell
docker run --name first-container -v practice-volume:/data alpine sh -c "echo Hello Docker Volumes > /data/message.txt"
```

What happens here?

- Docker creates a container.
- The volume is mounted at `/data`.
- A file named `message.txt` is created.
- The file is saved inside the volume.

The container then exits.

### Step 3: Check the container

```powershell
docker ps -a
```

You should see `first-container` with an exited status.

### Step 4: Remove the container

```powershell
docker rm first-container
```

The container is removed.

But the volume remains.

### Step 5: Create another container using the same volume

```powershell
docker run --rm -v practice-volume:/data alpine cat /data/message.txt
```

Expected output:

```text
Hello Docker Volumes
```

Excellent!

We removed the first container, created another container, and still accessed the original file.

This proves that the volume stores data independently of the container's writable filesystem.

### Step 6: Remove the volume after testing

```powershell
docker volume rm practice-volume
```

Only run this after you have finished testing and no longer need the saved data.

## 12. Practical Example: Bind Mount

Now let's understand how to share a folder from your computer with a container.

### Step 1: Create a folder

In PowerShell:

```powershell
mkdir E:\docker-bind-practice
```

### Step 2: Create a file

```powershell
Set-Content E:\docker-bind-practice\hello.txt "Hello from my computer"
```

### Step 3: Start a container with a bind mount

```powershell
docker run --rm -v "E:\docker-bind-practice:/data" alpine cat /data/hello.txt
```

Expected output:

```text
Hello from my computer
```

The container reads the file directly from your computer's folder.

### Step 4: Change the file on your computer

```powershell
Set-Content E:\docker-bind-practice\hello.txt "File updated successfully"
```

Run the Docker command again:

```powershell
docker run --rm -v "E:\docker-bind-practice:/data" alpine cat /data/hello.txt
```

Expected output:

```text
File updated successfully
```

This shows how bind mounts share files between your computer and a container.

## 13. What Happens to Data When a Container Is Removed?

Let's understand the behavior clearly.

| Storage location | What happens after container removal? |
|---|---|
| Container writable filesystem | Removed with the container |
| Named Docker volume | Remains unless explicitly deleted |
| Bind-mounted host folder | Remains on the host |
| tmpfs mount | Temporary data is not retained |

This is why important database files should not be stored only in a container's writable filesystem.

## 14. Docker Volumes With Databases

Let's consider MongoDB.

A MongoDB container commonly stores its database files in:

```text
/data/db
```

We can mount a named volume at that location.

### Run MongoDB with a volume

```powershell
docker volume create mongo-data
```

Then:

```powershell
docker run -d --name my-mongo -p 27017:27017 -v mongo-data:/data/db mongo
```

What happens?

- Docker starts MongoDB.
- The `mongo-data` volume is mounted at `/data/db`.
- MongoDB stores its database files there.
- The volume can preserve those files if the container is removed.

### Remove the container

```powershell
docker rm -f my-mongo
```

The named volume remains.

### Start a new container with the same volume

```powershell
docker run -d --name my-mongo -p 27017:27017 -v mongo-data:/data/db mongo
```

The new MongoDB container can use the data stored in the existing volume.

**Important:** This example uses the image's default configuration and assumes the MongoDB image version is compatible with the existing data files. For important databases, use backups and follow the database's upgrade procedure.

## 15. Volumes in Docker Compose

You can also create and use volumes in Docker Compose.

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

Let's understand:

```yaml
volumes:
  - mongo-data:/data/db
```

This mounts the named volume `mongo-data` inside the container at `/data/db`.

At the bottom:

```yaml
volumes:
  mongo-data:
```

This declares the named volume that Compose manages for the application.

When you start the application:

```powershell
docker compose up -d
```

Compose creates the volume if it does not already exist.

### Important: docker compose down

Run:

```powershell
docker compose down
```

This removes the Compose containers and networks, but named volumes are preserved by default.

However:

```powershell
docker compose down -v
```

Also removes the Compose-managed named volumes and attached anonymous volumes.

**Warning:** Removing volumes can delete database data permanently. Never use `-v` unless you are sure you no longer need that data.

## 16. Docker Volume Best Practices

1. Use named volumes for important persistent application data.
2. Use bind mounts for development when you need to share local project files.
3. Avoid storing important database data only in a container's writable filesystem.
4. Do not remove volumes without checking what data they contain.
5. Back up important database volumes regularly.
6. Use the correct container directory for each database's data.
7. Keep database volumes separate from application source-code folders.
8. Understand the difference between `docker compose down` and `docker compose down -v`.
9. Avoid sharing sensitive host folders with containers unnecessarily.
10. Remember that a volume is not a backup. If the volume is deleted or corrupted, the data may be lost.

## 17. Quick Revision

| Concept | Meaning |
|---|---|
| Data persistence | Keeping data after application or container changes |
| Docker Volume | Docker-managed storage |
| Named Volume | A volume with a user-defined name |
| Anonymous Volume | A volume created without an explicit name |
| Bind Mount | Connects a host file or folder to a container |
| tmpfs | Temporary memory-backed storage |
| `docker volume create` | Creates a volume |
| `docker volume ls` | Lists volumes |
| `docker volume inspect` | Shows volume details |
| `docker volume rm` | Removes a volume |
| `docker volume prune` | Removes unused anonymous volumes by default |
| `-v` | Mounts a volume or bind mount using the `-v` syntax |
| `--mount` | Another, more explicit way to specify a mount |

## 18. Practice Questions

Try answering these questions yourself:

1. What is data persistence?
2. Why do we need Docker volumes?
3. What happens to files stored only in a container's writable filesystem when the container is removed?
4. What is a Docker volume?
5. What is the difference between a named volume and an anonymous volume?
6. What is a bind mount?
7. What is the difference between a volume and a bind mount?
8. What is a tmpfs mount?
9. Which storage approach is commonly used for database data?
10. How do you create a Docker volume?
11. How can you inspect a Docker volume?
12. Does removing a container automatically remove its named volume?
13. What is the difference between `docker compose down` and `docker compose down -v`?
14. Why is a Docker volume not the same as a backup?

## 19. Interview Questions With Answers

**Q1. What is a Docker volume?**

Answer: A Docker volume is Docker-managed storage that allows containers to store data separately from their writable filesystem.

**Q2. Why do we use Docker volumes?**

Answer: We use Docker volumes to preserve important data even when containers are removed or recreated.

**Q3. What is the difference between a volume and a bind mount?**

Answer: Docker manages the storage location of a volume, while a bind mount connects a specific host file or directory to a container.

**Q4. What is a tmpfs mount?**

Answer: A tmpfs mount stores temporary data in memory instead of persistent storage.

**Q5. Does removing a container delete its named volume?**

Answer: No. Removing a container normally leaves its named volume intact unless the volume is explicitly removed or another volume-removal operation is used.

**Q6. How do you create a Docker volume?**

Answer:

```powershell
docker volume create my-volume
```

**Q7. How do you mount a volume inside a container?**

Answer:

```powershell
docker run -v my-volume:/app/data nginx
```

**Q8. What is the purpose of docker volume inspect?**

Answer: It displays detailed information about a Docker volume.

**Q9. Why are volumes useful for databases?**

Answer: Database files need to remain available when containers restart or are replaced. Volumes provide storage that can exist independently of a container.

**Q10. Does docker compose down delete named volumes?**

Answer: No. Named volumes are preserved by default. Use `docker compose down -v` to remove the Compose-managed volumes as well.

---

## 20. Practical Assignment

Now create your own volume practice setup.

Your tasks:

1. Create a volume named `my-practice-volume`.
2. Run an Alpine container using that volume.
3. Create a file named `student.txt` inside the mounted directory.
4. Remove the first container.
5. Start another container using the same volume.
6. Read the file.
7. Confirm that the original content is still available.
8. Inspect the volume.
9. Remove the volume after finishing the exercise.

Useful commands:

```powershell
docker volume create my-practice-volume

docker run --name first-test -v my-practice-volume:/data alpine sh -c "echo I am learning Docker Volumes > /data/student.txt"

docker rm first-test

docker run --rm -v my-practice-volume:/data alpine cat /data/student.txt

docker volume inspect my-practice-volume

docker volume rm my-practice-volume
```

Expected output:

```text
I am learning Docker Volumes
```

---

## Final Understanding

After completing this chapter, you should understand:

- What data persistence means.
- Why container data can disappear.
- How Docker volumes protect important data.
- The difference between volumes, bind mounts, and tmpfs.
- How to create, inspect, and remove volumes.
- How to store database data using volumes.
- How Docker Compose manages volumes.
- Why backups are still necessary.

**Next Chapter: 08 — Docker Compose**

In the next chapter, we will learn how to run multiple containers together using a single YAML configuration file instead of manually running many Docker commands.