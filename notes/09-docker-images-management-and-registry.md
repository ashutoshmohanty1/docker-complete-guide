# 09. Docker Image Management and Docker Registry

## 1. What Is Docker Image Management?

First, let's understand Docker images.

A Docker image is a package that contains everything required to create and run a container.

For example, you can create a Docker image for:
- A Node.js application.
- A React application.
- A Python application.
- A MongoDB database.

After creating an image, you may need to:
- Give it a proper name.
- Create different versions.
- Share it with other developers.
- Upload it to Docker Hub.
- Download it on another computer.
- Remove old images.

All these activities come under Docker image management.

**In simple words:**

Docker image management means creating, naming, organizing, sharing, downloading, and deleting Docker images.

## 2. What Is a Docker Registry?

A Docker Registry is a storage system where Docker images are stored and distributed.

Think of it like Google Drive, but instead of storing documents and photos, it stores Docker images.

For example:

1. You create a Docker image on your computer.
2. You upload it to a Docker Registry.
3. Another developer downloads that image.
4. They use it to create a container.

### Simple diagram

```text
       Developer 1
           |
           |
     Creates Image
           |
           v
     Docker Image
           |
           |
      Push Image
           |
           v
    Docker Registry
           |
           |
      Pull Image
           |
           v
       Developer 2
           |
           |
      Runs Container
```

**Important:** A registry stores Docker images. It does not store your complete source-code project automatically.

## 3. What Is Docker Hub?

<badge color="success">Most commonly used registry for beginners</badge>

Docker Hub is a cloud-based service provided by Docker for storing and sharing container images.

Website:

https://hub.docker.com/

Developers use Docker Hub to:
- Upload their own images.
- Download images created by others.
- Share application images.
- Find official images such as Node.js, Python, MongoDB, and Nginx.

### Example

Suppose you want to use Node.js.

You don't need to create a Node.js image yourself.

You can download the existing image:

```powershell
docker pull node
```

Docker downloads the Node.js image from the configured registry, which is Docker Hub by default.

Then you can create a container:

```powershell
docker run -it node
```

That's it!

## 4. Difference Between Docker Registry and Docker Hub

These two terms are related, but they are not the same.

| Docker Registry | Docker Hub |
|---|---|
| General system for storing and distributing images | A specific registry service |
| Can be public or private | Provides public and private repositories |
| Can be self-hosted | Hosted by Docker |
| Different registry implementations exist | Docker's registry platform |

**Remember:**

Docker Registry is the general concept.

Docker Hub is one example of a Docker Registry.

Other registry services include:

- GitHub Container Registry (GHCR).
- Amazon Elastic Container Registry (ECR).
- Google Artifact Registry.
- Azure Container Registry (ACR).

## 5. What Is a Docker Repository?

A Docker repository is a collection of related Docker images, usually organized under a particular name.

For example:

```text
ashu/food-ordering-backend
```

Here:

- `ashu` = Docker Hub username or namespace.
- `food-ordering-backend` = Repository name.

A repository can contain multiple image versions using different tags.

Example:

```text
ashu/food-ordering-backend:v1
ashu/food-ordering-backend:v2
ashu/food-ordering-backend:latest
```

These are different tagged versions or references to images in the same repository.

## 6. What Is a Docker Image Tag?

A tag is a label used to identify a particular version or variant of an image.

For example:

```text
node:22-alpine
```

Here:

- `node` = Image name.
- `22-alpine` = Image tag.

Another example:

```text
nginx:latest
```

Here, `latest` is the tag.

### Why do we need tags?

Imagine you update your application several times.

You can maintain different image versions:

```text
my-app:v1
my-app:v2
my-app:v3
```

This helps you identify which version you want to use.

### Important: What does latest mean?

Many beginners think `latest` always means the newest version.

That is not guaranteed.

`latest` is simply a tag name. It points to whichever image was assigned that tag.

For example:

```powershell
docker pull node:latest
```

Downloads the image referenced by the `latest` tag.

For production applications, using a specific version tag or image digest is generally safer than depending on `latest`.

## 7. Important Docker Image Commands

Let's learn the commands you will use regularly.

### 7.1 List all local images

```powershell
docker images
```

Displays images available on your computer.

Another way:

```powershell
docker image ls
```

### 7.2 Download an image

```powershell
docker pull nginx
```

Downloads the Nginx image.

To download a particular version:

```powershell
docker pull nginx:alpine
```

### 7.3 Inspect an image

```powershell
docker image inspect nginx
```

Displays detailed information about an image.

### 7.4 Remove an image

```powershell
docker rmi nginx
```

Removes the local image if it is not being used by a container.

### 7.5 Remove unused images

```powershell
docker image prune
```

Removes dangling images by default.

To remove all unused images:

```powershell
docker image prune -a
```

Be careful: This may remove images that you want to keep for future use.

### 7.6 Check Docker disk usage

```powershell
docker system df
```

Shows how much disk space Docker is using.

## 8. What Is Docker Login?

Before uploading your own images to Docker Hub, you need to authenticate.

Authentication means proving your identity to Docker Hub.

First, create an account:

https://hub.docker.com/

Then open your terminal and run:

```powershell
docker login
```

Docker will ask you to authenticate.

Follow the instructions shown in the terminal.

You can also authenticate using a Docker Hub personal access token instead of your account password.

**Security note:** Never share your password or access token, and never save it in a public GitHub repository.

## 9. What Is Docker Tag?

The `docker tag` command creates another name or reference for an existing local image.

This is useful when preparing an image for uploading to Docker Hub.

### Example

Suppose you have this image:

```text
food-backend
```

You want to upload it to Docker Hub under your username.

Your repository name will be:

```text
your-username/food-backend
```

Run:

```powershell
docker tag food-backend your-username/food-backend:v1
```

Let's understand:

```text
docker tag SOURCE_IMAGE TARGET_IMAGE
```

- Source image = Existing local image.
- Target image = New image name and tag.

**Important:** `docker tag` does not rebuild or copy all image data into a completely new image. It creates another reference to the same underlying image.

## 10. What Is Docker Push?

The `docker push` command uploads a local image to a registry.

For example:

```powershell
docker push your-username/food-backend:v1
```

This uploads the tagged image to your Docker Hub repository.

### How does it work?

```text
      Your Computer
           |
           |
      Local Image
           |
           |
       docker push
           |
           v
       Docker Hub
           |
           |
      Image Uploaded
```

Before pushing:

1. Create a Docker Hub account.
2. Create a repository or use a repository name that Docker Hub allows to be created through the push workflow.
3. Log in to Docker Hub.
4. Tag your image with your Docker Hub username and repository name.
5. Push the image.

## 11. What Is Docker Pull?

The `docker pull` command downloads an image from a registry.

Example:

```powershell
docker pull your-username/food-backend:v1
```

This downloads the image to your computer.

After downloading, you can run it:

```powershell
docker run -d -p 5000:5000 your-username/food-backend:v1
```

Assuming the application listens on port 5000 inside the container.

### Difference between push and pull

| Command | Meaning |
|---|---|
| `docker push` | Uploads an image |
| `docker pull` | Downloads an image |

Easy way to remember:

- Push = Send.
- Pull = Receive.

## 12. Complete Practical Example: Upload an Image to Docker Hub

Now let's perform a complete practical exercise.

Our goal:

1. Create a Docker image.
2. Tag the image.
3. Log in to Docker Hub.
4. Upload the image.
5. Download the image.
6. Run the downloaded image.

### Step 1: Create a project folder

```powershell
mkdir docker-hub-practice
cd docker-hub-practice
```

### Step 2: Create an HTML file

Create:

```text
index.html
```

Add:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Docker Hub Practice</title>
</head>
<body>
    <h1>Hello Docker!</h1>
    <p>This image is uploaded to Docker Hub.</p>
</body>
</html>
```

### Step 3: Create a Dockerfile

Create a file named:

```text
Dockerfile
```

Add:

```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

### Step 4: Build the image

```powershell
docker build -t docker-hub-practice .
```

This creates a Docker image named `docker-hub-practice`.

Check:

```powershell
docker images
```

### Step 5: Test the image locally

```powershell
docker run -d --name test-container -p 8080:80 docker-hub-practice
```

Open:

```text
http://localhost:8080
```

You should see your HTML page.

After testing, stop and remove the container:

```powershell
docker rm -f test-container
```

### Step 6: Log in to Docker Hub

```powershell
docker login
```

Complete the authentication process.

### Step 7: Tag your image

Replace `your-username` with your actual Docker Hub username.

```powershell
docker tag docker-hub-practice your-username/docker-hub-practice:v1
```

### Step 8: Push your image

```powershell
docker push your-username/docker-hub-practice:v1
```

Wait until the upload completes.

Your image should now be available in your Docker Hub repository.

### Step 9: Verify on Docker Hub

Open:

https://hub.docker.com/

Go to your repositories.

You should find:

```text
docker-hub-practice
```

Open it and check the uploaded image tag.

### Step 10: Test downloading the image

To properly test downloading, remove your local image references first.

```powershell
docker rmi your-username/docker-hub-practice:v1

docker rmi docker-hub-practice
```

If Docker reports that the image is still being used, check for remaining containers before removing it.

Now download it again:

```powershell
docker pull your-username/docker-hub-practice:v1
```

### Step 11: Run the downloaded image

```powershell
docker run -d --name downloaded-container -p 8080:80 your-username/docker-hub-practice:v1
```

Open:

```text
http://localhost:8080
```

Your website should work again.

This proves that you successfully uploaded and downloaded a Docker image.

### Step 12: Clean up

```powershell
docker rm -f downloaded-container

docker rmi your-username/docker-hub-practice:v1
```

You can keep the image on Docker Hub for future use.

## 13. What Is a Private Docker Repository?

Docker Hub repositories can be public or private.

### Public Repository

Anyone can discover and pull the image.

Example:

```text
username/my-public-app:v1
```

### Private Repository

Only users with the required permissions can access the image.

Example:

```text
username/my-private-app:v1
```

### Difference

| Public Repository | Private Repository |
|---|---|
| Publicly accessible | Access is restricted |
| Anyone can pull it | Authorized users can pull it |
| Useful for open-source images | Useful for private applications |

**Important:** Publicly sharing an image does not automatically make your source code available. However, files included in the image can be inspected by people who can access it. Never put secrets inside an image.

## 14. What Is GitHub Container Registry (GHCR)?

GitHub Container Registry is a service provided by GitHub for storing and sharing container images.

Website:

https://github.com/

It allows developers to store Docker images alongside their GitHub development workflow.

Example image name:

```text
ghcr.io/username/my-app:v1
```

Here:

- `ghcr.io` = GitHub Container Registry.
- `username` = GitHub username or organization.
- `my-app` = Image/package name.
- `v1` = Image tag.

### Docker Hub vs GHCR

| Docker Hub | GitHub Container Registry |
|---|---|
| Provided by Docker | Provided by GitHub |
| Uses Docker Hub repositories | Uses GitHub packages |
| Popular for discovering public images | Useful alongside GitHub projects |
| Supports public and private repositories | Supports public and private packages |

You can use either service to store and share Docker images.

## 15. What Is an Image Digest?

An image digest is a unique content-based identifier for an image or manifest.

Example:

```text
sha256:abcdef1234567890...
```

Unlike a tag, which can be moved to point to another image, a digest identifies specific image content.

### Tag vs Digest

| Tag | Digest |
|---|---|
| Human-readable label | Content-based identifier |
| Can be changed to point to another image | Identifies specific content |
| Useful for version naming | Useful for precise image identification |

For example:

```powershell
docker pull nginx:alpine
```

Uses a tag.

Whereas:

```powershell
docker pull nginx@sha256:YOUR_DIGEST
```

Uses a digest.

Replace `YOUR_DIGEST` with a real digest obtained from the registry.

## 16. What Is a Multi-Architecture Docker Image?

Different computers can use different processor architectures.

For example:

- AMD64 — Commonly used by Intel and AMD desktop/server processors.
- ARM64 — Commonly used by many ARM-based computers and servers.

A multi-architecture image supports multiple architectures through a shared image reference.

Docker can select a compatible image variant for the platform.

For example:

```powershell
docker pull nginx
```

Docker normally selects a compatible platform variant when one is available.

### Why is this useful?

Suppose:

- Developer A uses an Intel computer.
- Developer B uses an ARM-based computer.

A suitable multi-architecture image can work on both without requiring each developer to manually find a different image name.

## 17. Docker Image Management Best Practices

1. Use meaningful image names.
2. Use version tags such as `v1`, `v2`, and `v3`.
3. Avoid depending on the `latest` tag for production deployments.
4. Remove unused images to save disk space.
5. Never store passwords or API keys inside Docker images.
6. Use private repositories for images that should not be publicly accessible.
7. Use image digests when exact image identity matters.
8. Use trusted base images.
9. Keep your images reasonably small.
10. Use a `.dockerignore` file to exclude unnecessary files from build contexts.
11. Avoid pushing test images or unnecessary versions to production repositories.
12. Keep track of the image version used by each application.

## 18. Quick Revision

| Concept | Meaning |
|---|---|
| Image Management | Managing Docker images |
| Docker Registry | System for storing and distributing images |
| Docker Hub | Docker's hosted image registry |
| Repository | Collection of related images |
| Tag | Label used to identify an image version |
| Push | Upload an image |
| Pull | Download an image |
| Login | Authenticate with a registry |
| Digest | Content-based image identifier |
| GHCR | GitHub Container Registry |
| Public Repository | Image repository accessible publicly |
| Private Repository | Image repository with restricted access |
| Multi-Architecture Image | Image supporting multiple processor architectures |

## 19. Important Docker Image Commands

| Command | Purpose |
|---|---|
| `docker images` | List images |
| `docker pull nginx` | Download an image |
| `docker build -t my-app .` | Build an image |
| `docker image inspect my-app` | Inspect an image |
| `docker tag my-app user/my-app:v1` | Tag an image |
| `docker login` | Log in to a registry |
| `docker push user/my-app:v1` | Upload an image |
| `docker rmi my-app` | Remove an image |
| `docker image prune` | Remove dangling images |
| `docker system df` | Show Docker disk usage |

## 20. Practice Questions

Try answering these questions yourself:

1. What is Docker Image Management?
2. What is a Docker Registry?
3. What is Docker Hub?
4. What is the difference between Docker Hub and Docker Registry?
5. What is a Docker repository?
6. What is an image tag?
7. What does the `latest` tag mean?
8. What is the purpose of `docker login`?
9. What does `docker tag` do?
10. What is the difference between `docker push` and `docker pull`?
11. What is the difference between public and private repositories?
12. What is GitHub Container Registry?
13. What is an image digest?
14. What is a multi-architecture image?
15. Why should we avoid putting passwords inside Docker images?

## 21. Interview Questions With Answers

**Q1. What is Docker Hub?**

Answer: Docker Hub is a cloud-based platform provided by Docker for storing, sharing, and downloading container images.

**Q2. What is a Docker Registry?**

Answer: A Docker Registry is a system used to store and distribute Docker images.

**Q3. What is the difference between a Docker Registry and Docker Hub?**

Answer: A Docker Registry is a general image-storage and distribution system. Docker Hub is a specific hosted registry service.

**Q4. What is a Docker image tag?**

Answer: A tag is a label used to identify an image version or variant.

**Q5. What does docker push do?**

Answer: It uploads a local Docker image to a registry.

**Q6. What does docker pull do?**

Answer: It downloads a Docker image from a registry to the local computer.

**Q7. What is the purpose of docker tag?**

Answer: It creates another reference for an existing image, usually to prepare it for uploading to a registry.

**Q8. What is the difference between an image and a repository?**

Answer: An image is a package used to create containers. A repository is a collection of related image versions organized under a name.

**Q9. What is the difference between a tag and a digest?**

Answer: A tag is a movable name for an image, while a digest identifies specific image content.

**Q10. What is GitHub Container Registry?**

Answer: GHCR is GitHub's service for storing and distributing container images.

**Q11. Can we keep Docker images private?**

Answer: Yes. Docker Hub and other registries support private repositories with access controls.

**Q12. Why do we use version tags?**

Answer: Version tags help developers identify, manage, and deploy specific application image versions.

---

## 22. Practical Assignment

Now complete this assignment yourself.

### Your tasks

1. Create a Docker Hub account.
2. Create a folder named `docker-image-practice`.
3. Create a simple HTML file.
4. Create a Dockerfile using Nginx.
5. Build an image named `my-first-image`.
6. Run the container and test it in your browser.
7. Log in to Docker Hub.
8. Tag your image with your Docker Hub username.
9. Push the image to Docker Hub.
10. Verify the image on Docker Hub.
11. Remove the local image.
12. Pull the image again.
13. Run the downloaded image.
14. Verify that your application works.

### Commands to remember

```powershell
docker build -t my-first-image .

docker run -d --name test-app -p 8080:80 my-first-image

docker rm -f test-app

docker login

docker tag my-first-image YOUR_USERNAME/my-first-image:v1

docker push YOUR_USERNAME/my-first-image:v1

docker rmi YOUR_USERNAME/my-first-image:v1

docker pull YOUR_USERNAME/my-first-image:v1

docker run -d --name downloaded-app -p 8080:80 YOUR_USERNAME/my-first-image:v1
```

Replace `YOUR_USERNAME` with your actual Docker Hub username.

---

## Final Understanding

After completing this chapter, you should understand:

- What Docker image management means.
- What a Docker Registry is.
- What Docker Hub is.
- The difference between images and repositories.
- How image tags work.
- How to log in to Docker Hub.
- How to tag, push, and pull images.
- How to create public and private repositories.
- What GitHub Container Registry is.
- What image digests and multi-architecture images are.

**Next Chapter: 10 — Dockerfile Advanced Concepts and Best Practices**

We will learn how to write better Dockerfiles, reduce image size, use multi-stage builds, understand build arguments, improve security, and create production-ready Docker images.